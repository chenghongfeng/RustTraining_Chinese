# 案例研究 3：框架通信 → 生命周期借用

> **您将学到：** 如何将 C++ 原始指针框架通信模式转换为 Rust 的基于生命周期的借用系统，在保持零成本抽象的同时消除悬挂指针风险。

## C++ 模式：指向框架的原始指针
```cpp
// C++ 原始：每个诊断模块存储指向框架的原始指针
class DiagBase {
protected:
    DiagFramework* m_pFramework;  // 原始指针 — 谁拥有这个？
public:
    DiagBase(DiagFramework* fw) : m_pFramework(fw) {}

    void LogEvent(uint32_t code, const std::string& msg) {
        m_pFramework->GetEventLog()->Record(code, msg);  // 希望它还活着！
    }
};
// 问题：m_pFramework 是一个没有生命周期保证的原始指针
// 如果框架在模块仍引用它时被销毁 → UB
```

## Rust 解决方案：带生命周期借用的 DiagContext
```rust
// 示例：module.rs — 借用，不要存储

/// 在执行期间传递给诊断模块的上下文。
/// 生命周期 'a 保证框架在上下文之后仍然存活。
pub struct DiagContext<'a> {
    pub der_log: &'a mut EventLogManager,
    pub config: &'a ModuleConfig,
    pub framework_opts: &'a HashMap<String, String>,
}

/// 模块接收上下文作为参数 — 从不存储框架指针
pub trait DiagModule {
    fn id(&self) -> &str;
    fn execute(&mut self, ctx: &mut DiagContext) -> DiagResult<()>;
    fn pre_execute(&mut self, _ctx: &mut DiagContext) -> DiagResult<()> {
        Ok(())
    }
    fn post_execute(&mut self, _ctx: &mut DiagContext) -> DiagResult<()> {
        Ok(())
    }
}
```

### 关键洞察
- C++ 模块**存储**指向框架的指针（危险：如果框架先被销毁怎么办？）
- Rust 模块**接收**上下文作为函数参数 — 借用检查器保证在调用期间框架是活的
- 无原始指针，无生命周期歧义，无"希望它还活着"

----

# 案例研究 4：上帝对象 → 可组合状态

## C++ 模式：单一框架类
```cpp
// C++ 原始：框架是一个上帝对象
class DiagFramework {
    // 健康监控陷阱处理
    std::vector<AlertTriggerInfo> m_alertTriggers;
    std::vector<WarnTriggerInfo> m_warnTriggers;
    bool m_healthMonHasBootTimeError;
    uint32_t m_healthMonActionCounter;

    // GPU 诊断
    std::map<uint32_t, GpuPcieInfo> m_gpuPcieMap;
    bool m_isRecoveryContext;
    bool m_healthcheckDetectedDevices;
    // ... 30+ 更多 GPU 相关字段

    // PCIe 树
    std::shared_ptr<CPcieTreeLinux> m_pPcieTree;

    // 事件日志
    CEventLogMgr* m_pEventLogMgr;

    // ... 其他方法
    void HandleGpuEvents();
    void HandleNicEvents();
    void RunGpuDiag();
    // 一切依赖一切
};
```

## Rust 解决方案：可组合状态结构体
```rust
// 示例：main.rs — 状态分解为专注的结构体

#[derive(Default)]
struct HealthMonitorState {
    alert_triggers: Vec<AlertTriggerInfo>,
    warn_triggers: Vec<WarnTriggerInfo>,
    health_monitor_action_counter: u32,
    health_monitor_has_boot_time_error: bool,
    // 只有健康监控相关字段
}

#[derive(Default)]
struct GpuDiagState {
    gpu_pcie_map: HashMap<u32, GpuPcieInfo>,
    is_recovery_context: bool,
    healthcheck_detected_devices: bool,
    // 只有 GPU 相关字段
}

/// 框架组合这些状态而不是平坦地拥有一切
struct DiagFramework {
    ctx: DiagContext,             // 执行上下文
    args: Args,                   // CLI 参数
    pcie_tree: Option<DeviceTree>,  // 不需要 shared_ptr
    event_log_mgr: EventLogManager,   // 拥有的，不是原始指针
    fc_manager: FcManager,        // 故障代码管理
    health: HealthMonitorState,   // 健康监控状态 — 它自己的结构体
    gpu: GpuDiagState,           // GPU 状态 — 它自己的结构体
}
```

### 关键洞察
- **可测试性**：每个状态结构体可以独立单元测试
- **可读性**：`self.health.alert_triggers` vs `m_alertTriggers` — 清晰的所有权
- **无畏重构**：改变 `GpuDiagState` 不能意外影响健康监控处理
- **无方法汤**：只需要健康监控状态的函数接受 `&mut HealthMonitorState`，而不是整个框架

----

# 案例研究 5：Trait 对象 — 何时是正确的

- 并非所有东西都应该是枚举！**诊断模块插件系统**是 trait 对象的真正用例
- 为什么？因为诊断模块**开放用于扩展** — 可以在不修改框架的情况下添加新模块

```rust
// 示例：framework.rs — Vec<Box<dyn DiagModule>> 在这里是正确的
pub struct DiagFramework {
    modules: Vec<Box<dyn DiagModule>>,        // 运行时多态
    pre_diag_modules: Vec<Box<dyn DiagModule>>,
    event_log_mgr: EventLogManager,
    // ...
}

impl DiagFramework {
    /// 注册一个诊断模块 — 任何实现 DiagModule 的类型
    pub fn register_module(&mut self, module: Box<dyn DiagModule>) {
        info!("Registering module: {}", module.id());
        self.modules.push(module);
    }
}
```

### 何时使用哪种模式

| **用例** | **模式** | **为什么** |
|-------------|-----------|--------|
| 编译时已知的一组变体 | `enum` + `match` | 穷尽检查，无 vtable |
| 硬件事件类型（Degrade、Fatal、Boot、...） | `enum GpuEventKind` | 所有变体已知，性能重要 |
| PCIe 设备类型（GPU、NIC、Switch、...） | `enum PcieDeviceKind` | 固定集合，每个变体有不同数据 |
| 插件/模块系统（开放用于扩展） | `Box<dyn Trait>` | 无需修改框架即可添加新模块 |
| 测试 mock | `Box<dyn Trait>` | 注入测试 doubles |

### 练习：翻译前先思考
给定这段 C++ 代码：
```cpp
class Shape { public: virtual double area() = 0; };
class Circle : public Shape { double r; double area() override { return 3.14*r*r; } };
class Rect : public Shape { double w, h; double area() override { return w*h; } };
std::vector<std::unique_ptr<Shape>> shapes;
```
**问题**：Rust 翻译应该使用 `enum Shape` 还是 `Vec<Box<dyn Shape>>`？

<details><summary>解决方案（点击展开）</summary>

**答案**：`enum Shape` — 因为形状的集合是**封闭的**（编译时已知）。只有当用户可以在运行时添加新的形状类型时，才使用 `Box<dyn Shape>`。

```rust
// 正确的 Rust 翻译：
enum Shape {
    Circle { r: f64 },
    Rect { w: f64, h: f64 },
}

impl Shape {
    fn area(&self) -> f64 {
        match self {
            Shape::Circle { r } => std::f64::consts::PI * r * r,
            Shape::Rect { w, h } => w * h,
        }
    }
}

fn main() {
    let shapes: Vec<Shape> = vec![
        Shape::Circle { r: 5.0 },
        Shape::Rect { w: 3.0, h: 4.0 },
    ];
    for shape in &shapes {
        println!("Area: {:.2}", shape.area());
    }
}
// 输出：
// Area: 78.54
```