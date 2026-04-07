## 使用闭包简化赋值金字塔

> **您将学到：** Rust 的基于表达式的语法和闭包如何将深度嵌套的 C++ `if/else` 验证链扁平化为简洁、线性的代码。

- C++ 通常需要多块 `if/else` 链来赋值变量，尤其是在涉及验证或回退逻辑时。Rust 的表达式语法和闭包将这些扁平化为线性代码。

### 模式 1：带 `if` 表达式的元组赋值
```cpp
// C++ — 通过多块 if/else 链设置三个变量
uint32_t fault_code;
const char* der_marker;
const char* action;
if (is_c44ad) {
    fault_code = 32709; der_marker = "CSI_WARN"; action = "No action";
} else if (error.is_hardware_error()) {
    fault_code = 67956; der_marker = "CSI_ERR"; action = "Replace GPU";
} else {
    fault_code = 32709; der_marker = "CSI_WARN"; action = "No action";
}
```

```rust
// Rust 等价：accel_fieldiag.rs
// 单个表达式同时赋值所有三个：
let (fault_code, der_marker, recommended_action) = if is_c44ad {
    (32709u32, "CSI_WARN", "No action")
} else if error.is_hardware_error() {
    (67956u32, "CSI_ERR", "Replace GPU")
} else {
    (32709u32, "CSI_WARN", "No action")
};
```

### 模式 2：用于可能失败的链的 IIFE（即时调用函数表达式）
```cpp
// C++ — JSON 导航的金字塔 of doom
std::string get_part_number(const nlohmann::json& root) {
    if (root.contains("SystemInfo")) {
        auto& sys = root["SystemInfo"];
        if (sys.contains("BaseboardFru")) {
            auto& bb = sys["BaseboardFru"];
            if (bb.contains("ProductPartNumber")) {
                return bb["ProductPartNumber"].get<std::string>();
            }
        }
    }
    return "UNKNOWN";
}
```

```rust
// Rust 等价：framework.rs
// 闭包 + ? 运算符将金字塔简化为线性代码：
let part_number = (|| -> Option<String> {
    let path = self.args.sysinfo.as_ref()?;
    let content = std::fs::read_to_string(path).ok()?;
    let json: serde_json::Value = serde_json::from_str(&content).ok()?;
    let ppn = json
        .get("SystemInfo")?
        .get("BaseboardFru")?
        .get("ProductPartNumber")?
        .as_str()?;
    Some(ppn.to_string())
})()
.unwrap_or_else(|| "UNKNOWN".to_string());
```
闭包创建一个 `Option<String>` 作用域，其中 `?` 在任何步骤提前退出。`.unwrap_or_else()` 最后一次性提供回退。

### 模式 3：用迭代器链替换手动循环 + push_back
```cpp
// C++ — 带有中间变量的手动循环
std::vector<std::tuple<std::vector<std::string>, std::string, std::string>> gpu_info;
for (const auto& [key, info] : gpu_pcie_map) {
    std::vector<std::string> bdfs;
    // ... 解析 bdf_path 到 bdfs
    std::string serial = info.serial_number.value_or("UNKNOWN");
    std::string model = info.model_number.value_or(model_name);
    gpu_info.push_back({bdfs, serial, model});
}
```

```rust
// Rust 等价：peripherals.rs
// 单链：values() → map → collect
let gpu_info: Vec<(Vec<String>, String, String, String)> = self
    .gpu_pcie_map
    .values()
    .map(|info| {
        let bdfs: Vec<String> = info.bdf_path
            .split(')')
            .filter(|s| !s.is_empty())
            .map(|s| s.trim_start_matches('(').to_string())
            .collect();
        let serial = info.serial_number.clone()
            .unwrap_or_else(|| "UNKNOWN".to_string());
        let model = info.model_number.clone()
            .unwrap_or_else(|| model_name.to_string());
        let gpu_bdf = format!("{}:{}:{}.{}",
            info.bdf.segment, info.bdf.bus, info.bdf.device, info.bdf.function);
        (bdfs, serial, model, gpu_bdf)
    })
    .collect();
```

