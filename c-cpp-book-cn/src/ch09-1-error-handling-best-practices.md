# Rust Option 和 Result 关键要点

> **您将学到：** 惯用的错误处理模式 — `unwrap()` 的安全替代品、用于传播的 `?` 操作符、自定义错误类型，以及在生产代码中何时使用 `anyhow` vs `thiserror`。

- `Option` 和 `Result` 是惯用 Rust 的组成部分
- **`unwrap()` 的安全替代品**：
```rust
// Option<T> 安全替代品
let value = opt.unwrap_or(default);              // 提供回退值
let value = opt.unwrap_or_else(|| compute());    // 惰性计算回退值
let value = opt.unwrap_or_default();             // 使用 Default trait 实现
let value = opt.expect("descriptive message");   // 仅在可接受 panic 时使用

// Result<T, E> 安全替代品
let value = result.unwrap_or(fallback);          // 忽略错误，使用回退值
let value = result.unwrap_or_else(|e| handle(e)); // 处理错误，返回回退值
let value = result.unwrap_or_default();          // 使用 Default trait
```
- **用于显式控制的模式匹配**：
```rust
match some_option {
    Some(value) => println!("Got: {}", value),
    None => println!("No value found"),
}

match some_result {
    Ok(value) => process(value),
    Err(error) => log_error(error),
}
```
- **使用 `?` 操作符进行错误传播**：短路并向上冒泡错误
```rust
fn process_file(path: &str) -> Result<String, std::io::Error> {
    let content = std::fs::read_to_string(path)?; // 自动返回错误
    Ok(content.to_uppercase())
}
```
- **转换方法**：
    - `map()`：转换成功值 `Ok(T)` -> `Ok(U)` 或 `Some(T)` -> `Some(U)`
    - `map_err()`：转换错误类型 `Err(E)` -> `Err(F)`
    - `and_then()`：链式可能失败的操作
