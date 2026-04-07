# Rust From 和 Into trait

> **您将学到：** Rust 的类型转换 trait — 用于可靠转换的 `From<T>` 和 `Into<T>`，用于可能失败转换的 `TryFrom` 和 `TryInto`。实现 `From` 即可免费获得 `Into`。取代 C++ 转换运算符和构造函数。

- `From` 和 `Into` 是互补的 trait，促进类型转换
- 类型通常实现 `From` trait。`String::from()` 从 "&str" 转换到 `String`，编译器可以自动派生 `&str.into`
```rust
struct Point {x: u32, y: u32}
// 从元组构造 Point
impl From<(u32, u32)> for Point {
    fn from(xy : (u32, u32)) -> Self {
        Point {x : xy.0, y: xy.1}       // 使用元组元素构造 Point
    }
}
fn main() {
    let s = String::from("Rust");
    let x = u32::from(true);
    let p = Point::from((40, 42));
    // let p : Point = (40.42)::into(); // 上述的替代形式
    println!("s: {s} x:{x} p.x:{} p.y {}", p.x, p.y);
}
```

# 练习：From 和 Into
- 为 `Point` 实现 `From` trait，转换为名为 `TransposePoint` 的类型。`TransposePoint` 交换 `Point` 的 `x` 和 `y` 元素

<details><summary>解决方案（点击展开）</summary>

```rust
struct Point { x: u32, y: u32 }
struct TransposePoint { x: u32, y: u32 }

impl From<Point> for TransposePoint {
    fn from(p: Point) -> Self {
        TransposePoint { x: p.y, y: p.x }
    }
}

fn main() {
    let p = Point { x: 10, y: 20 };
    let tp = TransposePoint::from(p);
    println!("Transposed: x={}, y={}", tp.x, tp.y);  // x=20, y=10

    // 使用 .into() — 当 From 实现后自动工作
    let p2 = Point { x: 3, y: 7 };
    let tp2: TransposePoint = p2.into();
    println!("Transposed: x={}, y={}", tp2.x, tp2.y);  // x=7, y=3
}
// 输出：
// Transposed: x=20, y=10
// Transposed: x=7, y=3
```

</details>

# Rust Default trait
- `Default` 可用于为类型实现默认值
    - 类型可以使用 `Derive` 宏与 `Default` 或提供自定义实现
```rust
#[derive(Default, Debug)]
struct Point {x: u32, y: u32}
#[derive(Debug)]
struct CustomPoint {x: u32, y: u32}
impl Default for CustomPoint {
    fn default() -> Self {
        CustomPoint {x: 42, y: 42}
    }
}
fn main() {
    let x = Point::default();   // 创建一个 Point{0, 0}
    println!("{x:?}");
    let y = CustomPoint::default();
    println!("{y:?}");
}
```

### Rust Default trait
- `Default` trait 有几个用例，包括
    - 执行部分复制并使用默认初始化其余部分
    - 在 `unwrap_or_default()` 等方法中为 `Option` 类型提供默认替代
```rust
#[derive(Debug)]
struct CustomPoint {x: u32, y: u32}
impl Default for CustomPoint {
    fn default() -> Self {
        CustomPoint {x: 42, y: 42}
    }
}
fn main() {
    let x = CustomPoint::default();
    // 覆盖 y，但让其余元素保持默认值
    let y = CustomPoint {y: 43, ..CustomPoint::default()};
    println!("{x:?} {y:?}");
    let z : Option<CustomPoint> = None;
    // 尝试将 unwrap_or_default() 改为 unwrap()
    println!("{:?}", z.unwrap_or_default());
}
```

### 其他 Rust 类型转换
- Rust 不支持隐式类型转换，`as` 可用于**显式**转换
- `as` 应谨慎使用，因为它会受到缩小等导致数据丢失的影响。一般来说，尽可能优先使用 `into()` 或 `from()`
```rust
fn main() {
    let f = 42u8;
    // let g : u32 = f;    // 不会编译
    let g = f as u32;      // 可以，但不推荐。受到缩小规则约束
    let g : u32 = f.into(); // 最佳形式；可靠且由编译器检查
    //let k : u8 = f.into();  // 编译失败；缩小可能导致数据丢失

    // 尝试缩小操作需要使用 try_into
    if let Ok(k) = TryInto::<u8>::try_into(g) {
        println!("{k}");
    }
}
```