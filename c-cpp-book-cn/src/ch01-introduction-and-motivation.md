# 演讲者介绍与总体方法

> **您将学到：** 课程结构、交互格式，以及熟悉的 C/C++ 概念如何映射到 Rust 对应内容。本章设定预期并为您提供本书其余部分的路线图。

- 演讲者介绍
    - 微软 SCHIE（Silicon and Cloud Hardware Infrastructure Engineering）团队首席固件架构师
    - 安全、系统编程（固件、操作系统、虚拟机监控程序）、CPU 和平台架构以及 C++ 系统领域的行业资深专家
    - 2017 年开始编程 Rust（@AWS EC2），从此爱上了这门语言
- 本课程旨在尽可能具有互动性
    - 假设：您了解 C、C++ 或两者
    - 示例的设计特意将熟悉的概念映射到 Rust 对应内容
    - **请随时提问，任何时候都可以**
- 演讲者期待与团队持续互动

# Rust 的优势
> **想直接看代码？** 跳转到 [给我看看代码](ch02-getting-started.md#enough-talk-already-show-me-some-code)

无论您来自 C 还是 C++，核心痛点都是一样的：内存安全问题，这些问题可以干净利落地编译，但会在运行时崩溃、损坏或泄漏。

- 超过 **70% 的 CVE** 是由内存安全问题引起的 — 缓冲区溢出、野指针、使用后释放
- C++ `shared_ptr`、`unique_ptr`、RAII 和移动语义是朝正确方向迈出的一步，但它们是**创可贴，不是根治方法** — 它们留下了移动后使用、引用循环、迭代器失效和异常安全漏洞
- Rust 提供了您依赖的 C/C++ 性能，但具有**编译时安全保证**

> **📖 深入探讨：** 参见 [为什么 C/C++ 开发者需要 Rust](ch01-1-why-c-cpp-developers-need-rust.md) 了解具体漏洞示例、Rust 消除内容的完整列表，以及为什么 C++ 智能指针还不够

----

# Rust 如何解决这些问题？

## 缓冲区溢出和越界违规
- 所有 Rust 数组、切片和字符串都有明确的边界关联。编译器会插入检查，确保任何越界违规都会导致**运行时崩溃**（Rust 术语称为 panic）— 绝不是未定义行为

## 野指针和引用
- Rust 引入生命周期和借用检查，在**编译时**消除野引用
- 没有野指针，没有使用后释放 — 编译器根本不会让您这样做

## 移动后使用
- Rust 的所有权系统使移动操作具有**破坏性** — 一旦您移动了一个值，编译器**拒绝**让您使用原始值。没有僵尸对象，没有"有效但未指定的状态"

## 资源管理
- Rust 的 `Drop` trait 是正确实现的 RAII — 编译器在作用域结束时自动释放资源，并且**防止移动后使用**，这是 C++ RAII 无法做到的
- 不需要规则五条（无需定义拷贝构造函数、移动构造函数、拷贝赋值运算符、移动赋值运算符、析构函数）

## 错误处理
- Rust 没有异常。所有错误都是值（`Result<T, E>`），使错误处理在类型签名中明确可见

## 迭代器失效
- Rust 的借用检查器**禁止在迭代集合时修改它**。您根本无法编写困扰 C++ 代码库的 bug：
```rust
// Rust 等价的迭代期间删除：retain()
pending_faults.retain(|f| f.id != fault_to_remove.id);

// 或者：收集到一个新的 Vec 中（函数式风格）
let remaining: Vec<_> = pending_faults
    .into_iter()
    .filter(|f| f.id != fault_to_remove.id)
    .collect();
```

## 数据竞争
- 类型系统通过 `Send` 和 `Sync` trait 在**编译时**防止数据竞争

## 内存安全可视化

### Rust 所有权 — 设计即安全

```rust
fn safe_rust_ownership() {
    // 移动是破坏性的：原始值消失
    let data = vec![1, 2, 3];
    let data2 = data;           // 发生移动
    // data.len();              // 编译错误：移动后使用值
    
    // 借用：安全的共享访问
    let owned = String::from("Hello, World!");
    let slice: &str = &owned;  // 借用 — 无需分配
    println!("{}", slice);     // 始终安全
    
    // 不可能存在野引用
    /*
    let dangling_ref;
    {
        let temp = String::from("temporary");
        dangling_ref = &temp;  // 编译错误：temp 生命周期不够长
    }
    */
}
```

```mermaid
graph TD
    A[Rust 所有权安全] --> B[破坏性移动]
    A --> C[自动内存管理]
    A --> D[编译时生命周期检查]
    A --> E[无异常 — Result 类型]
    
    B --> B1["移动后使用是编译错误"]
    B --> B2["没有僵尸对象"]
    
    C --> C1["Drop trait = 正确实现的 RAII"]
    C --> C2["无需规则五条"]
    
    D --> D1["借用检查器防止野指针"]
    D --> D2["引用始终有效"]
    
    E --> E1["Result<T,E> — 类型中的错误"]
    E --> E2["? 操作符用于传播"]
    
    style A fill:#51cf66,color:#000
    style B fill:#91e5a3,color:#000
    style C fill:#91e5a3,color:#000
    style D fill:#91e5a3,color:#000
    style E fill:#91e5a3,color:#000
```

## 内存布局：Rust 引用

```mermaid
graph TD
    RM1[栈] --> RP1["&i32 ref"]
    RM2[栈/堆] --> RV1["i32 value = 42"]
    RP1 -.->|"安全引用 — 生命周期已检查"| RV1
    RM3[借用检查器] --> RC1["在编译时防止野引用"]
    
    style RC1 fill:#51cf66,color:#000
    style RP1 fill:#91e5a3,color:#000
```

### `Box<T>` 堆分配可视化

```rust
fn box_allocation_example() {
    // 栈分配
    let stack_value = 42;
    
    // 使用 Box 进行堆分配
    let heap_value = Box::new(42);
    
    // 移动所有权
    let moved_box = heap_value;
    // heap_value 不再可访问
}
```

```mermaid
graph TD
    subgraph "栈帧"
        SV["stack_value: 42"]
        BP["heap_value: Box<i32>"]
        BP2["moved_box: Box<i32>"]
    end
    
    subgraph "堆"
        HV["42"]
    end
    
    BP -->|"拥有"| HV
    BP -.->|"移动所有权"| BP2
    BP2 -->|"现在拥有"| HV
    
    subgraph "移动后"
        BP_X["heap_value: [警告] 已移动"]
        BP2_A["moved_box: Box<i32>"]
    end
    
    BP2_A -->|"拥有"| HV
    
    style BP_X fill:#ff6b6b,color:#000
    style HV fill:#91e5a3,color:#000
    style BP2_A fill:#51cf66,color:#000
```

### 切片操作可视化

```rust
fn slice_operations() {
    let data = vec![1, 2, 3, 4, 5, 6, 7, 8];
    
    let full_slice = &data[..];        // [1,2,3,4,5,6,7,8]
    let partial_slice = &data[2..6];   // [3,4,5,6]
    let from_start = &data[..4];       // [1,2,3,4]
    let to_end = &data[3..];           // [4,5,6,7,8]
}
```

```mermaid
graph TD
    V["Vec: [1, 2, 3, 4, 5, 6, 7, 8]"]
    V --> FS["&data[..] → 所有元素"]
    V --> PS["&data[2..6] → [3, 4, 5, 6]"]
    V --> SS["&data[..4] → [1, 2, 3, 4]"]
    V --> ES["&data[3..] → [4, 5, 6, 7, 8]"]
    
    style V fill:#e3f2fd,color:#000
    style FS fill:#91e5a3,color:#000
    style PS fill:#91e5a3,color:#000
    style SS fill:#91e5a3,color:#000
    style ES fill:#91e5a3,color:#000
```

# 其他 Rust 独特卖点和特性
- 线程间无数据竞争（编译时 `Send`/`Sync` 检查）
- 无移动后使用（不像 C++ `std::move` 会留下僵尸对象）
- 没有未初始化的变量
    - 所有变量必须在使用前初始化
- 没有普通的内存泄漏
    - `Drop` trait = 正确实现的 RAII，无需规则五条
    - 编译器在变量超出作用域时自动释放内存
- 不会忘记解锁互斥锁
    - 锁守卫是访问数据的*唯一*方式（`Mutex<T>` 包装数据，而不是访问）
- 没有异常处理复杂性
    - 错误是值（`Result<T, E>`），在函数签名中可见，使用 `?` 传播
- 出色的类型推断、枚举、模式匹配、零成本抽象支持
- 内置依赖管理、构建、测试、格式化、lint 支持
    - `cargo` 取代了 make/CMake + lint + 测试框架

# 快速参考：Rust vs C/C++

| **概念** | **C** | **C++** | **Rust** | **关键区别** |
|-------------|-------|---------|----------|-------------------|
| 内存管理 | `malloc()/free()` | `unique_ptr`, `shared_ptr` | `Box<T>`, `Rc<T>`, `Arc<T>` | 自动，无循环引用 |
| 数组 | `int arr[10]` | `std::vector<T>`, `std::array<T>` | `Vec<T>`, `[T; N]` | 默认边界检查 |
| 字符串 | 带 `\0` 的 `char*` | `std::string`, `string_view` | `String`, `&str` | UTF-8 保证，生命周期检查 |
| 引用 | `int* ptr` | `T&`, `T&&` (移动) | `&T`, `&mut T` | 借用检查，生命周期 |
| 多态 | 函数指针 | 虚函数，继承 | Trait，trait 对象 | 组合优于继承 |
| 泛型编程 | 宏（`void*`） | 模板 | 泛型 + trait bounds | 更好的错误信息 |
| 错误处理 | 返回码，`errno` | 异常，`std::optional` | `Result<T, E>`, `Option<T>` | 无隐藏控制流 |
| NULL/空安全 | `ptr == NULL` | `nullptr`, `std::optional<T>` | `Option<T>` | 强制空检查 |
| 线程安全 | 手动（pthreads） | 手动同步 | 编译时保证 | 数据竞争不可能 |
| 构建系统 | Make，CMake | CMake，Make 等 | Cargo | 集成工具链 |
| 未定义行为 | 运行时崩溃 | 微妙的 UB（符号溢出，别名） | 编译时错误 | 保证安全 |