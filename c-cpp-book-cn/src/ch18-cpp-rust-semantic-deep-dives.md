## C++ → Rust 语义深入研究

> **您将学到：** C++ 概念到 Rust 没有明显等价物的详细映射 — 四个命名转换、SFINAE vs trait 约束、CRTP vs 关联类型，以及翻译过程中常见的摩擦点。

以下部分映射了没有明显 1:1 Rust 等价物的 C++ 概念。这些差异在翻译过程中经常绊倒 C++ 程序员。

### 转换层次结构：四个 C++ 转换 → Rust 等价物

C++ 有四个命名转换。Rust 用不同的、更明确的机制替换它们：

```cpp
// C++ 转换层次结构
int i = static_cast<int>(3.14);            // 1. 数值 / 向上转换
Derived* d = dynamic_cast<Derived*>(base); // 2. 运行时向下转换
int* p = const_cast<int*>(cp);              // 3. 移除 const
auto* raw = reinterpret_cast<char*>(&obj); // 4. 位级重新解释
```

| C++ 转换 | Rust 等价物 | 安全性 | 备注 |
|----------|----------------|--------|-------|
| `static_cast`（数值） | `as` 关键字 | 安全但可能截断/包装 | `let i = 3.14_f64 as i32;` — 截断为 3 |
| `static_cast`（数值，检查） | `From`/`Into` | 安全，编译时验证 | `let i: i32 = 42_u8.into();` — 仅加宽 |
| `static_cast`（数值，可能失败） | `TryFrom`/`TryInto` | 安全，返回 `Result` | `let i: u8 = 300_u16.try_into()?;` — 返回 Err |
| `dynamic_cast`（向下转换） | 枚举上的 `match` / `Any::downcast_ref` | 安全 | 枚举的模式匹配；trait 对象用 `Any` |
| `const_cast` | 无等价物 | | Rust 无法在安全代码中将 `&` → `&mut` 转换。使用 `Cell`/`RefCell` 进行内部可变性 |
| `reinterpret_cast` | `std::mem::transmute` | **`unsafe`** | 重新解释位模式。几乎总是错误的 — 优先使用 `from_le_bytes()` 等 |

```rust
// Rust 等价物：

// 1. 数值转换 — 优先使用 From/Into 而不是 `as`
let widened: u32 = 42_u8.into();             // 不会失败的加宽 — 始终优先
let truncated = 300_u16 as u8;                // ⚠ 包装为 44！静默数据丢失
let checked: Result<u8, _> = 300_u16.try_into(); // Err — 安全的可能失败转换

// 2. 向下转换：enum（优先）或 Any（需要时用于类型擦除）
use std::any::Any;

fn handle_any(val: &dyn Any) {
    if let Some(s) = val.downcast_ref::<String>() {
        println!("Got string: {s}");
    } else if let Some(n) = val.downcast_ref::<i32>() {
        println!("Got int: {n}");
    }
}

// 3. "const_cast" → 内部可变性（不需要 unsafe）
use std::cell::Cell;
struct Sensor {
    read_count: Cell<u32>,  // 通过 &self 变化
}
impl Sensor {
    fn read(&self) -> f64 {
        self.read_count.set(self.read_count.get() + 1); // &self，不是 &mut self
        42.0
    }
}

// 4. reinterpret_cast → transmute（几乎不需要）
// 优先使用安全替代方案：
let bytes: [u8; 4] = 0x12345678_u32.to_ne_bytes();  // ✅ 安全
let val = u32::from_ne_bytes(bytes);                   // ✅ 安全
// unsafe { std::mem::transmute::<u32, [u8; 4]>(val) } // ❌ 避免
```

> **指南**：在惯用 Rust 中，`as` 应该很少使用（对加宽使用 `From`/`Into`，对收窄使用 `TryFrom`/`TryInto`），`transmute` 应该很少见，`const_cast` 没有等价物，因为内部可变性类型使其不必要。

---

### 预处理器 → `cfg`、特性标志和 `macro_rules!`

C++ 严重依赖预处理器进行条件编译、常量和代码生成。Rust 用一流的语言特性替换所有这些。

#### `#define` 常量 → `const` 或 `const fn`

```cpp
// C++
#define MAX_RETRIES 5
#define BUFFER_SIZE (1024 * 64)
#define SQUARE(x) ((x) * (x))  // 宏 — 文本替换，无类型安全
```

```rust
// Rust — 类型安全、作用域、无文本替换
const MAX_RETRIES: u32 = 5;
const BUFFER_SIZE: usize = 1024 * 64;
const fn square(x: u32) -> u32 { x * x }  // 在编译时求值

// 可在 const 上下文中使用：
const AREA: u32 = square(12);  // 在编译时计算
static BUFFER: [u8; BUFFER_SIZE] = [0; BUFFER_SIZE];
```

