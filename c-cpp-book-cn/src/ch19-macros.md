## Rust 宏：从预处理器到元编程

> **您将学到：** Rust 宏如何工作，何时使用它们而不是函数或泛型，以及它们如何替换 C/C++ 预处理器。到本章结束时，您可以编写自己的 `macro_rules!` 宏并理解 `#[derive(Debug)]` 在幕后做什么。

宏是您最早在 Rust 中遇到的东西之一（第一行的 `println!("hello")`），但却是大多数课程最后解释的东西之一。本章修复这个。

### 为什么宏存在

函数和泛型处理 Rust 中的大多数代码重用。宏填补类型系统无法触及的空白：

| 需求 | 函数/泛型？ | 宏？ | 为什么 |
|------|-------------------|--------|-----|
| 计算一个值 | ✅ `fn max<T: Ord>(a: T, b: T) -> T` | — | 类型系统处理它 |
| 接受可变数量的参数 | ❌ Rust 没有可变参数函数 | ✅ `println!("{} {}", a, b)` | 宏接受任意数量的 token |
| 生成重复的 `impl` 块 | ❌ 仅靠泛型无法实现 | ✅ `macro_rules!` | 宏在编译时生成代码 |
| 在编译时运行代码 | ❌ `const fn` 有限 | ✅ 过程宏 | 完整的 Rust 代码在编译时运行 |
| 有条件地包含代码 | ❌ | ✅ `#[cfg(...)]` | 属性宏控制编译 |

如果您来自 C/C++，将宏视为*预处理器的唯一正确替代品* — 除了它们在语法树上操作而不是原始文本，所以它们是卫生的（无意外名称冲突）且类型感知。

> **对于 C 开发者**：Rust 宏完全替换 `#define`。没有文本预处理器。见[第 18 章](ch18-cpp-rust-semantic-deep-dives.md) 获取完整的预处理器 → Rust 映射。

---

## 使用 `macro_rules!` 的声明式宏

声明式宏（也称为"示例宏"）是 Rust 最常见的宏形式。它们使用模式匹配在语法上，类似于在值上的 `match`。

### 基本语法

```rust
macro_rules! say_hello {
    () => {
        println!("Hello!");
    };
}

fn main() {
    say_hello!();  // 展开为：println!("Hello!");
}
```

名称后面的 `!` 告诉您（和编译器）这是宏调用。

### 带参数的模式匹配

宏使用 fragment specifier 在*token 树*上匹配：

```rust
macro_rules! greet {
    // 模式 1：无参数
    () => {
        println!("Hello, world!");
    };
    // 模式 2：一个表达式参数
    ($name:expr) => {
        println!("Hello, {}!", $name);
    };
}

fn main() {
    greet!();           // "Hello, world!"
    greet!("Rust");     // "Hello, Rust!"
}
```

#### Fragment specifier 参考

| Specifier | 匹配 | 示例 |
|-----------|---------|---------|
| `$x:expr` | 任何表达式 | `42`、`a + b`、`foo()` |
| `$x:ty` | 一个类型 | `i32`、`Vec<String>`、`&str` |
| `$x:ident` | 一个标识符 | `foo`、`my_var` |
| `$x:pat` | 一个模式 | `Some(x)`、`_`、`(a, b)` |
| `$x:stmt` | 一个语句 | `let x = 5;` |
| `$x:block` | 一个块 | `{ println!("hi"); 42 }` |
| `$x:literal` | 一个字面量 | `42`、`"hello"`、`true` |
| `$x:tt` | 单个 token 树 | 任何东西 — 通配符 |
| `$x:item` | 一个项（fn、struct、impl 等） | `fn foo() {}` |

### 重复 — 杀手级功能

C/C++ 宏不能循环。Rust 宏可以重复模式：

```rust
macro_rules! make_vec {
    // 匹配零个或多个逗号分隔的表达式
    ( $( $element:expr ),* ) => {
        {
            let mut v = Vec::new();
            $( v.push($element); )*  // 为每个匹配的元素重复
            v
        }
    };
}

fn main() {
    let v = make_vec![1, 2, 3, 4, 5];
    println!("{v:?}");  // [1, 2, 3, 4, 5]
}
```

`$( ... ),*` 语法意味着"匹配零个或多个这个模式，用逗号分隔。"展开中的 `$( ... )*` 为每个匹配重复一次。

> **`vec![]` 在标准库中就是这样实现的。** 实际源代码是：
> ```rust
> macro_rules! vec {
>     () => { Vec::new() };
>     ($elem:expr; $n:expr) => { vec::from_elem($elem, $n) };
>     ($($x:expr),+ $(,)?) => { <[_]>::into_vec(Box::new([$($x),+])) };
> }
> ```
> 末尾的 `$(,)?` 允许可选的尾随逗号。

#### 重复运算符

