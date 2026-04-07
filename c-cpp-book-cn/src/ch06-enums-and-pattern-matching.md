# Rust 枚举类型

> **您将学到：** Rust 枚举作为可辨识联合（正确实现的标签联合）、用于穷尽模式匹配的 `match`，以及枚举如何以编译器强制安全的方式取代 C++ 类层次结构和 C 标签联合。

- 枚举类型是可辨识联合，即它们是多个可能不同类型的和类型，带有一个标识特定变体的标签
    - 对于 C 开发者：Rust 中的枚举可以携带数据（正确实现的标签联合 — 编译器跟踪哪个变体是活跃的）
    - 对于 C++ 开发者：Rust 枚举类似于 `std::variant`，但具有穷尽模式匹配，没有 `std::get` 异常，也没有 `std::visit` 样板
    - `enum` 的大小是最大可能类型的大小。各个变体彼此不相关，可以是完全不同的类型
    - `enum` 类型是语言最强大的特性之一 — 它们取代了 C++ 中的整个类层次结构（更多内容见案例研究）
```rust
fn main() {
    enum Numbers {
        Zero,
        SmallNumber(u8),
        BiggerNumber(u32),
        EvenBiggerNumber(u64),
    }
    let a = Numbers::Zero;
    let b = Numbers::SmallNumber(42);
    let c : Numbers = a; // Ok -- a 的类型是 Numbers
    let d : Numbers = b; // Ok -- b 的类型是 Numbers
}
```
----
# Rust match 语句
- Rust `match` 是 C"switch"的增强版
    - `match` 可用于对简单数据类型、`struct`、`enum` 进行模式匹配
    - `match` 语句必须是穷尽的，即它们必须覆盖给定 `type` 的所有可能情况。`_` 可用于"其他全部"情况的通配符
    - `match` 可以返回一个值，但所有分支（`=>`）必须返回相同类型的值

```rust
fn main() {
    let x = 42;
    // 在这种情况下，_ 覆盖除明确列出的数字外的所有数字
    let is_secret_of_life = match x {
        42 => true, // 返回类型是布尔值
        _ => false, // 返回类型是布尔值
        // 这不会编译，因为返回类型不是布尔值
        // _ => 0  
    };
    println!("{is_secret_of_life}");
}
```

# Rust match 语句
- `match` 支持范围、布尔过滤器和 `if` guard 语句
```rust
fn main() {
    let x = 42;
    match x {
        // 注意 =41 确保包含性范围
        0..=41 => println!("Less than the secret of life"),
        42 => println!("Secret of life"),
        _ => println!("More than the secret of life"),
    }
    let y = 100;
    match y {
        100 if x == 43 => println!("y is 100% not secret of life"),
        100 if x == 42 => println!("y is 100% secret of life"),
        _ => (),    // 什么都不做
    }
}
```

# Rust match 语句
- `match` 和 `enum` 通常组合使用
    - match 语句可以"绑定"包含的值到变量。如果值无关紧要则使用 `_`
    - `matches!` 宏可用于匹配特定变体
```rust
fn main() {
    enum Numbers {
        Zero,
        SmallNumber(u8),
        BiggerNumber(u32),
        EvenBiggerNumber(u64),
    }
    let b = Numbers::SmallNumber(42);
    match b {
        Numbers::Zero => println!("Zero"),
        Numbers::SmallNumber(value) => println!("Small number {value}"),
        Numbers::BiggerNumber(_) | Numbers::EvenBiggerNumber(_) => println!("Some BiggerNumber or EvenBiggerNumber"),
    }
    
    // 特定变体的布尔测试
    if matches!(b, Numbers::Zero | Numbers::SmallNumber(_)) {
        println!("Matched Zero or small number");
    }
}
```

# Rust match 语句
- `match` 也可以使用解构和切片进行匹配
```rust
fn main() {
    struct Foo {
        x: (u32, bool),
        y: u32
    }
    let f = Foo {x: (42, true), y: 100};
    match f {
        // 将 x 的值捕获到名为 tuple 的变量中
        Foo{y: 100, x : tuple} => println!("Matched x: {tuple:?}"),
        _ => ()
    }
    let a = [40, 41, 42];
    match a {
        // 切片的最后一个元素必须是 42。使用 @ 绑定匹配
        [rest @ .., 42] => println!("{rest:?}"),
        // 切片的第一个元素必须是 42。使用 @ 绑定匹配
        [42, rest @ ..] => println!("{rest:?}"),
        _ => (),
    }
}
```