#### `#ifdef` / `#if` → `#[cfg()]` 和 `cfg!()`

```cpp
// C++
#ifdef DEBUG
    log_verbose("Step 1 complete");
#endif

#if defined(LINUX) && !defined(ARM)
    use_x86_path();
#else
    use_generic_path();
#endif
```

```rust
// Rust — 基于属性的条件编译
#[cfg(debug_assertions)]
fn log_verbose(msg: &str) { eprintln!("[VERBOSE] {msg}"); }

#[cfg(not(debug_assertions))]
fn log_verbose(_msg: &str) { /* 在 release 中编译掉 */ }

// 组合条件：
#[cfg(all(target_os = "linux", target_arch = "x86_64"))]
fn use_x86_path() { /* ... */ }

#[cfg(not(all(target_os = "linux", target_arch = "x86_64")))]
fn use_generic_path() { /* ... */ }

// 运行时检查（条件仍然是编译时的，但在表达式中可用）：
if cfg!(target_os = "windows") {
    println!("Running on Windows");
}
```

#### Cargo.toml 中的特性标志

```toml
# Cargo.toml — 替换 #ifdef FEATURE_FOO
[features]
default = ["json"]
json = ["dep:serde_json"]       # 可选依赖
verbose-logging = []            # 无额外依赖的标志
gpu-support = ["dep:cuda-sys"]  # 可选 GPU 支持
```

```rust
// 基于特性标志的条件代码：
#[cfg(feature = "json")]
pub fn parse_config(data: &str) -> Result<Config, Error> {
    serde_json::from_str(data).map_err(Error::from)
}

#[cfg(feature = "verbose-logging")]
macro_rules! verbose {
    ($($arg:tt)*) => { eprintln!("[VERBOSE] {}", format!($($arg)*)); }
}
#[cfg(not(feature = "verbose-logging"))]
macro_rules! verbose {
    ($($arg:tt)*) => { }; // 编译为无
}
```

#### `#define MACRO(x)` → `macro_rules!`

```cpp
// C++ — 文本替换，臭名昭著的容易出错
#define DIAG_CHECK(cond, msg) \
    do { if (!(cond)) { log_error(msg); return false; } } while(0)
```

```rust
// Rust — 卫生的，类型检查的，在语法树上操作
macro_rules! diag_check {
    ($cond:expr, $msg:expr) => {
        if !($cond) {
            log_error($msg);
            return Err(DiagError::CheckFailed($msg.to_string()));
        }
    };
}

fn run_test() -> Result<(), DiagError> {
    diag_check!(temperature < 85.0, "GPU too hot");
    diag_check!(voltage > 0.8, "Rail voltage too low");
    Ok(())
}
```

| C++ 预处理器 | Rust 等价物 | 优势 |
|-----------------|----------------|--------|
| `#define PI 3.14` | `const PI: f64 = 3.14;` | 类型化、作用域化、对调试器可见 |
| `#define MAX(a,b) ((a)>(b)?(a):(b))` | `macro_rules!` 或泛型 `fn max<T: Ord>` | 无双重求值 bug |
| `#ifdef DEBUG` | `#[cfg(debug_assertions)]` | 编译器检查，无拼写错误风险 |
| `#ifdef FEATURE_X` | `#[cfg(feature = "x")]` | Cargo 管理特性；依赖感知 |
| `#include "header.h"` | `mod module;` + `use module::Item;` | 无文本包含，无 ODR 违规 |
| `#pragma once` | 不需要 | 每个 `.rs` 文件是一个模块 — 恰好包含一次 |

---

### 头文件和 `#include` → 模块和 `use`

在 C++ 中，编译模型围绕文本包含展开：

```cpp
// widget.h — 每个使用 Widget 的翻译单元都包含这个
#pragma once
#include <string>
#include <vector>

class Widget {
public:
    Widget(std::string name);
    void activate();
private:
    std::string name_;
    std::vector<int> data_;
};
```

```cpp
// widget.cpp — 单独的定义
#include "widget.h"
Widget::Widget(std::string name) : name_(std::move(name)) {}
void Widget::activate() { /* ... */ }
```

在 Rust 中，**没有头文件，没有前置声明，没有包含守卫**：

```rust
// src/widget.rs — 一个文件中的声明和定义
pub struct Widget {
    name: String,         // 默认私有
    data: Vec<i32>,
}

impl Widget {
    pub fn new(name: String) -> Self {
        Widget { name, data: Vec::new() }
    }
    pub fn activate(&self) { /* ... */ }
}
```

