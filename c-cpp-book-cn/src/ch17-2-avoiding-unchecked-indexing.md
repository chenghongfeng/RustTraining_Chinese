## 避免unchecked 索引

> **您将学到：** 为什么 `vec[i]` 在 Rust 中是危险的（越界时 panic），以及安全的替代方案，如 `.get()`、迭代器和 `HashMap` 的 `entry()` API。用显式处理替换 C++ 的未定义行为。

- 在 C++ 中，`vec[i]` 和 `map[key]` 有未定义行为/自动插入缺失键。在 Rust 中，`[]` 在越界时 panic。
- **规则**：除非您能*证明*索引是有效的，否则使用 `.get()` 而不是 `[]`。

### C++ → Rust 比较
```cpp
// C++ — 静默 UB 或插入
std::vector<int> v = {1, 2, 3};
int x = v[10];        // UB！operator[] 没有边界检查

std::map<std::string, int> m;
int y = m["missing"]; // 静默插入键，值为 0！
```

```rust
// Rust — 安全替代方案
let v = vec![1, 2, 3];

// 坏：索引越界时 panic
// let x = v[10];

// 好：返回 Option<&i32>
let x = v.get(10);              // None — 无 panic
let x = v.get(1).copied().unwrap_or(0);  // 2，或者缺失时为 0
```

### 真实示例：来自生产 Rust 代码的安全字节解析
```rust
// 示例：diagnostics.rs
// 解析二进制 SEL 记录 — 缓冲区可能比预期短
let sensor_num = bytes.get(7).copied().unwrap_or(0);
let ppin = cpu_ppin.get(i).map(|s| s.as_str()).unwrap_or("");
```

### 真实示例：使用 `.and_then()` 链接安全查找
```rust
// 示例：profile.rs — 双重查找：HashMap → Vec
pub fn get_processor(&self, location: &str) -> Option<&Processor> {
    self.processor_by_location
        .get(location)                              // HashMap → Option<&usize>
        .and_then(|&idx| self.processors.get(idx))   // Vec → Option<&Processor>
}
// 两次查找都返回 Option — 无 panic，无 UB
```

### 真实示例：安全的 JSON 导航
```rust
// 示例：framework.rs — 每个 JSON 键返回 Option
let manufacturer = product_fru
    .get("Manufacturer")            // Option<&Value>
    .and_then(|v| v.as_str())       // Option<&str>
    .unwrap_or(UNKNOWN_VALUE)       // &str（安全回退）
    .to_string();
```
与 C++ 模式比较：`json["SystemInfo"]["ProductFru"]["Manufacturer"]` — 任何缺失的键都会抛出 `nlohmann::json::out_of_range`。

### 何时 `[]` 是可接受的
- **边界检查后**：`if i < v.len() { v[i] }`
- **在测试中**：panic 是所需行为的地方
- **使用常量时**：`let first = v[0];` 在 `assert!(!v.is_empty());` 之后

----

## 使用 unwrap_or 安全提取值

- `unwrap()` 在 `None` / `Err` 时 panic。在生产代码中，优先使用安全替代方案。

### unwrap 家族
| **方法** | **None/Err 时的行为** | **何时使用** |
|-----------|------------------------|-------------|
| `.unwrap()` | **Panics** | 仅在测试中，或可证明不会失败时 |
| `.expect("msg")` | 带着消息 Panic | 当 panic 是合理的，解释为什么 |
| `.unwrap_or(default)` | 返回 `default` | 当您有廉价的常量回退时 |
| `.unwrap_or_else(\|\| expr)` | 调用闭包 | 回退计算昂贵时 |
| `.unwrap_or_default()` | 返回 `Default::default()` | 类型实现 `Default` 时 |

### 真实示例：带安全默认值的解析
```rust
// 示例：peripherals.rs
// 正则表达式捕获组可能不匹配 — 提供安全回退
let bus_hex = caps.get(1).map(|m| m.as_str()).unwrap_or("00");
let fw_status = caps.get(5).map(|m| m.as_str()).unwrap_or("0x0");
let bus = u8::from_str_radix(bus_hex, 16).unwrap_or(0);
```

### 真实示例：带回退结构体的 `unwrap_or_else`
```rust
// 示例：framework.rs
// 完整函数将逻辑包装在返回 Option 的闭包中；
// 如果任何事情失败，返回一个默认结构体：
(|| -> Option<BaseboardFru> {
    let content = std::fs::read_to_string(path).ok()?;
    let json: serde_json::Value = serde_json::from_str(&content).ok()?;
    // ... 使用 .get()? 链提取字段
    Some(baseboard_fru)
})()
.unwrap_or_else(|| BaseboardFru {
    manufacturer: String::new(),
    model: String::new(),
    product_part_number: String::new(),
    serial_number: String::new(),
    asset_tag: String::new(),
})
```

