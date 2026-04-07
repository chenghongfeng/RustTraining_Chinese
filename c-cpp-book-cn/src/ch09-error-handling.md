# 将枚举连接到 Option 和 Result

> **您将学到：** Rust 如何用 `Option<T>` 替换空指针，用 `Result<T, E>` 替换异常，以及 `?` 操作符如何使错误传播变得简洁。这是 Rust 最独特的模式 — 错误是值，不是隐藏的控制流。

- 还记得我们之前学习的 `enum` 类型吗？Rust 的 `Option` 和 `Result` 只是标准库中定义的枚举：
```rust
// 这就是 Option 在 std 中的实际定义方式：
enum Option<T> {
    Some(T),  // 包含一个值
    None,     // 没有值
}

// 以及 Result：
enum Result<T, E> {
    Ok(T),    // 成功，带值
    Err(E),   // 错误，带详情
}
```
- 这意味着您之前学习的关于使用 `match` 进行模式匹配的所有内容直接适用于 `Option` 和 `Result`
- Rust 中**没有空指针** — `Option<T>` 是替代品，编译器强制您处理 `None` 情况

### C++ 对比：异常 vs Result
| **C++ 模式** | **Rust 等价物** | **优势** |
|----------------|--------------------|--------------|
| `throw std::runtime_error(msg)` | `Err(MyError::Runtime(msg))` | 错误在返回类型中 — 不会忘记处理 |
| `try { } catch (...) { }` | `match result { Ok(v) => ..., Err(e) => ... }` | 无隐藏控制流 |
| `std::optional<T>` | `Option<T>` | 穷尽匹配要求 — 不会忘记 None |
| `noexcept` 注解 | 默认 — 所有 Rust 函数都是 "noexcept" | 异常不存在 |
| `errno` / 返回码 | `Result<T, E>` | 类型安全，不会忽略 |

# Rust Option 类型
- Rust `Option` 类型是一个只有两个变体的 `enum`：`Some<T>` 和 `None`
    - 这个想法是它表示一个**可空**类型，即它要么包含该类型的有效值（`Some<T>`），要么没有有效值（`None`）
    - `Option` 类型用于操作结果要么成功返回有效值要么失败（但具体错误无关）的 API。例如，考虑解析字符串为整数值
```rust
fn main() {
    // 返回 Option<usize>
    let a = "1234".find("1");
    match a {
        Some(a) => println!("Found 1 at index {a}"),
        None => println!("Couldn't find 1")
    }
}
```

# Rust Option 类型
- Rust `Option` 可以用多种方式处理
    - `unwrap()` 如果 `Option<T>` 是 `None` 则 panic，否则返回 `T`，这是最不推荐的方法
    - `or()` 可用于返回替代值
    - `if let` 让我们测试 `Some<T>`

