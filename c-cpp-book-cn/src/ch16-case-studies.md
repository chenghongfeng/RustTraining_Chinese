# 案例研究概述：C++ 到 Rust 翻译

> **您将学到：** 从约 100K 行 C++ 翻译到约 90K 行 Rust（跨越约 20 个 crate）的真实翻译经验教训。五个关键转换模式和背后的架构决策。

- 我们将一个大型 C++ 诊断系统（约 100K 行 C++）翻译成了 Rust 实现（约 20 个 Rust crate，约 90K 行）
- 本节展示**实际使用的模式** — 不是玩具示例，而是真实的生产代码
- 五个关键转换：

| **#** | **C++ 模式** | **Rust 模式** | **影响** |
|-------|----------------|-----------------|-----------|
| 1 | 类层次结构 + `dynamic_cast` | 枚举分派 + `match` | ~400 → 0 dynamic_casts |
| 2 | `shared_ptr` / `enable_shared_from_this` 树 | Arena + 索引链接 | 无引用循环 |
| 3 | 每个模块中的 `Framework*` 原始指针 | 带生命周期借用的 `DiagContext<'a>` | 编译时有效性 |
| 4 | 上帝对象 | 可组合状态结构体 | 可测试、模块化 |
| 5 | 到处使用 `vector<unique_ptr<Base>>` | 仅在需要时使用 trait 对象（约 25 处） | 默认静态分派 |

### 前后指标对比

| **指标** | **C++（原始）** | **Rust（重写）** |
|------------|---------------------|------------------------|
| `dynamic_cast` / 类型向下转换 | ~400 | 0 |
| `virtual` / `override` 方法 | ~900 | ~25（`Box<dyn Trait>`） |
| 原始 `new` 分配 | ~200 | 0（全部拥有类型） |
| `shared_ptr` / 引用计数 | ~10（拓扑库） | 0（仅在 FFI 边界使用 `Arc`） |
| `enum class` 定义 | ~60 | ~190 `pub enum` |
| 模式匹配表达式 | 不适用 | ~750 `match` |
| 上帝对象（>5K 行） | 2 | 0 |

----

# 案例研究 1：继承层次结构 → 枚举分派

## C++ 模式：事件类层次结构
```cpp
// C++ 原始：每个 GPU 事件类型都是一个继承自 GpuEventBase 的类
class GpuEventBase {
public:
    virtual ~GpuEventBase() = default;
    virtual void Process(DiagFramework* fw) = 0;
    uint16_t m_recordId;
    uint8_t  m_sensorType;
    // ... 常见字段
};

class GpuPcieDegradeEvent : public GpuEventBase {
public:
    void Process(DiagFramework* fw) override;
    uint8_t m_linkSpeed;
    uint8_t m_linkWidth;
};

class GpuPcieFatalEvent : public GpuEventBase { /* ... */ };
class GpuBootEvent : public GpuEventBase { /* ... */ };
// ... 10+ 继承自 GpuEventBase 的事件类

// 处理需要 dynamic_cast：
void ProcessEvents(std::vector<std::unique_ptr<GpuEventBase>>& events,
                   DiagFramework* fw) {
    for (auto& event : events) {
        if (auto* degrade = dynamic_cast<GpuPcieDegradeEvent*>(event.get())) {
            // 处理 degrade...
        } else if (auto* fatal = dynamic_cast<GpuPcieFatalEvent*>(event.get())) {
            // 处理 fatal...
        }
        // ... 10 多个分支
    }
}
```

## Rust 解决方案：枚举分派
```rust
// 示例：types.rs — 无继承，无 vtable，无 dynamic_cast
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub enum GpuEventKind {
    PcieDegrade,
    PcieFatal,
    PcieUncorr,
    Boot,
    BaseboardState,
    EccError,
    OverTemp,
    PowerRail,
    ErotStatus,
    Unknown,
}
```