### 真实示例：配置反序列化上的 `unwrap_or_default`
```rust
// 示例：framework.rs
// 如果 JSON 配置解析失败，回退到 Default — 无崩溃
Ok(json) => serde_json::from_str(&json).unwrap_or_default(),
```
C++ 等价物将在 catch 块中围绕 `nlohmann::json::parse()` 的 `try/catch`，在 catch 块中手动默认构造。

----

## 函数式转换：map、map_err、find_map

- `Option` 和 `Result` 上的这些方法让您在不展开的情况下转换包含的值，用线性链替换嵌套的 `if/else`。

### 快速参考
| **方法** | **作用于** | **做什么** | **C++ 等价物** |
|-----------|-------|---------|-------------------|
| `.map(\|v\| ...)` | `Option` / `Result` | 转换 `Some`/`Ok` 值 | `if (opt) { *opt = transform(*opt); }` |
| `.map_err(\|e\| ...)` | `Result` | 转换 `Err` 值 | 在 catch 块中添加上下文 |
| `.and_then(\|v\| ...)` | `Option` / `Result` | 链接返回 `Option`/`Result` 的操作 | 嵌套 if 检查 |
| `.find_map(\|v\| ...)` | 迭代器 | 一次传递中 find + map | 带 `if + break` 的循环 |
| `.filter(\|v\| ...)` | `Option` / 迭代器 | 只保留匹配谓词的值 | `if (!predicate) return nullopt;` |
| `.ok()?` | `Result` | 转换 `Result → Option` 并传播 `None` | `if (result.has_error()) return nullopt;` |

### 真实示例：用于 JSON 字段提取的 `.and_then()` 链
```rust
// 示例：framework.rs — 使用回退查找序列号
let sys_info = json.get("SystemInfo")?;

// 首先尝试 BaseboardFru.BoardSerialNumber
if let Some(serial) = sys_info
    .get("BaseboardFru")
    .and_then(|b| b.get("BoardSerialNumber"))
    .and_then(|v| v.as_str())
    .filter(valid_serial)     // 只接受非空、有效序列号
{
    return Some(serial.to_string());
}

// 回退到 BoardFru.SerialNumber
sys_info
    .get("BoardFru")
    .and_then(|b| b.get("SerialNumber"))
    .and_then(|v| v.as_str())
    .filter(valid_serial)
    .map(|s| s.to_string())   // 仅在 Some 时转换 &str → String
```
在 C++ 中，这将是一堆 `if (json.contains("BaseboardFru")) { if (json["BaseboardFru"].contains("BoardSerialNumber")) { ... } }` 的金字塔。

### 真实示例：`find_map` — 一次传递中搜索 + 转换
```rust
// 示例：context.rs — 查找匹配传感器 + 拥有者的 SDR 记录
pub fn find_for_event(&self, sensor_number: u8, owner_id: u8) -> Option<&SdrRecord> {
    self.by_sensor.get(&sensor_number).and_then(|indices| {
        indices.iter().find_map(|&i| {
            let record = &self.records[i];
            if record.sensor_owner_id() == Some(owner_id) {
                Some(record)
            } else {
                None
            }
        })
    })
}
```
`find_map` 是 `find` + `map` 的融合：它在第一个匹配处停止并转换它。C++ 等价物是带 `if` + `break` 的 `for` 循环。

### 真实示例：`map_err` 用于错误上下文
```rust
// 示例：main.rs — 在传播前向错误添加上下文
let json_str = serde_json::to_string_pretty(&config)
    .map_err(|e| format!("Failed to serialize config: {}", e))?;
```
将 `serde_json::Error` 转换为包含关于*什么*失败的上下文的描述性 `String` 错误。

----

## JSON 处理：nlohmann::json → serde

- C++ 团队通常使用 `nlohmann::json` 进行 JSON 解析。Rust 使用 **serde** + **serde_json** — 这更强大，因为 JSON schema 被编码*在类型系统中*。

### C++ (nlohmann) vs Rust (serde) 比较

```cpp
// C++ 使用 nlohmann::json — 运行时字段访问
#include <nlohmann/json.hpp>
using json = nlohmann::json;

struct Fan {
    std::string logical_id;
    std::vector<std::string> sensor_ids;
};

json j = /* ... */;
Fan fan = {
    .logical_id = j["logical_id"].get<std::string>(),
    .sensor_ids = j["sensor_ids"].get<std::vector<std::string>>(),
    // Every field: get<T>() or .at<T>() — runtime only, no compile-time guarantees
};
```