| 运算符 | 含义 | 示例 |
|----------|---------|---------|
| `$( ... )*` | 零个或多个 | `vec![]`、`vec![1]`、`vec![1, 2, 3]` |
| `$( ... )+` | 一个或多个 | 需要至少一个元素 |
| `$( ... )?` | 零个或一个 | 可选元素 |

### 实用示例：构建 `hashmap!` 构造函数

标准库有 `vec![]` 但没有 `hashmap!{}`。让我们构建一个：

```rust
macro_rules! hashmap {
    ( $( $key:expr => $value:expr ),* $(,)? ) => {
        {
            let mut map = std::collections::HashMap::new();
            $( map.insert($key, $value); )*
            map
        }
    };
}

fn main() {
    let scores = hashmap! {
        "Alice" => 95,
        "Bob" => 87,
        "Carol" => 92,  // 尾随逗号 OK，感谢 $(,)?
    };
    println!("{scores:?}");
}
```

### 实用示例：诊断检查宏

嵌入式/诊断代码中常见的模式 — 检查条件并返回错误：

```rust
use thiserror::Error;

#[derive(Error, Debug)]
enum DiagError {
    #[error("Check failed: {0}")]
    CheckFailed(String),
}

macro_rules! diag_check {
    ($cond:expr, $msg:expr) => {
        if !($cond) {
            return Err(DiagError::CheckFailed($msg.to_string()));
        }
    };
}

fn run_diagnostics(temp: f64, voltage: f64) -> Result<(), DiagError> {
    diag_check!(temp < 85.0, "GPU too hot");
    diag_check!(voltage > 0.8, "Rail voltage too low");
    diag_check!(voltage < 1.5, "Rail voltage too high");
    println!("All checks passed");
    Ok(())
}
```

> **C/C++ 比较：**
> ```c
> // C 预处理器 — 文本替换，无类型安全，无卫生性
> #define DIAG_CHECK(cond, msg) \
>     do { if (!(cond)) { log_error(msg); return -1; } } while(0)
> ```
> Rust 版本返回一个适当的 `Result` 类型，无双重求值风险，编译器检查 `$cond` 是否实际是一个 `bool` 表达式。

### 卫生性：为什么 Rust 宏是安全的

C/C++ 宏 bug 经常来自名称冲突：

```c
// C：危险 — `x` 可能遮蔽调用者的 `x`
#define SQUARE(x) ((x) * (x))
int x = 5;
int result = SQUARE(x++);  // UB：x 增加了两次！
```

Rust 宏是**卫生的** — 在宏内部创建的变量不会泄漏出去：

```rust
macro_rules! make_x {
    () => {
        let x = 42;  // 这个 `x` 作用域限于宏展开
    };
}

fn main() {
    let x = 10;
    make_x!();
    println!("{x}");  // 打印 10，不是 42 — 卫生性防止冲突
}
```

宏的 `x` 和调用者的 `x` 被编译器视为不同的变量，即使它们具有相同的名称。**这对于 C 预处理器是不可能的。**

---

## 常见标准库宏

您从第 1 章就在使用这些 — 以下是它们实际做的事情：

| 宏 | 做什么 | 展开为（简化） |
|-------|-------------|------------------------|
| `println!("{}", x)` | 格式化并打印到 stdout + 换行 | `std::io::_print(format_args!(...))` |
| `eprintln!("{}", x)` | 打印到 stderr + 换行 | 同上但到 stderr |
| `format!("{}", x)` | 格式化为 `String` | 分配并返回 `String` |
| `vec![1, 2, 3]` | 用元素创建 `Vec` | `Vec::from([1, 2, 3])`（大约） |
| `todo!()` | 标记未完成的代码 | `panic!("not yet implemented")` |
| `unimplemented!()` | 标记故意未实现的代码 | `panic!("not implemented")` |
| `unreachable!()` | 标记编译器无法证明不可达的代码 | `panic!("unreachable")` |
| `assert!(cond)` | 条件为假时 panic | `if !cond { panic!(...) }` |
| `assert_eq!(a, b)` | 值不相等时 panic | 失败时显示两个值 |
| `dbg!(expr)` | 打印表达式 + 值到 stderr，返回值 | `eprintln!("[file:line] expr = {:#?}", &expr); expr` |
| `include_str!("file.txt")` | 在编译时将文件内容作为 `&str` 嵌入 | 在编译期间读取文件 |
| `include_bytes!("data.bin")` | 在编译时将文件内容作为 `&[u8]` 嵌入 | 在编译期间读取文件 |
| `cfg!(condition)` | 编译时条件作为 `bool` | 基于目标返回 `true` 或 `false` |
| `env!("VAR")` | 在编译时读取环境变量 | 如果未设置则编译失败 |
| `concat!("a", "b")` | 在编译时连接字面量 | `"ab"` |

### `dbg!` — 您每天都会使用的调试宏

