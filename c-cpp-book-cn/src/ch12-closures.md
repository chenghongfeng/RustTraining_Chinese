# Rust 闭包

> **您将学到：** 闭包作为匿名函数、三种捕获 trait（`Fn`、`FnMut`、`FnOnce`）、`move` 闭包，以及 Rust 闭包如何与 C++ lambda 比较 — 自动捕获分析而不是手动 `[&]`/`[=]` 规范。

- 闭包是可以在其环境中捕获变量的匿名函数
    - C++ 等价物：lambda（`[&](int x) { return x + 1; }`）
    - 关键区别：Rust 闭包有**三种**捕获 trait（`Fn`、`FnMut`、`FnOnce`），编译器自动选择
    - C++ 捕获模式（`[=]`、`[&]`、`[this]`）是手动的，容易出错（悬挂 `[&]`！）
    - Rust 的借用检查器在编译时防止悬挂捕获
- 闭包可以通过 `||` 符号识别。类型的参数包含在 `||` 中，可以使用类型推断
- 闭包经常与迭代器结合使用（下一个主题）
```rust
fn add_one(x: u32) -> u32 {
    x + 1
}
fn main() {
    let add_one_v1 = |x : u32| {x + 1}; // 显式指定类型
    let add_one_v2 = |x| {x + 1};   // 类型从调用站点推断
    let add_one_v3 = |x| x+1;   // 对于单行函数允许
    println!("{} {} {} {}", add_one(42), add_one_v1(42), add_one_v2(42), add_one_v3(42) );
}
```


# 练习：闭包和捕获

🟡 **中级**

- 创建一个闭包，从封闭作用域捕获 `String` 并附加到它（提示：使用 `move`）
- 创建一个闭包向量：`Vec<Box<dyn Fn(i32) -> i32>>`，包含加 1、乘以 2 和平方输入的闭包。迭代向量并将每个闭包应用于数字 5

<details><summary>解决方案（点击展开）</summary>

```rust
fn main() {
    // 第 1 部分：捕获并附加到 String 的闭包
    let mut greeting = String::from("Hello");
    let mut append = |suffix: &str| {
        greeting.push_str(suffix);
    };
    append(", world");
    append("!");
    println!("{greeting}");  // "Hello, world!"

    // 第 2 部分：闭包向量
    let operations: Vec<Box<dyn Fn(i32) -> i32>> = vec![
        Box::new(|x| x + 1),      // 加 1
        Box::new(|x| x * 2),      // 乘以 2
        Box::new(|x| x * x),      // 平方
    ];

    let input = 5;
    for (i, op) in operations.iter().enumerate() {
        println!("Operation {i} on {input}: {}", op(input));
    }
}
// 输出：
// Hello, world!
// Operation 0 on 5: 6
// Operation 1 on 5: 10
// Operation 2 on 5: 25
```

</details>

# Rust 迭代器
- 迭代器是 Rust 最强大的功能之一。它们支持对集合执行操作的优雅方法，包括过滤（`filter()`）、转换（`map()`）、过滤和映射（`filter_and_map()`）、搜索（`find()`）等等
- 在下面的例子中，`|&x| *x >= 42` 是一个执行相同比较的闭包。`|x| println!("{x}")` 是另一个闭包
```rust
fn main() {
    let a = [0, 1, 2, 3, 42, 43];
    for x in &a {
        if *x >= 42 {
            println!("{x}");
        }
    }
    // 与上面相同
    a.iter().filter(|&x| *x >= 42).for_each(|x| println!("{x}"))
}
```

# Rust 迭代器
- 迭代器的一个关键特性是大多数都是**惰性的**，即它们在被求值之前什么都不做。例如，`a.iter().filter(|&x| *x >= 42);` 没有 `for_each` 就不会执行**任何操作**。当编译器检测到这种情况时会发出明确警告
```rust
fn main() {
    let a = [0, 1, 2, 3, 42, 43];
    // 为每个元素加 1 并打印
    let _ = a.iter().map(|x|x + 1).for_each(|x|println!("{x}"));
    let found = a.iter().find(|&x|*x == 42);
    println!("{found:?}");
    // 计算元素数量
    let count = a.iter().count();
    println!("{count}");
}
```

# Rust 迭代器
- `collect()` 方法可用于将结果收集到单独的集合中
    - 在下面的 `Vec<_>` 中的 `_` 等价于 `map` 返回类型的通配符。例如，我们甚至可以从 `map` 返回 `String`
```rust
fn main() {
    let a = [0, 1, 2, 3, 42, 43];
    let squared_a : Vec<_> = a.iter().map(|x|x*x).collect();
    for x in &squared_a {
        println!("{x}");
    }
    let squared_a_strings : Vec<_> = a.iter().map(|x|(x*x).to_string()).collect();
    // 这些实际上是字符串表示
    for x in &squared_a_strings {
        println!("{x}");
    }
}
```

# 练习：Rust 迭代器

🟢 **入门**
- 创建一个由奇数和偶数元素组成的整数数组。迭代数组并将其拆分为两个不同的向量，每个向量分别包含偶数和奇数元素
- 可以在单次遍历中完成吗（提示：使用 `partition()`）？