- **在您自己的 API 中使用**：优先使用 `Result<T, E>` 而不是异常或错误码
- **参考**：[Option 文档](https://doc.rust-lang.org/std/option/enum.Option.html) | [Result 文档](https://doc.rust-lang.org/std/result/enum.Result.html)

# Rust 常见陷阱和调试技巧
- **借用问题**：最常见的初学者错误
    - "cannot borrow as mutable" -> 一次只允许一个可变引用
    - "borrowed value does not live long enough" -> 引用存活时间超过它指向的数据
    - **修复**：使用作用域 `{}` 限制引用生命周期，或在需要时克隆数据
- **缺少 trait 实现**："method not found" 错误
    - **修复**：为常见 trait 添加 `#[derive(Debug, Clone, PartialEq)]`
    - 使用 `cargo check` 获取比 `cargo run` 更好的错误消息
- **调试模式下的整数溢出**：Rust 在溢出时 panic
    - **修复**：使用 `wrapping_add()`、`saturating_add()` 或 `checked_add()` 以获得明确行为
- **String vs &str 混淆**：不同用例的不同类型
    - 使用 `&str` 表示字符串切片（借用），`String` 表示拥有所有权的字符串
    - **修复**：使用 `.to_string()` 或 `String::from()` 将 `&str` 转换为 `String`
- **与借用检查器斗争**：不要试图比它更聪明
    - **修复**：重构代码以顺应所有权规则而不是违背它们
    - 对于复杂的共享场景，考虑使用 `Rc<RefCell<T>>`（谨慎使用）

## 错误处理示例：好与坏
```rust
// [错误] 不好：可能意外 panic
fn bad_config_reader() -> String {
    let config = std::env::var("CONFIG_FILE").unwrap(); // 如果未设置则 panic！
    std::fs::read_to_string(config).unwrap()           // 如果文件缺失则 panic！
}

// [OK] 好：优雅处理错误
fn good_config_reader() -> Result<String, ConfigError> {
    let config_path = std::env::var("CONFIG_FILE")
        .unwrap_or_else(|_| "default.conf".to_string()); // 回退到默认值

    let content = std::fs::read_to_string(config_path)
        .map_err(ConfigError::FileRead)?;                // 转换并传播错误

    Ok(content)
}

// [OK] 更好：使用正确的错误类型
use thiserror::Error;

#[derive(Error, Debug)]
enum ConfigError {
    #[error("Failed to read config file: {0}")]
    FileRead(#[from] std::io::Error),

    #[error("Invalid configuration: {message}")]
    Invalid { message: String },
}
```

让我们分解这里发生了什么。`ConfigError` 只有**两个变体** — 一个用于 I/O 错误，一个用于验证错误。这是大多数模块的正确起点：

| `ConfigError` 变体 | 包含 | 创建方式 |
|----------------------|-------|-----------|
| `FileRead(io::Error)` | 原始 I/O 错误 | `#[from]` 通过 `?` 自动转换 |
| `Invalid { message }` | 人类可读的说明 | 您的验证代码 |

现在您可以编写返回 `Result<T, ConfigError>` 的函数：

```rust
fn read_config(path: &str) -> Result<String, ConfigError> {
    let content = std::fs::read_to_string(path)?;  // io::Error → ConfigError::FileRead
    if content.is_empty() {
        return Err(ConfigError::Invalid {
            message: "config file is empty".to_string(),
        });
    }
    Ok(content)
}
```

> **🟢 自学检查点：** 在继续之前，确保您能够回答：
> 1. 为什么在 `read_to_string` 调用上的 `?` 可以工作？（因为 `#[from]` 生成了 `impl From<io::Error> for ConfigError`）
> 2. 如果您添加第三个变体 `MissingKey(String)` 会发生什么 — 代码需要什么更改？（只需添加变体；现有代码仍然编译）

## Crate 级错误类型和 Result 别名

随着您的项目发展超过单个文件，您会将多个模块级错误组合成**crate 级错误类型**。这是生产 Rust 中的标准模式。让我们从上面的 `ConfigError` 开始构建。

在现实世界的 Rust 项目中，每个 crate（或重要模块）定义自己的 `Error` 枚举和 `Result` 类型别名。这是惯用模式 — 类似于在 C++ 中您会定义每个库的异常层次结构和 `using Result = std::expected<T, Error>`。

### 该模式

```rust
// src/error.rs  (或在 lib.rs 顶部)
use thiserror::Error;

/// 此 crate 可能产生的每个错误。
#[derive(Error, Debug)]
pub enum Error {
    #[error("I/O error: {0}")]
    Io(#[from] std::io::Error),          // 通过 From 自动转换

    #[error("JSON parse error: {0}")]
    Json(#[from] serde_json::Error),     // 通过 From 自动转换

    #[error("Invalid sensor id: {0}")]
    InvalidSensor(u32),                  // 领域特定的变体

    #[error("Timeout after {ms} ms")]
    Timeout { ms: u64 },
}

/// Crate 范围的 Result 别名 — 在整个 crate 中节省输入。
pub type Result<T> = core::result::Result<T, Error>;
```

### 它如何简化每个函数

没有别名时您会写：

```rust
// 冗长 — 错误类型到处重复
fn read_sensor(id: u32) -> Result<f64, crate::Error> { ... }
fn parse_config(path: &str) -> Result<Config, crate::Error> { ... }
```

使用别名：

```rust
// 简洁 — 只需 `Result<T>`
use crate::{Error, Result};

fn read_sensor(id: u32) -> Result<f64> {
    if id > 128 {
        return Err(Error::InvalidSensor(id));
    }
    let raw = std::fs::read_to_string(format!("/dev/sensor/{id}"))?; // io::Error → Error::Io
    let value: f64 = raw.trim().parse()
        .map_err(|_| Error::InvalidSensor(id))?;
    Ok(value)
}
```

`#[from]` 属性为 `Io` 生成这个免费的 `impl`：

```rust
// 由 thiserror 的 #[from] 自动生成
impl From<std::io::Error> for Error {
    fn from(source: std::io::Error) -> Self {
        Error::Io(source)
    }
}
```

这就是使 `?` 工作的原因：当函数返回 `std::io::Error` 而您的函数返回 `Result<T>`（您的别名）时，编译器调用 `From::from()` 来自动转换它。

### 组合模块级错误

更大的 crate 按模块拆分错误，然后在 crate 根目录组合它们：

```rust
// src/config/error.rs
#[derive(thiserror::Error, Debug)]
pub enum ConfigError {
    #[error("Missing key: {0}")]
    MissingKey(String),
    #[error("Invalid value for '{key}': {reason}")]
    InvalidValue { key: String, reason: String },
}

// src/error.rs  (crate 级)
#[derive(thiserror::Error, Debug)]
pub enum Error {
    #[error(transparent)]               // 委托 Display 给内部错误
    Config(#[from] crate::config::ConfigError),

    #[error("I/O error: {0}")]
    Io(#[from] std::io::Error),
}
pub type Result<T> = core::result::Result<T, Error>;
```

调用者仍然可以匹配特定的配置错误：

```rust
match result {
    Err(Error::Config(ConfigError::MissingKey(k))) => eprintln!("Add '{k}' to config"),
    Err(e) => eprintln!("Other error: {e}"),
    Ok(v) => use_value(v),
}
```

### C++ 比较

| 概念 | C++ | Rust |
|---------|-----|------|
| 错误层次结构 | `class AppError : public std::runtime_error` | `#[derive(thiserror::Error)] enum Error { ... }` |
| 返回错误 | `std::expected<T, Error>` 或 `throw` | `fn foo() -> Result<T>` |
| 转换错误 | 手动 `try/catch` + 重新抛出 | `#[from]` + `?` — 零样板 |
| Result 别名 | `template<class T> using Result = std::expected<T, Error>;` | `pub type Result<T> = core::result::Result<T, Error>;` |
| 错误消息 | 重写 `what()` | `#[error("...")]` — 编译成 `Display` impl |