```rust
// src/main.rs — 通过模块路径导入
mod widget;  // 告诉编译器包含 src/widget.rs
use widget::Widget;

fn main() {
    let w = Widget::new("sensor".to_string());
    w.activate();
}
```

| C++ | Rust | 为什么更好 |
|-----|------|----------------|
| `#include "foo.h"` | `mod foo;` 在父级 + `use foo::Item;` | 无文本包含，无 ODR 违规 |
| `#pragma once` / 包含守卫 | 不需要 | 每个 `.rs` 文件是一个模块 — 编译一次 |
| 前置声明 | 不需要 | 编译器看到整个 crate；顺序无关 |
| `class Foo;`（不完整类型） | 不需要 | 无单独声明/定义分割 |
| 每个类的 `.h` + `.cpp` | 单一 `.rs` 文件 | 无声明/定义不匹配 bug |
| `using namespace std;` | `use std::collections::HashMap;` | 始终显式 — 无全局命名空间污染 |
| 嵌套 `namespace a::b` | 嵌套 `mod a { mod b { } }` 或 `a/b.rs` | 文件系统镜像模块树 |

---

### `friend` 和访问控制 → 模块可见性

C++ 使用 `friend` 授予特定类或函数访问私有成员的权限。Rust 没有 `friend` 关键字 — 相反，**隐私是模块作用域的**：

```cpp
// C++
class Engine {
    friend class Car;   // Car 可以访问私有成员
    int rpm_;
    void set_rpm(int r) { rpm_ = r; }
public:
    int rpm() const { return rpm_; }
};
```

```rust
// Rust — 同一模块中的项可以访问所有字段，不需要 `friend`
mod vehicle {
    pub struct Engine {
        rpm: u32,  // 对模块私有（不是对结构体私有！）
    }

    impl Engine {
        pub fn new() -> Self { Engine { rpm: 0 } }
        pub fn rpm(&self) -> u32 { self.rpm }
    }

    pub struct Car {
        engine: Engine,
    }

    impl Car {
        pub fn new() -> Self { Car { engine: Engine::new() } }

        // Car 可以访问 Engine 的私有字段，因为它们在同一个模块中！
        pub fn rev(&mut self) {
            self.engine.rpm = 3000;  // 这在 C++ 中需要 friend
        }
    }
}
```

> **对于 C++ 开发者**：Rust 的模块可见性比 `friend` 更简单、更一致。任何在同一模块中定义的代码都可以访问该模块的任何私有项 — 无需在每个基础上声明友谊。

---

### RAII 和析构函数 → `Drop` trait

C++ 使用 RAII（资源获取即初始化）和析构函数进行资源管理。Rust 有 `Drop` trait：

```cpp
// C++ — 析构函数自动调用
class FileHandle {
    FILE* f_;
public:
    FileHandle(const char* path) : f_(fopen(path, "r")) {}
    ~FileHandle() { if (f_) fclose(f_); }  // 自动清理
};
```

```rust
// Rust — Drop trait 实现
use std::fs::File;
use std::io::Read;

struct FileHandle {
    f: Option<File>,
}

impl Drop for FileHandle {
    fn drop(&mut self) {
        if let Some(mut f) = self.f.take() {
            // 清理逻辑
            let _ = f.sync_all();
        }
    }
}
```

---

### 运算符重载 → `impl Trait for Type`

C++ 使用 `operator overloads`。Rust 使用标准 trait 实现：

| C++ | Rust |
|-----|------|
| `operator+(const A& a, const A& b)` | `impl Add for A { fn add(self, rhs: A) -> Self }` |
| `operator<<(ostream&, const T&)` | `impl fmt::Display for T { fn fmt(...) }` |
| `operator==(const T&, const T&)` | `impl PartialEq for T { fn eq(...) }` |
| `operator[]` | `impl Index<usize> for T { fn index(...) }` |

---

### 移动语义 → 默认移动语义

C++ 有移动语义。Rust 有相同的概念，但默认启用：

```cpp
// C++ — 移动语义需要显式
class Buffer {
    std::vector<int> data_;
public:
    Buffer(Buffer&& other) noexcept : data_(std::move(other.data_)) {}
};
```

```rust
// Rust — 所有类型默认可移动
struct Buffer {
    data: Vec<i32>,
}

// Rust 自动为所有类型实现移动语义（除非您选择实现 Copy）
fn use_buffer(buf: Buffer) { /* ... */ }

let buf = Buffer { data: vec![1, 2, 3] };
use_buffer(buf);  // buf 被移动到函数中
// buf 在这里不再可用 — 编译器知道
```