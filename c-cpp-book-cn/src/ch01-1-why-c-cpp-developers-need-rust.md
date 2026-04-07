# 为什么 C/C++ 开发者需要 Rust

> **您将学到：**
> - Rust 消除的问题的完整列表 — 内存安全、未定义行为、数据竞争等
> - 为什么 `shared_ptr`、`unique_ptr` 和其他 C++ 缓解措施是创可贴，而不是解决方案
> - 在安全 Rust 中结构上不可能发生的具体 C 和 C++ 漏洞示例

> **想直接看代码？** 跳转到 [给我看看代码](ch02-getting-started.md#enough-talk-already-show-me-some-code)

## Rust 消除的问题 — 完整列表

在深入示例之前，这里是执行摘要。安全 Rust **从结构上防止**了这个列表中的每个问题 — 不是通过纪律、工具或代码审查，而是通过类型系统和编译器：

| **消除的问题** | **C** | **C++** | **Rust 如何防止** |
|----------------------|:-----:|:-------:|--------------------------|
| 缓冲区溢出/下溢 | ✅ | ✅ | 所有数组、切片和字符串都带有边界；索引在运行时检查 |
| 内存泄漏（无需 GC） | ✅ | ✅ | `Drop` trait = 正确实现的 RAII；自动清理，无需规则五条 |
| 野指针 | ✅ | ✅ | 生命周期系统在编译时证明引用比其引用物活得更久 |
| 使用后释放 | ✅ | ✅ | 所有权系统使这成为编译错误 |
| 移动后使用 | — | ✅ | 移动操作是**破坏性的** — 原始绑定不再存在 |
| 未初始化变量 | ✅ | ✅ | 所有变量在使用前必须初始化；编译器强制执行 |
| 整数溢出/下溢 UB | ✅ | ✅ | 调试版本溢出时 panic；发布版本包装（两种情况都有定义行为） |
| NULL 指针解引用/SEGV | ✅ | ✅ | 没有空指针；`Option<T>` 强制显式处理 |
| 数据竞争 | ✅ | ✅ | `Send`/`Sync` trait + 借用检查器使数据竞争成为编译错误 |
| 不可控副作用 | ✅ | ✅ | 默认不可变；需要显式 `mut` 才能变 |
| 无继承（更好的可维护性） | — | ✅ | Trait + 组合取代类层次结构；促进重用而不耦合 |
| 无异常；可预测的控制流 | — | ✅ | 错误是值（`Result<T, E>`）；不可忽略，没有隐藏的 `throw` 路径 |
| 迭代器失效 | — | ✅ | 借用检查器禁止在迭代时修改集合 |
| 引用循环/泄漏的终结器 | — | ✅ | 所有权是树形的；`Rc` 循环是可选的，可以用 `Weak` 捕获 |
| 不会忘记解锁互斥锁 | ✅ | ✅ | `Mutex<T>` 包装数据；锁守卫是访问数据的唯一方式 |
| 未定义行为（一般） | ✅ | ✅ | 安全 Rust 有**零**未定义行为；`unsafe` 块是显式的且可审计的 |

> **底线：** 这些不是通过编码标准强制执行的目标。它们是**编译时保证**。如果您的代码能编译，这些 bug 就不可能存在。

---

## C 和 C++ 共有的问题

> **想跳过示例？** 跳转到 [Rust 如何解决所有这些问题](#how-rust-addresses-all-of-this) 或直接到 [给我看看代码](ch02-getting-started.md#enough-talk-already-show-me-some-code)

两种语言都共享一组核心的内存安全问题，这些问题是超过 70% CVE（常见漏洞和暴露）的根本原因：

### 缓冲区溢出

C 数组、指针和字符串没有固有的边界。超过它们非常简单：

```c
#include <stdlib.h>
#include <string.h>

void buffer_dangers() {
    char buffer[10];
    strcpy(buffer, "This string is way too long!");  // 缓冲区溢出

    int arr[5] = {1, 2, 3, 4, 5};
    int *ptr = arr;           // 丢失大小信息
    ptr[10] = 42;             // 无边界检查 — 未定义行为
}
```

在 C++ 中，`std::vector::operator[]` 仍然不执行边界检查。只有 `.at()` 会 — 但谁会捕获异常？

### 野指针和使用后释放

```c
int *bar() {
    int i = 42;
    return &i;    // 返回栈变量地址 — 野指针！
}

void use_after_free() {
    char *p = (char *)malloc(20);
    free(p);
    *p = '\0';   // 使用后释放 — 未定义行为
}
```

### 未初始化变量和未定义行为

C 和 C++ 都允许未初始化变量。结果值是不确定的，读取它们是未定义行为：

```c
int x;               // 未初始化
if (x > 0) { ... }  // UB — x 可能是任何值
```

在 C 中，无符号类型的整数溢出是**定义的**，但有符号类型是**未定义的**。在 C++ 中，有符号溢出也是未定义行为。两个编译器都可以并确实利用这一点进行"优化"，以令人惊讶的方式破坏程序。

### NULL 指针解引用

```c
int *ptr = NULL;
*ptr = 42;           // SEGV — 但编译器不会阻止您
```

在 C++ 中，`std::optional<T>` 有帮助，但很冗长，通常用 `.value()` 绕过，这会抛出异常。

### 可视化：共同问题

```mermaid
graph TD
    ROOT["C/C++ 内存安全问题"] --> BUF["缓冲区溢出"]
    ROOT --> DANGLE["野指针"]
    ROOT --> UAF["使用后释放"]
    ROOT --> UNINIT["未初始化变量"]
    ROOT --> NULL["NULL 解引用"]
    ROOT --> UB["未定义行为"]
    ROOT --> RACE["数据竞争"]

    BUF --> BUF1["数组/指针无边界"]
    DANGLE --> DANGLE1["返回栈地址"]
    UAF --> UAF1["重用已释放内存"]
    UNINIT --> UNINIT1["不确定值"]
    NULL --> NULL1["无强制空检查"]
    UB --> UB1["符号溢出，别名"]
    RACE --> RACE1["无编译时安全"]

    style ROOT fill:#ff6b6b,color:#000
    style BUF fill:#ffa07a,color:#000
    style DANGLE fill:#ffa07a,color:#000
    style UAF fill:#ffa07a,color:#000
    style UNINIT fill:#ffa07a,color:#000
    style NULL fill:#ffa07a,color:#000
    style UB fill:#ffa07a,color:#000
    style RACE fill:#ffa07a,color:#000
```

---

## C++ 在此基础上又增加了更多问题

> **C 观众**：如果您不使用 C++，可以 [跳转到 Rust 如何解决这些问题](#how-rust-addresses-all-of-this)。
>
> **想直接看代码？** 跳转到 [给我看看代码](ch02-getting-started.md#enough-talk-already-show-me-some-code)

C++ 引入了智能指针、RAII、移动语义和异常来解决 C 的问题。这些是**创可贴，不是根治方法** — 它们将失败模式从"运行时崩溃"转变为"运行时更微妙的 bug"：

### `unique_ptr` 和 `shared_ptr` — 创可贴，不是解决方案

C++ 智能指针比原始的 `malloc`/`free` 有了显著改进，但它们没有解决根本问题：

| C++ 缓解措施 | 修复了什么 | 什么**没有**修复 |
|----------------|---------------|------------------------|
| `std::unique_ptr` | 通过 RAII 防止泄漏 | **移动后使用**仍然可以编译；留下一个空 nullptr 僵尸 |
| `std::shared_ptr` | 共享所有权 | **引用循环**静默泄漏；`weak_ptr` 纪律是手动的 |
| `std::optional` | 替换一些空使用 | `.value()` 在为空时**抛出** — 隐藏控制流 |
| `std::string_view` | 避免复制 | 如果源字符串被释放则**悬挂** — 无生命周期检查 |
| 移动语义 | 高效传输 | 被移动的对象处于"有效但未指定状态" — UB 随时发生 |
| RAII | 自动清理 | 需要**规则五条**才能正确；一个错误破坏一切 |

```cpp
// unique_ptr：移动后使用可以干净编译
std::unique_ptr<int> ptr = std::make_unique<int>(42);
std::unique_ptr<int> ptr2 = std::move(ptr);
std::cout << *ptr;  // 编译！运行时未定义行为。
                     // 在 Rust 中，这是编译错误："移动后使用值"
```

```cpp
// shared_ptr：引用循环静默泄漏
struct Node {
    std::shared_ptr<Node> next;
    std::shared_ptr<Node> parent;  // 循环！析构函数永不调用。
};
auto a = std::make_shared<Node>();
auto b = std::make_shared<Node>();
a->next = b;
b->parent = a;  // 内存泄漏 — 引用计数永远不会达到 0
                 // 在 Rust 中，Rc<T> + Weak<T> 使循环显式且可破坏
```

### 移动后使用 — 沉默的杀手

C++ `std::move` 不是移动。它是一个强制类型转换。原始对象保持"有效但未指定状态"。编译器让您继续使用它：

```cpp
auto vec = std::make_unique<std::vector<int>>({1, 2, 3});
auto vec2 = std::move(vec);
vec->size();  // 编译！但解引用 nullptr — 运行时崩溃
```

在 Rust 中，移动是**破坏性的**。原始绑定消失了：

```rust
let vec = vec![1, 2, 3];
let vec2 = vec;           // 移动 — vec 被消耗
// vec.len();             // 编译错误：移动后使用值
```

### 迭代器失效 — 来自生产 C++ 的真实 bug

这些不是刻意设计的示例 — 它们代表了在大规模 C++ 代码库中发现的**真实 bug 模式**：

```cpp
// BUG 1：擦除而未重新分配迭代器（未定义行为）
while (it != pending_faults.end()) {
    if (*it != nullptr && (*it)->GetId() == fault->GetId()) {
        pending_faults.erase(it);   // ← 迭代器失效！
        removed_count++;            //   下一个循环使用悬空迭代器
    } else {
        ++it;
    }
}
// 修复：it = pending_faults.erase(it);
```

```cpp
// BUG 2：基于索引的擦除跳过元素
for (auto i = 0; i < entries.size(); i++) {
    if (config_status == ConfigDisable::Status::Disabled) {
        entries.erase(entries.begin() + i);  // ← 移动元素
    }                                         //   i++ 跳过移动后的那个
}
```

```cpp
// BUG 3：一个擦除路径正确，另一个不正确
while (it != incomplete_ids.end()) {
    if (current_action == nullptr) {
        incomplete_ids.erase(it);  // ← BUG：迭代器未重新分配
        continue;
    }
    it = incomplete_ids.erase(it); // ← 正确路径
}
```

**这些都可以编译，没有任何警告。** 在 Rust 中，借用检查器使所有三个都成为编译错误 — 您不能在迭代时修改集合，就是不行。

### 异常安全和 `dynamic_cast`/`new` 模式

现代 C++ 代码库仍然严重依赖没有编译时安全的模式：

```cpp
// 典型的 C++ 工厂模式 — 每个分支都是一个潜在的 bug
DriverBase* driver = nullptr;
if (dynamic_cast<ModelA*>(device)) {
    driver = new DriverForModelA(framework);
} else if (dynamic_cast<ModelB*>(device)) {
    driver = new DriverForModelB(framework);
}
// 如果 driver 仍然是 nullptr 怎么办？如果 new 抛出怎么办？谁拥有 driver？
```

在典型的 100K 行 C++ 代码库中，您可能会发现数百个 `dynamic_cast` 调用（每个都是潜在的运行时失败）、数百个原始 `new` 调用（每个都是潜在的泄漏）和数百个 `virtual`/`override` 方法（到处都是 vtable 开销）。

### 野引用和 lambda 捕获

```cpp
int& get_reference() {
    int x = 42;
    return x;  // 野引用 — 编译，运行时 UB
}

auto make_closure() {
    int local = 42;
    return [&local]() { return local; };  // 野捕获！
}
```

### 可视化：C++ 额外问题

```mermaid
graph TD
    ROOT["C++ 额外问题<br/>（在 C 问题之上）"] --> UAM["移动后使用"]
    ROOT --> CYCLE["引用循环"]
    ROOT --> ITER["迭代器失效"]
    ROOT --> EXC["异常安全"]
    ROOT --> TMPL["模板错误信息"]

    UAM --> UAM1["std::move 留下僵尸<br/>编译无警告"]
    CYCLE --> CYCLE1["shared_ptr 循环泄漏<br/>析构函数永不调用"]
    ITER --> ITER1["erase() 使迭代器失效<br/>真实生产 bug"]
    EXC --> EXC1["部分构造<br/>new 没有 try/catch"]
    TMPL --> TMPL1["30+ 行嵌套<br/>模板实例化错误"]

    style ROOT fill:#ff6b6b,color:#000
    style UAM fill:#ffa07a,color:#000
    style CYCLE fill:#ffa07a,color:#000
    style ITER fill:#ffa07a,color:#000
    style EXC fill:#ffa07a,color:#000
    style TMPL fill:#ffa07a,color:#000
```

---

## Rust 如何解决所有这些问题

上面列出的每个问题 — 来自 C 和 C++ — 都通过 Rust 的编译时保证得到防止：

| 问题 | Rust 的解决方案 |
|---------|-----------------|
| 缓冲区溢出 | 切片携带长度；索引有边界检查 |
| 野指针/使用后释放 | 生命周期系统在编译时证明引用是有效的 |
| 移动后使用 | 移动是破坏性的 — 编译器拒绝让您接触原始值 |
| 内存泄漏 | `Drop` trait = 无需规则五条的 RAII；自动、正确的清理 |
| 引用循环 | 所有权是树形的；`Rc` + `Weak` 使循环显式且可破坏 |
| 迭代器失效 | 借用检查器禁止在借用时修改集合 |
| NULL 指针 | 没有空。`Option<T>` 通过模式匹配强制显式处理 |
| 数据竞争 | `Send`/`Sync` trait 使数据竞争成为编译错误 |
| 未初始化变量 | 所有变量必须初始化；编译器强制执行 |
| 整数 UB | 调试版本溢出时 panic；发布版本包装（都有定义行为） |
| 异常 | 没有异常；`Result<T, E>` 在类型签名中可见，使用 `?` 传播 |
| 继承复杂性 | Trait + 组合；没有菱形继承问题，没有 vtable 脆弱性 |
| 忘记解锁互斥锁 | `Mutex<T>` 包装数据；锁守卫是唯一访问路径 |

```rust
fn rust_prevents_everything() {
    // ✅ 无缓冲区溢出 — 有边界检查
    let arr = [1, 2, 3, 4, 5];
    // arr[10];  // 运行时 panic，绝不是 UB

    // ✅ 无移动后使用 — 编译错误
    let data = vec![1, 2, 3];
    let moved = data;
    // data.len();  // 错误：移动后使用值

    // ✅ 无野指针 — 生命周期错误
    // let r;
    // { let x = 5; r = &x; }  // 错误：x 生命周期不够长

    // ✅ 无空指针 — Option 强制处理
    let maybe: Option<i32> = None;
    // maybe.unwrap();  // panic，但您应该使用 match 或 if let

    // ✅ 无数据竞争 — 编译错误
    // let mut shared = vec![1, 2, 3];
    // std::thread::spawn(|| shared.push(4));  // 错误：闭包可能超出
    // shared.push(5);                         //   借用的值
}
```

### Rust 的安全模型 — 全貌

```mermaid
graph TD
    RUST["Rust 安全保证"] --> OWN["所有权系统"]
    RUST --> BORROW["借用检查器"]
    RUST --> TYPES["类型系统"]
    RUST --> TRAITS["Send/Sync Trait"]

    OWN --> OWN1["无使用后释放<br/>无移动后使用<br/>无双重释放"]
    BORROW --> BORROW1["无野引用<br/>无迭代器失效<br/>通过引用无数据竞争"]
    TYPES --> TYPES1["无 NULL（Option&lt;T&gt;）<br/>无异常（Result&lt;T,E&gt;）<br/>无未初始化值"]
    TRAITS --> TRAITS1["无数据竞争<br/>Send = 安全转移<br/>Sync = 安全共享"]

    style RUST fill:#51cf66,color:#000
    style OWN fill:#91e5a3,color:#000
    style BORROW fill:#91e5a3,color:#000
    style TYPES fill:#91e5a3,color:#000
    style TRAITS fill:#91e5a3,color:#000
```

## 快速参考：C vs C++ vs Rust

| **概念** | **C** | **C++** | **Rust** | **关键区别** |
|-------------|-------|---------|----------|-------------------|
| 内存管理 | `malloc()/free()` | `unique_ptr`, `shared_ptr` | `Box<T>`, `Rc<T>`, `Arc<T>` | 自动，无循环，无僵尸 |
| 数组 | `int arr[10]` | `std::vector<T>`, `std::array<T>` | `Vec<T>`, `[T; N]` | 默认边界检查 |
| 字符串 | 带 `\0` 的 `char*` | `std::string`, `string_view` | `String`, `&str` | UTF-8 保证，生命周期检查 |
| 引用 | `int*`（原始） | `T&`, `T&&`（移动） | `&T`, `&mut T` | 生命周期 + 借用检查 |
| 多态 | 函数指针 | 虚函数，继承 | Trait，trait 对象 | 组合优于继承 |
| 泛型 | 宏 / `void*` | 模板 | 泛型 + trait bounds | 清晰的错误信息 |
| 错误处理 | 返回码，`errno` | 异常，`std::optional` | `Result<T, E>`, `Option<T>` | 无隐藏控制流 |
| NULL 安全 | `ptr == NULL` | `nullptr`, `std::optional<T>` | `Option<T>` | 强制空检查 |
| 线程安全 | 手动（pthreads） | 手动（`std::mutex` 等） | 编译时 `Send`/`Sync` | 数据竞争不可能 |
| 构建系统 | Make，CMake | CMake，Make 等 | Cargo | 集成工具链 |
| 未定义行为 | 猖獗 | 微妙的（符号溢出，别名） | 安全代码中为零 | 保证安全 |

***