<details><summary>解决方案（点击展开）</summary>

```rust
fn main() {
    let numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

    // 方法 1：手动迭代
    let mut evens = Vec::new();
    let mut odds = Vec::new();
    for n in numbers {
        if n % 2 == 0 {
            evens.push(n);
        } else {
            odds.push(n);
        }
    }
    println!("Evens: {evens:?}");
    println!("Odds:  {odds:?}");

    // 方法 2：使用 partition() 单次遍历
    let (evens, odds): (Vec<i32>, Vec<i32>) = numbers
        .into_iter()
        .partition(|n| n % 2 == 0);
    println!("Evens (partition): {evens:?}");
    println!("Odds  (partition): {odds:?}");
}
// 输出：
// Evens: [2, 4, 6, 8, 10]
// Odds:  [1, 3, 5, 7, 9]
// Evens (partition): [2, 4, 6, 8, 10]
// Odds  (partition): [1, 3, 5, 7, 9]
```

</details>

> **生产模式**：参见 [使用闭包折叠赋值金字塔](ch17-3-collapsing-assignment-pyramids.md#collapsing-assignment-pyramids-with-closures) 了解来自生产 Rust 代码的真实迭代器链（`.map().collect()`、`.filter().collect()`、`.find_map()`）。

### 迭代器强力工具：取代 C++ 循环的方法

以下迭代器适配器在生产 Rust 代码中**广泛使用**。C++ 有 `<algorithm>` 和 C++20 ranges，但 Rust 的迭代器链更具可组合性，使用更广泛。

#### `enumerate` — 索引 + 值（取代 `for (int i = 0; ...)`）

```rust
let sensors = vec!["temp0", "temp1", "temp2"];
for (idx, name) in sensors.iter().enumerate() {
    println!("Sensor {idx}: {name}");
}
// Sensor 0: temp0
// Sensor 1: temp1
// Sensor 2: temp2
```

C++ 等价物：`for (size_t i = 0; i < sensors.size(); ++i) { auto& name = sensors[i]; ... }`

#### `zip` — 将两个迭代器的元素配对（取代并行索引循环）

```rust
let names = ["gpu0", "gpu1", "gpu2"];
let temps = [72.5, 68.0, 75.3];

let report: Vec<String> = names.iter()
    .zip(temps.iter())
    .map(|(name, temp)| format!("{name}: {temp}°C"))
    .collect();
println!("{report:?}");
// ["gpu0: 72.5°C", "gpu1: 68.0°C", "gpu2: 75.3°C"]

// 在较短的迭代器处停止 — 无越界风险
```

C++ 等价物：`for (size_t i = 0; i < std::min(names.size(), temps.size()); ++i) { ... }`

#### `flat_map` — 映射 + 展平嵌套集合

```rust
// 每个 GPU 有多个 PCIe BDF；收集所有 GPU 的所有 BDF
let gpu_bdfs = vec![
    vec!["0000:01:00.0", "0000:02:00.0"],
    vec!["0000:41:00.0"],
    vec!["0000:81:00.0", "0000:82:00.0"],
];

let all_bdfs: Vec<&str> = gpu_bdfs.iter()
    .flat_map(|bdfs| bdfs.iter().copied())
    .collect();
println!("{all_bdfs:?}");
// ["0000:01:00.0", "0000:02:00.0", "0000:41:00.0", "0000:81:00.0", "0000:82:00.0"]
```

C++ 等价物：嵌套 `for` 循环 push 到单个向量。

#### `chain` — 连接两个迭代器

```rust
let critical_gpus = vec!["gpu0", "gpu3"];
let warning_gpus = vec!["gpu1", "gpu5"];

// 按优先级顺序处理所有标记的 GPU，优先处理 critical
for gpu in critical_gpus.iter().chain(warning_gpus.iter()) {
    println!("Flagged: {gpu}");
}
```

#### `windows` 和 `chunks` — 对切片进行滑动/固定大小视图

```rust
let temps = [70, 72, 75, 73, 71, 68, 65];

// windows(3)：大小为 3 的滑动窗口 — 检测趋势
let rising = temps.windows(3)
    .any(|w| w[0] < w[1] && w[1] < w[2]);
println!("Rising trend detected: {rising}"); // true (70 < 72 < 75)

// chunks(2)：固定大小的组 — 成对处理
for pair in temps.chunks(2) {
    println!("Pair: {pair:?}");
}
// Pair: [70, 72]
// Pair: [75, 73]
// Pair: [71, 68]
// Pair: [65]       ← 最后一个块可以更小
```

C++ 等价物：带 `i` 和 `i+1`/`i+2` 的手动索引运算。

#### `fold` — 累积为单个值（取代 `std::accumulate`）

```rust
let errors = vec![
    ("gpu0", 3u32),
    ("gpu1", 0),
    ("gpu2", 7),
    ("gpu3", 1),
];

// 一次遍历计算总错误数并构建摘要
let (total, summary) = errors.iter().fold(
    (0u32, String::new()),
    |(count, mut s), (name, errs)| {
        if *errs > 0 {
            s.push_str(&format!("{name}:{errs} "));
        }
        (count + errs, s)
    },
);
println!("Total errors: {total}, details: {summary}");
// Total errors: 11, details: gpu0:3 gpu2:7 gpu3:1
```

#### `scan` — 有状态转换（运行总计、增量检测）

```rust
let readings = [100, 105, 103, 110, 108];

// 计算连续读数之间的增量
let deltas: Vec<i32> = readings.iter()
    .scan(None::<i32>, |prev, &val| {
        let delta = prev.map(|p| val - p);
        *prev = Some(val);
        Some(delta)
    })
    .flatten()  // 移除初始的 None
    .collect();
println!("Deltas: {deltas:?}"); // [5, -2, 7, -2]
```

#### 快速参考：C++ 循环 → Rust 迭代器

| **C++ 模式** | **Rust 迭代器** | **示例** |
|----------------|------------------|------------|
| `for (int i = 0; i < v.size(); i++)` | `.enumerate()` | `v.iter().enumerate()` |
| 带索引的并行迭代 | `.zip()` | `a.iter().zip(b.iter())` |
| 嵌套循环 → 展平结果 | `.flat_map()` | `vecs.iter().flat_map(\|v\| v.iter())` |
| 连接两个容器 | `.chain()` | `a.iter().chain(b.iter())` |
| 滑动窗口 `v[i..i+n]` | `.windows(n)` | `v.windows(3)` |
| 固定大小组处理 | `.chunks(n)` | `v.chunks(4)` |
| `std::accumulate` / 手动累加器 | `.fold()` | `.fold(init, \|acc, x\| ...)` |
| 运行总计 / 增量跟踪 | `.scan()` | `.scan(state, \|s, x\| ...)` |
| `while (it != end && count < n) { ++it; ++count; }` | `.take(n)` | `.iter().take(5)` |
| `while (it != end && !pred(*it)) { ++it; }` | `.skip_while()` | `.skip_while(\|x\| x < &threshold)` |
| `std::any_of` | `.any()` | `.iter().any(\|x\| x > &limit)` |
| `std::all_of` | `.all()` | `.iter().all(\|x\| x.is_valid())` |
| `std::none_of` | `!.any()` | `!iter.any(\|x\| x.failed())` |
| `std::count_if` | `.filter().count()` | `.filter(\|x\| x > &0).count()` |
| `std::min_element` / `std::max_element` | `.min()` / `.max()` | `.iter().max()` → `Option<&T>` |
| `std::unique` | `.dedup()`（在排序后） | `v.dedup()`（就地作用于 Vec） |

### 练习：迭代器链

给定传感器数据为 `Vec<(String, f64)>`（名称、温度），编写一个**单迭代器链**，该链：
1. 过滤温度 > 80.0 的传感器
2. 按温度排序（降序）
3. 将每个格式化为 `"{name}: {temp}°C [ALARM]"`
4. 收集到 `Vec<String>`

提示：您需要在 `.sort_by()` 之前使用 `.collect()`，因为排序需要 `Vec`。

<details><summary>解决方案（点击展开）</summary>

```rust
fn alarm_report(sensors: &[(String, f64)]) -> Vec<String> {
    let mut hot: Vec<_> = sensors.iter()
        .filter(|(_, temp)| *temp > 80.0)
        .collect();
    hot.sort_by(|a, b| b.1.partial_cmp(&a.1).unwrap());
    hot.iter()
        .map(|(name, temp)| format!("{name}: {temp}°C [ALARM]"))
        .collect()
}

fn main() {
    let sensors = vec![
        ("gpu0".to_string(), 72.5),
        ("gpu1".to_string(), 85.3),
        ("gpu2".to_string(), 91.0),
        ("gpu3".to_string(), 78.0),
        ("gpu4".to_string(), 88.7),
    ];
    for line in alarm_report(&sensors) {
        println!("{line}");
    }
}
// 输出：
// gpu2: 91°C [ALARM]
// gpu4: 88.7°C [ALARM]
// gpu1: 85.3°C [ALARM]
```

</details>

----

# Rust 迭代器
- `Iterator` trait 用于在用户定义类型上实现迭代（https://doc.rust-lang.org/std/iter/trait.IntoIterator.html）
    - 在这个例子中，我们将为斐波那契数列实现一个迭代器，它从 1, 1, 2, ... 开始，后继是前两个数字之和
    - `Iterator` 中的**关联类型**（`type Item = u32;`）定义了我们迭代器的输出类型（`u32`）
    - `next()` 方法简单地包含实现我们迭代器的逻辑。在这种情况下，所有状态信息都在 `Fibonacci` 结构中可用
    - 我们可以实现另一个名为 `IntoIterator` 的 trait，为更专门的迭代器实现 `into_iter()` 方法
    - [▶ 在 Rust Playground 中尝试](https://play.rust-lang.org/?version=stable&mode=debug&edition=2021&gist=ab367dc2611e1b5a0bf98f1185b38f3f)