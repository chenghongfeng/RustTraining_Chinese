## 避免过多的 clone()

> **您将学到：** 为什么 `.clone()` 在 Rust 中是代码异味，如何重构所有权以消除不必要的复制，以及表明所有权设计问题的特定模式。

从 C++ 过来，`.clone()` 感觉像一个安全的默认值 — "就复制它"。但过多的克隆隐藏了所有权问题并损害性能。
- **经验法则**：如果您正在克隆以满足借用检查器，您可能需要重构所有权。

### 何时 clone() 是错误的

```rust
// 坏：克隆一个 String 只是传递给一个只读取它的函数
fn log_message(msg: String) {  // 不必要地获取所有权
    println!("[LOG] {}", msg);
}
let message = String::from("GPU test passed");
log_message(message.clone());  // 浪费：分配了一个全新的 String
log_message(message);           // 原始的被消耗 — clone 是多余的
```

```rust
// 好：接受借用 — 零分配
fn log_message(msg: &str) {    // 借用，不拥有
    println!("[LOG] {}", msg);
}
let message = String::from("GPU test passed");
log_message(&message);          // 无 clone，无分配
log_message(&message);          // 可以再次调用 — message 未被消耗
```

### 真实示例：返回 `&str` 而不是克隆
```rust
// 示例：healthcheck.rs — 返回借用的视图，零分配
pub fn serial_or_unknown(&self) -> &str {
    self.serial.as_deref().unwrap_or(UNKNOWN_VALUE)
}

pub fn model_or_unknown(&self) -> &str {
    self.model.as_deref().unwrap_or(UNKNOWN_VALUE)
}
```
C++ 等价物将返回 `const std::string&` 或 `std::string_view` — 但在 C++ 中两者都没有生命周期检查。在 Rust 中，借用检查器保证返回的 `&str` 不能比 `self` 活得更久。

### 真实示例：静态字符串切片 — 完全无堆
```rust
// 示例：healthcheck.rs — 编译时字符串表
const HBM_SCREEN_RECIPES: &[&str] = &[
    "hbm_ds_ntd", "hbm_ds_ntd_gfx", "hbm_dt_ntd", "hbm_dt_ntd_gfx",
    "hbm_burnin_8h", "hbm_burnin_24h",
];
```
在 C++ 中，这通常是 `std::vector<std::string>`（首次使用时在堆上分配）。Rust 的 `&'static [&'static str]` 生活在只读内存中 — 零运行时成本。

### 何时 clone() 是合适的

| **情况** | **为什么 clone 是可以的** | **示例** |
|--------------|--------------------|-----------|
| 用于线程的 `Arc::clone()` | 增加引用计数（约 1 ns），不复制数据 | `let flag = stop_flag.clone();` |
| 将数据移动到生成的线程 | 线程需要自己的副本 | `let ctx = ctx.clone(); thread::spawn(move \|\| { ... })` |
| 从 `&self` 字段中提取 | 不能从借用中移出 | `self.name.clone()` 当返回拥有的 `String` 时 |
| 包装在 `Option` 中的小型 `Copy` 类型 | `.copied()` 比 `.clone()` 更清晰 | `.get(0).copied()` 用于 `Option<&u32>` → `Option<u32>` |

### 真实示例：Arc::clone 用于线程共享
```rust
// 示例：workload.rs — Arc::clone 很便宜（引用计数增加）
let stop_flag = Arc::new(AtomicBool::new(false));
let stop_flag_clone = stop_flag.clone();   // 约 1 ns，无数据复制
let ctx_clone = ctx.clone();               // 克隆上下文以移动到线程

let sensor_handle = thread::spawn(move || {
    // ...使用 stop_flag_clone 和 ctx_clone
});
```

### 检查清单：我应该 clone 吗？
1. **我可以接受 `&str` / `&T` 而不是 `String` / `T` 吗？** → 借用，不要 clone
2. **我可以重构以避免需要两个所有者吗？** → 通过引用传递或使用作用域
3. **这是 `Arc::clone()` 吗？** → 没关系，它是 O(1)
4. **我是否正在将数据移动到线程/闭包中？** → Clone 是必要的
5. **我在热循环中克隆吗？** → 分析并考虑借用或 `Cow<T>`

----

## `Cow<'a, T>`：写时复制 — 能借用时借用，必须时克隆