# 练习：使用 match 和枚举实现加法和减法

🟢 **入门**

- 编写一个对无符号 64 位数字执行算术运算的函数
- **步骤 1**：定义运算枚举：
```rust
enum Operation {
    Add(u64, u64),
    Subtract(u64, u64),
}
```
- **步骤 2**：定义结果枚举：
```rust
enum CalcResult {
    Ok(u64),                    // 成功结果
    Invalid(String),            // 错误消息表示无效操作
}
```
- **步骤 3**：实现 `calculate(op: Operation) -> CalcResult`
    - 对于 Add：返回 Ok(sum)
    - 对于 Subtract：如果 first >= second，返回 Ok(difference)，否则返回 Invalid("Underflow")
- **提示**：在函数中使用模式匹配：
```rust
match op {
    Operation::Add(a, b) => { /* 您的代码 */ },
    Operation::Subtract(a, b) => { /* 您的代码 */ },
}
```

<details><summary>解决方案（点击展开）</summary>

```rust
enum Operation {
    Add(u64, u64),
    Subtract(u64, u64),
}

enum CalcResult {
    Ok(u64),
    Invalid(String),
}

fn calculate(op: Operation) -> CalcResult {
    match op {
        Operation::Add(a, b) => CalcResult::Ok(a + b),
        Operation::Subtract(a, b) => {
            if a >= b {
                CalcResult::Ok(a - b)
            } else {
                CalcResult::Invalid("Underflow".to_string())
            }
        }
    }
}

fn main() {
    match calculate(Operation::Add(10, 20)) {
        CalcResult::Ok(result) => println!("10 + 20 = {result}"),
        CalcResult::Invalid(msg) => println!("Error: {msg}"),
    }
    match calculate(Operation::Subtract(5, 10)) {
        CalcResult::Ok(result) => println!("5 - 10 = {result}"),
        CalcResult::Invalid(msg) => println!("Error: {msg}"),
    }
}
// 输出：
// 10 + 20 = 30
// Error: Underflow
```

</details>

# Rust 关联方法
- `impl` 可以为 `struct`、`enum` 等类型定义关联方法
    - 方法可以选择将 `self` 作为参数。`self` 在概念上类似于在 C 中将指向结构体的指针作为第一个参数传递，或 C++ 中的 `this`
    - 对 `self` 的引用可以是不可变的（默认：`&self`）、可变的（`&mut self`）或 `self`（转移所有权）
    - `Self` 关键字可用作类型的快捷方式
```rust
struct Point {x: u32, y: u32}
impl Point {
    fn new(x: u32, y: u32) -> Self {
        Point {x, y}
    }
    fn increment_x(&mut self) {
        self.x += 1;
    }
}
fn main() {
    let mut p = Point::new(10, 20);
    p.increment_x();
}
```

# 练习：Point 加法和变换

🟡 **进阶** — 需要理解移动与借用的方法签名
- 为 `Point` 实现以下关联方法
    - `add()` 将接受另一个 `Point`，并就地增加 x 和 y 值（提示：使用 `&mut self`）
    - `transform()` 将消耗现有的 `Point`（提示：使用 `self`），并通过将 x 和 y 平方返回一个新的 `Point`

<details><summary>解决方案（点击展开）</summary>

```rust
struct Point { x: u32, y: u32 }

impl Point {
    fn new(x: u32, y: u32) -> Self {
        Point { x, y }
    }
    fn add(&mut self, other: &Point) {
        self.x += other.x;
        self.y += other.y;
    }
    fn transform(self) -> Point {
        Point { x: self.x * self.x, y: self.y * self.y }
    }
}

fn main() {
    let mut p1 = Point::new(2, 3);
    let p2 = Point::new(10, 20);
    p1.add(&p2);
    println!("After add: x={}, y={}", p1.x, p1.y);           // x=12, y=23
    let p3 = p1.transform();
    println!("After transform: x={}, y={}", p3.x, p3.y);     // x=144, y=529
    // p1 不再可访问 — transform() 消耗了它
}
```

</details>

----