### 模式 4：`.filter().collect()` 替换循环 + `if (condition) continue`
```cpp
// C++
std::vector<TestResult*> failures;
for (auto& t : test_results) {
    if (!t.is_pass()) {
        failures.push_back(&t);
    }
}
```

```rust
// Rust — 来自 accel_diag/src/healthcheck.rs
pub fn failed_tests(&self) -> Vec<&TestResult> {
    self.test_results.iter().filter(|t| !t.is_pass()).collect()
}
```

### 总结：何时使用每种模式
| **C++ 模式** | **Rust 替换** | **关键好处** |
|----------------|---------------------|-----------------|
| 多块变量赋值 | `let (a, b) = if ... { } else { };` | 所有变量原子绑定 |
| 嵌套 `if (contains)` 金字塔 | 带 `?` 运算符的 IIFE 闭包 | 线性、扁平、早期退出 |
| `for` 循环 + `push_back` | `.iter().map(\|\|).collect()` | 无中间 mut Vec |
| `for` + `if (cond) continue` | `.iter().filter(\|\|).collect()` | 声明式意图 |
| `for` + `if + break`（找第一个） | `.iter().find_map(\|\|)` | 一次传递中搜索 + 转换 |

----

# 综合练习：诊断事件管道

🔴 **挑战** — 结合枚举、trait、迭代器、错误处理和泛型的综合练习

这个综合练习汇集了枚举、trait、迭代器、错误处理和泛型。您将构建一个类似于生产 Rust 代码中使用的模式的简化诊断事件处理管道。

**要求：**
1. 定义一个 `enum Severity { Info, Warning, Critical }` 带 `Display`，和一个包含 `source: String`、`severity: Severity`、`message: String` 和 `fault_code: u32` 的 `struct DiagEvent`
2. 定义一个 `trait EventFilter`，带方法 `fn should_include(&self, event: &DiagEvent) -> bool`
3. 实现两个过滤器：`SeverityFilter`（仅 >= 给定严重性的事件）和 `SourceFilter`（仅来自特定源字符串的事件）
4. 编写一个 `fn process_events(events: &[DiagEvent], filters: &[&dyn EventFilter]) -> Vec<String>` 函数，返回通过**所有**过滤器的事件的格式化报告行
5. 编写一个 `fn parse_event(line: &str) -> Result<DiagEvent, String>` 解析形式为 `"source:severity:fault_code:message"` 的行（对错误输入返回 `Err`）

**起始代码：**
```rust
use std::fmt;

#[derive(Debug, Clone, PartialEq, Eq, PartialOrd, Ord)]
enum Severity {
    Info,
    Warning,
    Critical,
}

impl fmt::Display for Severity {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        todo!()
    }
}

#[derive(Debug, Clone)]
struct DiagEvent {
    source: String,
    severity: Severity,
    message: String,
    fault_code: u32,
}

trait EventFilter {
    fn should_include(&self, event: &DiagEvent) -> bool;
}

struct SeverityFilter {
    min_severity: Severity,
}
// TODO：为 SeverityFilter 实现 EventFilter

struct SourceFilter {
    source: String,
}
// TODO：为 SourceFilter 实现 EventFilter

fn process_events(events: &[DiagEvent], filters: &[&dyn EventFilter]) -> Vec<String> {
    // TODO：过滤通过 ALL 过滤器的事件，格式化为
    // "[SEVERITY] source (FC:fault_code): message"
    todo!()
}

fn parse_event(line: &str) -> Result<DiagEvent, String> {
    // 解析 "source:severity:fault_code:message"
    // 对无效输入返回 Err
    todo!()
}

fn main() {
    let raw_lines = vec![
        "accel_diag:Critical:67956:ECC uncorrectable error detected",
        "accel_diag:Warning:32709:GPU temperature above threshold",
        "nic_diag:Info:0:System health check passed",
        "accel_diag:Critical:67956:GPU Pcie Degrade Event",
    ];

    let events: Vec<DiagEvent> = raw_lines
        .iter()
        .filter_map(|l| parse_event(l).ok())
        .collect();

    let severity_filter = SeverityFilter { min_severity: Severity::Warning };
    let source_filter = SourceFilter { source: "accel_diag".to_string() };

    let results = process_events(
        &events,
        &[&severity_filter, &source_filter],
    );

    for line in results {
        println!("{line}");
    }
    // 预期输出：
    // [Critical] accel_diag (FC:67956): ECC uncorrectable error detected
    // [Warning] accel_diag (FC:32709): GPU temperature above threshold
    // [Critical] accel_diag (FC:67956): GPU Pcie Degrade Event
}
```