> **生产模式**：参见 [使用 unwrap_or 安全提取值](ch17-2-avoiding-unchecked-indexing.md#safe-value-extraction-with-unwrap_or) 和 [函数式转换：map、map_err、find_map](ch17-2-avoiding-unchecked-indexing.md#functional-transforms-map-map_err-find_map) 了解生产 Rust 代码中的真实示例。
```rust
fn main() {
  // 这返回一个 Option<usize>
  let a = "1234".find("1");
  println!("{a:?} {}", a.unwrap());
  let a = "1234".find("5").or(Some(42));
  println!("{a:?}");
  if let Some(a) = "1234".find("1") {
      println!("{a}");
  } else {
    println!("Not found in string");
  }
  // 这会 panic
  // "1234".find("5").unwrap();
}
```

# Rust Result 类型
- Result 是一个类似于 `Option` 的 `enum` 类型，有两个变体：`Ok<T>` 或 `Err<E>`
    - `Result` 在 Rust API 中广泛使用，API 可能失败。其思想是成功时函数返回 `Ok<T>`，或者返回特定错误 `Err<T>`
```rust
  use std::num::ParseIntError;
  fn main() {
  let a : Result<i32, ParseIntError>  = "1234z".parse();
  match a {
      Ok(n) => println!("Parsed {n}"),
      Err(e) => println!("Parsing failed {e:?}"),
  }
  let a : Result<i32, ParseIntError>  = "1234z".parse().or(Ok(-1));
  println!("{a:?}");
  if let Ok(a) = "1234".parse::<i32>() {
    println!("Let OK {a}");  
  }
  // 这会 panic
  //"1234z".parse().unwrap();
}
```

## Option 和 Result：同一枚硬币的两面

`Option` 和 `Result` 深度相关 — `Option<T>` 本质上是 `Result<T, ()>`（一个错误不携带信息的 result）：

| `Option<T>` | `Result<T, E>` | 含义 |
|-------------|---------------|---------|
| `Some(value)` | `Ok(value)` | 成功 — 值存在 |
| `None` | `Err(error)` | 失败 — 无值（Option）或错误详情（Result） |

**它们之间的转换：**

```rust
fn main() {
    let opt: Option<i32> = Some(42);
    let res: Result<i32, &str> = opt.ok_or("value was None");  // Option → Result

    let res: Result<i32, &str> = Ok(42);
    let opt: Option<i32> = res.ok();  // Result → Option（丢弃错误）

    // 它们共享许多相同的方法：
    // .map(), .and_then(), .unwrap_or(), .unwrap_or_else(), .is_some()/is_ok()
}
```

> **经验法则**：当缺席是正常的时使用 `Option`（例如，查找键）。当失败需要解释时使用 `Result`（例如，文件 I/O、解析）。

# 练习：使用 Option 实现 log() 函数

🟢 **入门**

- 实现一个 `log()` 函数，接受 `Option<&str>` 参数。如果参数是 `None`，它应该打印一个默认字符串
- 函数应该返回 `Result`，成功和错误（这种情况下我们永远不会出错）都用 `()`

<details><summary>解决方案（点击展开）</summary>

```rust
fn log(message: Option<&str>) -> Result<(), ()> {
    match message {
        Some(msg) => println!("LOG: {msg}"),
        None => println!("LOG: (no message provided)"),
    }
    Ok(())
}

fn main() {
    let _ = log(Some("System initialized"));
    let _ = log(None);

    // 使用 unwrap_or 的替代方案：
    let msg: Option<&str> = None;
    println!("LOG: {}", msg.unwrap_or("(default message)"));
}
// 输出：
// LOG: System initialized
// LOG: (no message provided)
// LOG: (default message)
```

</details>

----
# Rust 错误处理
 - Rust 错误可以是不可恢复的（致命）或可恢复的。致命错误导致 `panic`
    - 通常，应该避免导致 `panic` 的情况。`panic` 是由程序中的 bug 引起的，包括超出索引边界、在 `Option<None>` 上调用 `unwrap()` 等。
    - 对于应该不可能的条件使用显式 `panic` 是可以的。`panic!` 或 `assert!` 宏可用于健全性检查
```rust
fn main() {
   let x : Option<u32> = None;
   // println!("{x}", x.unwrap()); // 会 panic
   println!("{}", x.unwrap_or(0));  // OK — 打印 0
   let x = 41;
   //assert!(x == 42); // 会 panic
   //panic!("Something went wrong"); // 无条件 panic
   let _a = vec![0, 1];
   // println!("{}", a[2]); // 越界 panic；使用 a.get(2) 返回 Option<T>
}
```

## 错误处理：C++ vs Rust

### C++ 基于异常的错误处理问题

```cpp
// C++ 错误处理 - 异常创建隐藏的控制流
#include <fstream>
#include <stdexcept>

std::string read_config(const std::string& path) {
    std::ifstream file(path);
    if (!file.is_open()) {
        throw std::runtime_error("Cannot open: " + path);
    }
    std::string content;
    // 如果 getline 抛出异常怎么办？file 是否正确关闭？
    // 使用 RAII 是的，但其他资源呢？
    std::getline(file, content);
    return content;  // 如果调用者没有 try/catch 怎么办？
}

int main() {
    // 错误：忘记包装在 try/catch 中！
    auto config = read_config("nonexistent.txt");
    // 异常静默传播，程序崩溃
    // 函数签名没有任何警告
    return 0;
}
```

```mermaid
graph TD
    subgraph "C++ 错误处理问题"
        CF["函数调用"]
        CR["抛出异常<br/>或返回码"]
        CIGNORE["[错误] 异常未捕获<br/>或返回码被忽略"]
        CCHECK["try/catch 或检查"]
        CERROR["隐藏控制流<br/>throws 不在签名中"]
        CERRNO["无编译时<br/>强制"]
        
        CF --> CR
        CR --> CIGNORE
        CR --> CCHECK
        CCHECK --> CERROR
        CERROR --> CERRNO
        
        CPROBLEMS["[错误] 异常在类型中不可见<br/>[错误] 隐藏控制流<br/>[错误] 容易忘记 try/catch<br/>[错误] 异常安全很困难<br/>[错误] noexcept 是可选加入"]
    end
    
    subgraph "Rust Result<T, E> 系统"
        RF["函数调用"]
        RR["Result<T, E><br/>Ok(value) | Err(error)"]
        RMUST["[OK] 必须处理<br/>如果忽略则编译错误"]
        RMATCH["模式匹配<br/>match, if let, ?"]
        RDETAIL["详细错误信息<br/>自定义错误类型"]
        RSAFE["类型安全<br/>无全局状态"]
        
        RF --> RR
        RR --> RMUST
        RMUST --> RMATCH
        RMATCH --> RDETAIL
        RDETAIL --> RSAFE
        
        RBENEFITS["[OK] 强制错误处理<br/>[OK] 类型安全错误<br/>[OK] 详细错误信息<br/>[OK] 可用 ? 组合<br/>[OK] 零运行时开销"]
    end
    
    style CPROBLEMS fill:#ff6b6b,color:#000
    style RBENEFITS fill:#91e5a3,color:#000
    style CIGNORE fill:#ff6b6b,color:#000
    style RMUST fill:#91e5a3,color:#000
```

### `Result<T, E>` 可视化

```rust
// Rust 错误处理 - 全面且强制
use std::fs::File;
use std::io::Read;

fn read_file_content(filename: &str) -> Result<String, std::io::Error> {
    let mut file = File::open(filename)?;  // ? 自动传播错误
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    Ok(contents)  // 成功情况
}

fn main() {
    match read_file_content("example.txt") {
        Ok(content) => println!("File content: {}", content),
        Err(error) => println!("Failed to read file: {}", error),
        // 编译器强制我们处理所有情况！
    }
}
```

```mermaid
graph TD
    subgraph "Result<T, E> 流程"
        START["函数开始"]
        OP1["File::open()"]
        CHECK1{{"Result 检查"}}
        OP2["file.read_to_string()"]
        CHECK2{{"Result 检查"}}
        SUCCESS["Ok(contents)"]
        ERROR1["Err(io::Error)"]
        ERROR2["Err(io::Error)"]
        
        START --> OP1
        OP1 --> CHECK1
        CHECK1 -->|"Ok(file)"| OP2
        CHECK1 -->|"Err(e)"| ERROR1
        OP2 --> CHECK2
        CHECK2 -->|"Ok(())"| SUCCESS
        CHECK2 -->|"Err(e)"| ERROR2
        
        ERROR1 --> PROPAGATE["? 操作符<br/>传播错误"]
        ERROR2 --> PROPAGATE
        PROPAGATE --> CALLER["调用者必须<br/>处理错误"]
    end
    
    subgraph "模式匹配选项"
        MATCH["match result"]
        IFLET["if let Ok(val) = result"]
        UNWRAP["result.unwrap()<br/>[警告] 错误时 panic"]
        EXPECT["result.expect(msg)<br/>[警告] 带消息 panic"]
        UNWRAP_OR["result.unwrap_or(default)<br/>[OK] 安全回退"]
        QUESTION["result?<br/>[OK] 提前返回"]
        
        MATCH --> SAFE1["[OK] 处理所有情况"]
        IFLET --> SAFE2["[OK] 处理错误情况"]
        UNWRAP_OR --> SAFE3["[OK] 始终返回值"]
        QUESTION --> SAFE4["[OK] 传播给调用者"]
        UNWRAP --> UNSAFE1["[错误] 可能 panic"]
        EXPECT --> UNSAFE2["[错误] 可能 panic"]
    end
    
    style SUCCESS fill:#91e5a3,color:#000
    style ERROR1 fill:#ffa07a,color:#000
    style ERROR2 fill:#ffa07a,color:#000
    style SAFE1 fill:#91e5a3,color:#000
    style SAFE2 fill:#91e5a3,color:#000
    style SAFE3 fill:#91e5a3,color:#000
    style SAFE4 fill:#91e5a3,color:#000
    style UNSAFE1 fill:#ff6b6b,color:#000
    style UNSAFE2 fill:#ff6b6b,color:#000
```

# Rust 错误处理
- Rust 使用 `enum Result<T, E>` 枚举进行可恢复错误处理
    - `Ok<T>` 变体在成功时包含结果，`Err<E>` 包含错误
```rust
fn main() {
    let x = "1234x".parse::<u32>();
    match x {
        Ok(x) => println!("Parsed number {x}"),
        Err(e) => println!("Parsing error {e:?}"),
    }
    let x  = "1234".parse::<u32>();
    // 与上面相同，但使用有效数字
    if let Ok(x) = &x {
        println!("Parsed number {x}")
    } else if let Err(e) = &x {
        println!("Error: {e:?}");
    }
}
```

# Rust 错误处理
- try 操作符 `?` 是 `match` `Ok` / `Err` 模式的便捷简写
    - 注意方法必须返回 `Result<T, E>` 才能启用 `?` 的使用
    - `Result<T, E>` 的类型可以更改。在下面的例子中，我们返回与 `str::parse()` 返回的相同的错误类型（`std::num::ParseIntError`）
```rust
fn double_string_number(s : &str) -> Result<u32, std::num::ParseIntError> {
   let x = s.parse::<u32>()?; // 如果出错立即返回
   Ok(x*2)
}
fn main() {
    let result = double_string_number("1234");
    println!("{result:?}");
    let result = double_string_number("1234x");
    println!("{result:?}");
}
```

# Rust 错误处理
- 错误可以映射到其他类型，或映射到默认值（https://doc.rust-lang.org/std/result/enum.Result.html#method.unwrap_or_default）
```rust
// 如果出错，将错误类型更改为 ()
fn double_string_number(s : &str) -> Result<u32, ()> {
   let x = s.parse::<u32>().map_err(|_|())?; // 如果出错立即返回
   Ok(x*2)
}
```
```rust
fn double_string_number(s : &str) -> Result<u32, ()> {
   let x = s.parse::<u32>().unwrap_or_default(); // 如果解析错误默认为 0
   Ok(x*2)
}
```
```rust
fn double_optional_number(x : Option<u32>) -> Result<u32, ()> {
    // ok_or 将 Option<None> 转换为 Result<u32, ()>
    x.ok_or(()).map(|x|x*2) // .map() 仅在 Ok(u32) 上应用
}
```

# 练习：错误处理

🟡 **中级**
- 实现一个 `log()` 函数，接受单个 u32 参数。如果参数不是 42，返回错误。成功和错误的 `Result<>` 类型都是 `()`
- 调用 `log()` 函数，如果 `log()` 返回错误则使用相同的 `Result<>` 类型退出。否则打印一条消息说 log 被成功调用

```rust
fn log(x: u32) -> ?? {

}

fn call_log(x: u32) -> ?? {
    // 调用 log(x)，然后如果它返回错误立即退出
    println!("log was successfully called");
}

fn main() {
    call_log(42);
    call_log(43);
}
``` 

<details><summary>解决方案（点击展开）</summary>

```rust
fn log(x: u32) -> Result<(), ()> {
    if x == 42 {
        Ok(())
    } else {
        Err(())
    }
}

fn call_log(x: u32) -> Result<(), ()> {
    log(x)?;  // 如果 log() 返回错误则立即退出
    println!("log was successfully called with {x}");
    Ok(())
}

fn main() {
    let _ = call_log(42);  // 打印：log was successfully called with 42
    let _ = call_log(43);  // 返回 Err(())，什么都不打印
}
// 输出：
// log was successfully called with 42
```

</details>