`Cow`（写时复制）是一个枚举，持有**要么**借用的引用**要么**拥有的值。它是 Rust 中"尽可能避免分配，但需要修改时分配"的等价物。C++ 没有直接等价物 — 最接近的是一个有时返回 `const std::string&` 有时返回 `std::string` 的函数。

### 为什么 `Cow` 存在

```rust
// 没有 Cow — 您必须选择：总是借用 或 总是克隆
fn normalize(s: &str) -> String {          // 总是分配！
    if s.contains(' ') {
        s.replace(' ', "_")               // 新 String（需要分配）
    } else {
        s.to_string()                     // 不必要的分配！
    }
}

// 使用 Cow — 不变时借用，修改时分配
use std::borrow::Cow;

fn normalize(s: &str) -> Cow<'_, str> {
    if s.contains(' ') {
        Cow::Owned(s.replace(' ', "_"))    // 分配（必须修改）
    } else {
        Cow::Borrowed(s)                   // 零分配（直通）
    }
}
```

### `Cow` 如何工作

```rust
use std::borrow::Cow;

// Cow<'a, str> 本质上是：
// enum Cow<'a, str> {
//     Borrowed(&'a str),     // 零成本引用
//     Owned(String),          // 堆分配的拥有值
// }

fn greet(name: &str) -> Cow<'_, str> {
    if name.is_empty() {
        Cow::Borrowed("stranger")         // 静态字符串 — 无分配
    } else if name.starts_with(' ') {
        Cow::Owned(name.trim().to_string()) // 修改 — 需要分配
    } else {
        Cow::Borrowed(name)               // 直通 — 无分配
    }
}

fn main() {
    let g1 = greet("Alice");     // Cow::Borrowed("Alice")
    let g2 = greet("");          // Cow::Borrowed("stranger")
    let g3 = greet(" Bob ");     // Cow::Owned("Bob")

    // Cow<str> 实现 Deref<Target = str>，所以您可以将其用作 &str：
    println!("Hello, {g1}!");    // 工作 — Cow 自动解引用为 &str
    println!("Hello, {g2}!");
    println!("Hello, {g3}!");
}
```

### 真实用例：配置值规范化

```rust
use std::borrow::Cow;

/// 规范化 SKU 名称：修剪空白，小写。
/// 如果已经规范化则返回 Cow::Borrowed（零分配）。
fn normalize_sku(sku: &str) -> Cow<'_, str> {
    let trimmed = sku.trim();
    if trimmed == sku && sku.chars().all(|c| c.is_lowercase() || !c.is_alphabetic()) {
        Cow::Borrowed(sku)   // 已经规范化 — 无分配
    } else {
        Cow::Owned(trimmed.to_lowercase())  // 需要修改 — 分配
    }
}

fn main() {
    let s1 = normalize_sku("server-x1");   // Borrowed — 零分配
    let s2 = normalize_sku("  Server-X1 "); // Owned — 必须分配
    println!("{s1}, {s2}"); // "server-x1, server-x1"
}
```

### 何时使用 `Cow`

| **情况** | **使用 `Cow`？** |
|--------------|---------------|
| 函数大多数时候返回不变的输入 | ✅ 是 — 避免不必要的克隆 |
| 解析/规范化字符串（trim、lowercase、replace） | ✅ 是 — 输入通常已经有效 |
| 总是修改 — 每个代码路径都分配 | ❌ 否 — 直接返回 `String` |
| 简单直通（从不修改） | ❌ 否 — 直接返回 `&str` |
| 长期存储在结构体中的数据 | ❌ 否 — 使用 `String`（拥有的） |

> **C++ 比较**：`Cow<str>` 就像一个返回 `std::variant<std::string_view, std::string>` 的函数
> — 除了自动解引用和访问值时没有样板。

----

## `Weak<T>`：打破引用循环 — Rust 的 `weak_ptr`

`Weak<T>` 是 C++ `std::weak_ptr<T>` 的 Rust 等价物。它持有对 `Rc<T>` 或 `Arc<T>` 值的非拥有引用。值可以在 `Weak` 引用仍然存在时被释放 — 如果值消失了，调用 `upgrade()` 返回 `None`。

### 为什么 `Weak` 存在

`Rc<T>` 和 `Arc<T>` 如果两个值相互指向对方，则会创建引用循环 — 两者都不会达到 refcount 0，所以两者都不会被 drop（内存泄漏）。`Weak` 打破循环：