<details><summary>解决方案（点击展开）</summary>

```rust
use std::fmt;

#[derive(Debug, Clone, PartialEq, Eq, PartialOrd, Ord)]
enum Severity {
    Info,
    Warning,
    Critical,
}

impl fmt::Display for Severity {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Severity::Info => write!(f, "Info"),
            Severity::Warning => write!(f, "Warning"),
            Severity::Critical => write!(f, "Critical"),
        }
    }
}

#[derive(Debug, Clone)]
struct DiagEvent {
    source: String,
    severity: Severity,
    message: String,
    fault_code: u32,
}

trait EventFilter {
    fn should_include(&self, event: &DiagEvent) -> bool;
}

struct SeverityFilter {
    min_severity: Severity,
}

impl EventFilter for SeverityFilter {
    fn should_include(&self, event: &DiagEvent) -> bool {
        event.severity >= self.min_severity
    }
}

struct SourceFilter {
    source: String,
}

impl EventFilter for SourceFilter {
    fn should_include(&self, event: &DiagEvent) -> bool {
        event.source == self.source
    }
}

fn process_events(events: &[DiagEvent], filters: &[&dyn EventFilter]) -> Vec<String> {
    events
        .iter()
        .filter(|event| filters.iter().all(|f| f.should_include(event)))
        .map(|event| {
            format!(
                "[{}] {} (FC:{}): {}",
                event.severity, event.source, event.fault_code, event.message
            )
        })
        .collect()
}

fn parse_event(line: &str) -> Result<DiagEvent, String> {
    let parts: Vec<&str> = line.split(':').collect();
    if parts.len() != 4 {
        return Err(format!("Expected 4 colon-separated parts, got {}", parts.len()));
    }

    let source = parts[0].to_string();
    let severity = match parts[1] {
        "Info" => Severity::Info,
        "Warning" => Severity::Warning,
        "Critical" => Severity::Critical,
        other => return Err(format!("Invalid severity: {}", other)),
    };
    let fault_code = parts[2]
        .parse::<u32>()
        .map_err(|_| format!("Invalid fault code: {}", parts[2]))?;
    let message = parts[3].to_string();

    Ok(DiagEvent { source, severity, message, fault_code })
}

fn main() {
    let raw_lines = vec![
        "accel_diag:Critical:67956:ECC uncorrectable error detected",
        "accel_diag:Warning:32709:GPU temperature above threshold",
        "nic_diag:Info:0:System health check passed",
        "accel_diag:Critical:67956:GPU Pcie Degrade Event",
    ];

    let events: Vec<DiagEvent> = raw_lines
        .iter()
        .filter_map(|l| parse_event(l).ok())
        .collect();

    let severity_filter = SeverityFilter { min_severity: Severity::Warning };
    let source_filter = SourceFilter { source: "accel_diag".to_string() };

    let results = process_events(
        &events,
        &[&severity_filter, &source_filter],
    );

    for line in results {
        println!("{line}");
    }
    // 输出：
    // [Critical] accel_diag (FC:67956): ECC uncorrectable error detected
    // [Warning] accel_diag (FC:32709): GPU temperature above threshold
    // [Critical] accel_diag (FC:67956): GPU Pcie Degrade Event
}
```

</details>