```rust
// 示例：manager.rs — 分离的类型化 Vec，无需向下转换
pub struct GpuEventManager {
    sku: SkuVariant,
    degrade_events: Vec<GpuPcieDegradeEvent>,   // 具体类型，不是 Box<dyn>
    fatal_events: Vec<GpuPcieFatalEvent>,
    uncorr_events: Vec<GpuPcieUncorrEvent>,
    boot_events: Vec<GpuBootEvent>,
    baseboard_events: Vec<GpuBaseboardEvent>,
    ecc_events: Vec<GpuEccEvent>,
    // ... 每个事件类型都有自己的 Vec
}

// 访问器返回类型化切片 — 零歧义
impl GpuEventManager {
    pub fn degrade_events(&self) -> &[GpuPcieDegradeEvent] {
        &self.degrade_events
    }
    pub fn fatal_events(&self) -> &[GpuPcieFatalEvent] {
        &self.fatal_events
    }
}
```

### 为什么不是 `Vec<Box<dyn GpuEvent>>`？
- **错误方法**（字面翻译）：将所有事件放在一个异构集合中，然后向下转换 — 这是 C++ 用 `vector<unique_ptr<Base>>` 做的
- **正确方法**：分离的类型化 Vec 消除**所有**向下转换。每个消费者询问它需要的精确事件类型
- **性能**：分离的 Vec 提供更好的缓存局部性（所有 degrade 事件在内存中是连续的）

----

# 案例研究 2：shared_ptr 树 → Arena/索引模式

## C++ 模式：引用计数树
```cpp
// C++ 拓扑库：PcieDevice 使用 enable_shared_from_this
// 因为父节点和子节点都需要相互引用
class PcieDevice : public std::enable_shared_from_this<PcieDevice> {
public:
    std::shared_ptr<PcieDevice> m_upstream;
    std::vector<std::shared_ptr<PcieDevice>> m_downstream;
    // ... 设备数据

    void AddChild(std::shared_ptr<PcieDevice> child) {
        child->m_upstream = shared_from_this();  // 父 ↔ 子循环！
        m_downstream.push_back(child);
    }
};
// 问题：parent→child 和 child→parent 创建引用循环
// 需要 weak_ptr 来打破循环，但很容易忘记
```

## Rust 解决方案：Arena 与索引链接
```rust
// 示例：components.rs — 扁平 Vec 拥有所有设备
pub struct PcieDevice {
    pub base: PcieDeviceBase,
    pub kind: PcieDeviceKind,

    // 通过索引的树链接 — 无引用计数，无循环
    pub upstream_idx: Option<usize>,      // 索引到 arena Vec
    pub downstream_idxs: Vec<usize>,      // 索引到 arena Vec
}

// "arena" 只是一个由树拥有的 Vec<PcieDevice>：
pub struct DeviceTree {
    devices: Vec<PcieDevice>,  // 扁平所有权 — 一个 Vec 拥有一切
}

impl DeviceTree {
    pub fn parent(&self, device_idx: usize) -> Option<&PcieDevice> {
        self.devices[device_idx].upstream_idx
            .map(|idx| &self.devices[idx])
    }

    pub fn children(&self, device_idx: usize) -> Vec<&PcieDevice> {
        self.devices[device_idx].downstream_idxs
            .iter()
            .map(|&idx| &self.devices[idx])
            .collect()
    }
}
```

### 关键洞察
- **无 `shared_ptr`，无 `weak_ptr`，无 `enable_shared_from_this`**
- **不可能有引用循环** — 索引只是 `usize` 值
- **更好的缓存性能** — 所有设备在连续内存中
- **更简单的推理** — 一个所有者（Vec），多个查看者（索引）

```mermaid
graph LR
    subgraph "C++ shared_ptr 树"
        A1["shared_ptr<Device>"] -->|"shared_ptr"| B1["shared_ptr<Device>"]
        B1 -->|"shared_ptr (parent)"| A1
        A1 -->|"shared_ptr"| C1["shared_ptr<Device>"]
        C1 -->|"shared_ptr (parent)"| A1
        style A1 fill:#ff6b6b,color:#000
        style B1 fill:#ffa07a,color:#000
        style C1 fill:#ffa07a,color:#000
    end

    subgraph "Rust Arena + 索引"
        V["Vec<PcieDevice>"]
        V --> D0["[0] Root<br/>upstream: None<br/>down: [1,2]"]
        V --> D1["[1] Child<br/>upstream: Some(0)<br/>down: []"]
        V --> D2["[2] Child<br/>upstream: Some(0)<br/>down: []"]
        style V fill:#51cf66,color:#000
        style D0 fill:#91e5a3,color:#000
        style D1 fill:#91e5a3,color:#000
        style D2 fill:#91e5a3,color:#000
    end
```