```rust
fn factorial(n: u32) -> u32 {
    if dbg!(n <= 1) {     // 打印：[src/main.rs:2] n <= 1 = false
        dbg!(1)           // 打印：[src/main.rs:3] 1 = 1
    } else {
        dbg!(n * factorial(n - 1))  // 打印所有中间值
    }
}

fn main() {
    dbg!(factorial(4));   // 打印所有递归调用及 file:line
}
```

`dbg!` 返回它包装的值，所以您可以将其插入任何地方而不改变程序行为。它打印到 stderr（不是 stdout），所以不会干扰程序输出。**在提交代码前删除所有 `dbg!` 调用。**

### 格式字符串语法

由于 `println!`、`format!`、`eprintln!` 和 `write!` 都使用相同的格式机制，以下是快速参考：

```rust
let name = "sensor";
let value = 3.14159;
let count = 42;

println!("{name}");                    // 按名称（Rust 1.58+）
println!("{}", name);                  // 按位置
println!("{value:.2}");                // 2 位小数："3.14"
println!("{count:>10}");               // 右对齐，宽度 10："        42"
println!("{count:0>10}");              // 零填充："0000000042"
println!("{count:#06x}");             // 带前缀的十六进制："0x002a"
println!("{count:#010b}");             // 带前缀的二进制："0b00101010"
println!("{value:?}");                 // Debug 格式
println!("{value:#?}");                // 漂亮打印的 Debug 格式
```

> **对于 C 开发者**：将这视为类型安全的 `printf` — 编译器检查 `{:.2}` 是否应用于浮点数而不是字符串。无 `%s`/`%d` 格式不匹配 bug。
>
> **对于 C++ 开发者**：这替换了 `std::cout << std::fixed << std::setprecision(2) << value` 为一个简单易读的格式字符串。

---

## Derive 宏

您在这本书中几乎每个结构体上都见过 `#[derive(...)]`：

```rust
#[derive(Debug, Clone, PartialEq)]
struct Point {
    x: f64,
    y: f64,
}
```

`#[derive(Debug)]` 是一个**派生宏** — 一种特殊的过程宏，自动生成 trait 实现。以下是它生成的内容（简化）：

```rust
// #[derive(Debug)] 为 Point 生成的内容：
impl std::fmt::Debug for Point {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.debug_struct("Point")
            .field("x", &self.x)
            .field("y", &self.y)
            .finish()
    }
}
```

### 常见派生 trait

| Trait | 何时派生 |
|-------|---------|
| `Debug` | 始终 — 用于调试输出 |
| `Clone` | 如果类型应该可复制 |
| `Copy` | 如果类型应该隐式复制（小型简单类型） |
| `PartialEq` | 如果类型应该可比较相等 |
| `Eq` | 如果相等比较是自反的 |
| `PartialOrd` | 如果类型有顺序 |
| `Ord` | 如果顺序是全序的 |
| `Hash` | 如果类型将用作 HashMap 键 |
| `Default` | 如果有合理的默认值 |
| `Serialize` / `Deserialize` | 如果使用 serde 进行 JSON/YAML 等序列化 |

---

## 过程宏简介

`macro_rules!` 是声明式宏。Rust 还有**过程宏**，它们像函数一样运行并操纵语法树。

### 三种过程宏

1. **函数式宏**（Function-like macros）：`my_macro!(...)`
2. **派生宏**（Derive macros）：`#[derive(MyTrait)]`
3. **属性宏**（Attribute macros）：`#[my_attribute]`

### 示例：构建一个简单的派生宏

```rust
// my-macro/src/lib.rs
use proc_macro::TokenStream;
use quote::quote;

#[proc_macro_derive(Hello)]
pub fn hello_derive(input: TokenStream) -> TokenStream {
    let ast = syn::parse_macro_input!(input as DeriveInput);
    let name = &ast.ident;

    quote! {
        impl #name {
            fn hello() {
                println!("Hello, {}!", stringify!(#name));
            }
        }
    }.into()
}
```

```rust
// 在用户代码中使用：
use my_macro::Hello;

#[derive(Hello)]
struct Foo;

fn main() {
    Foo::hello();  // 打印："Hello, Foo!"
}
```

> **注意**：编写过程宏是一个高级主题。本节旨在帮助您理解 `#[derive(...)]` 宏在幕后做什么，而不是教您编写自己的过程宏。

---

## 何时使用宏 vs 函数

| 需求 | 解决方案 |
|------|----------|
| 计算一个值 | 函数 |
| 接受可变数量的参数 | 宏 |
| 生成重复代码 | 宏 |
| 类型安全 | 函数（优先） |
| 在编译时求值 | `const fn` 或宏 |
| 条件编译 | `#[cfg(...)]` |

> **经验法则**：首先尝试函数或泛型。只有在类型系统无法表达您需要的内容时才使用宏。