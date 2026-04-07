# Rust `Box<T>`

> **您将学到：** Rust 的智能指针类型 — 用于堆分配的 `Box<T>`、用于共享所有权的 `Rc<T>`，以及用于内部可变性的 `Cell<T>`/`RefCell<T>`。这些建立在前面章节的所有权和生命周期概念之上。您还将看到关于使用 `Weak<T>` 打破引用循环的简要介绍。

**为什么使用 `Box<T>`？** 在 C 中，您使用 `malloc`/`free` 进行堆分配。在 C++ 中，`std::unique_ptr<T>` 包装 `new`/`delete`。Rust 的 `Box<T>` 是等价物 — 一个堆分配的单一所有者指针，在超出作用域时自动释放。与 `malloc` 不同，没有匹配的 `free` 可以忘记。与 `unique_ptr` 不同，不可能有移动后使用 — 编译器完全阻止了它。

**何时使用 `Box` vs 栈分配：**
- 包含的类型很大，您不想在栈上复制它
- 您需要一个递归类型（例如，包含自身的链表节点）
- 您需要 trait 对象（`Box<dyn Trait>`）

- `Box<T>` 可用于创建指向堆分配类型的指针。无论 `<T>` 的类型如何，指针始终是固定大小
```rust
fn main() {
    // 创建一个指向在堆上创建整数的指针（值为 42）
    let f = Box::new(42);
    println!("{} {}", *f, f);
    // 克隆一个 box 会创建新的堆分配
    let mut g = f.clone();
    *g = 43;
    println!("{f} {g}");
    // g 和 f 在这里超出作用域并自动释放
}
```
```mermaid
graph LR
    subgraph "栈"
        F["f: Box&lt;i32&gt;"]
        G["g: Box&lt;i32&gt;"]
    end

    subgraph "堆"
        HF["42"]
        HG["43"]
    end

    F -->|"拥有"| HF
    G -->|"拥有（克隆）"| HG

    style F fill:#51cf66,color:#000,stroke:#333
    style G fill:#51cf66,color:#000,stroke:#333
    style HF fill:#91e5a3,color:#000,stroke:#333
    style HG fill:#91e5a3,color:#000,stroke:#333
```

## 所有权与借用可视化

### C/C++ vs Rust：指针和所有权管理

```c
// C - 手动内存管理，潜在问题
void c_pointer_problems() {
    int* ptr1 = malloc(sizeof(int));
    *ptr1 = 42;
    
    int* ptr2 = ptr1;  // 两个指向相同内存
    int* ptr3 = ptr1;  // 三个指针指向相同内存
    
    free(ptr1);        // 释放内存
    
    *ptr2 = 43;        // 使用后释放 - 未定义行为！
    *ptr3 = 44;        // 使用后释放 - 未定义行为！
}
```

> **对于 C++ 开发者：** 智能指针有帮助，但不能防止所有问题：
>
> ```cpp
> // C++ - 智能指针有帮助，但不能防止所有问题
> void cpp_pointer_issues() {
>     auto ptr1 = std::make_unique<int>(42);
>     
>     // auto ptr2 = ptr1;  // 编译错误：unique_ptr 不可复制
>     auto ptr2 = std::move(ptr1);  // OK：所有权转移
>     
>     // 但 C++ 仍然允许移动后使用：
>     // std::cout << *ptr1;  // 编译！但未定义行为！
>     
>     // shared_ptr 别名：
>     auto shared1 = std::make_shared<int>(42);
>     auto shared2 = shared1;  // 两个都拥有数据
>     // 谁"真正"拥有它？都不是。到处都是引用计数开销。
> }
> ```

```rust
// Rust - 所有权系统防止这些问题
fn rust_ownership_safety() {
    let data = Box::new(42);  // data 拥有堆分配
    
    let moved_data = data;    // 所有权转移到 moved_data
    // data 不再可访问 - 如果使用则编译错误
    
    let borrowed = &moved_data;  // 不可变借用
    println!("{}", borrowed);    // 安全使用
    
    // moved_data 在超出作用域时自动释放
}
```

```mermaid
graph TD
    subgraph "C/C++ 内存管理问题"
        CP1["int* ptr1"] --> CM["堆内存<br/>值: 42"]
        CP2["int* ptr2"] --> CM
        CP3["int* ptr3"] --> CM
        CF["free(ptr1)"] --> CM_F["[错误] 已释放内存"]
        CP2 -.->|"使用后释放<br/>未定义行为"| CM_F
        CP3 -.->|"使用后释放<br/>未定义行为"| CM_F
    end
    
    subgraph "Rust 所有权系统"
        RO1["data: Box<i32>"] --> RM["堆内存<br/>值: 42"]
        RO1 -.->|"移动所有权"| RO2["moved_data: Box<i32>"]
        RO2 --> RM
        RO1_X["data: [警告] 已移动<br/>不可访问"]
        RB["&moved_data<br/>不可变借用"] -.->|"安全引用"| RM
        RD["超出作用域时自动 Drop"] --> RM
    end
    
    style CM_F fill:#ff6b6b,color:#000
    style CP2 fill:#ff6b6b,color:#000
    style CP3 fill:#ff6b6b,color:#000
    style RO1_X fill:#ffa07a,color:#000
    style RO2 fill:#51cf66,color:#000
    style RB fill:#91e5a3,color:#000
    style RD fill:#91e5a3,color:#000
```

### 借用规则可视化

```rust
fn borrowing_rules_example() {
    let mut data = vec![1, 2, 3, 4, 5];
    
    // 多个不可变借用 - OK
    let ref1 = &data;
    let ref2 = &data;
    println!("{:?} {:?}", ref1, ref2);  // 两个都可以使用
    
    // 可变借用 - 独占访问
    let ref_mut = &mut data;
    ref_mut.push(6);
    // ref1 和 ref2 在 ref_mut 活跃时不能使用
    
    // ref_mut 完成后，不可变借用再次工作
    let ref3 = &data;
    println!("{:?}", ref3);
}
```

```mermaid
graph TD
    subgraph "Rust 借用规则"
        D["mut data: Vec<i32>"]
        
        subgraph "阶段 1：多个不可变借用 [OK]"
            IR1["&data (ref1)"]
            IR2["&data (ref2)"]
            D --> IR1
            D --> IR2
            IR1 -.->|"只读访问"| MEM1["内存: [1,2,3,4,5]"]
            IR2 -.->|"只读访问"| MEM1
        end
        
        subgraph "阶段 2：独占可变借用 [OK]"
            MR["&mut data (ref_mut)"]
            D --> MR
            MR -.->|"独占读写"| MEM2["内存: [1,2,3,4,5,6]"]
            BLOCK["[错误] 其他借用被阻塞"]
        end
        
        subgraph "阶段 3：再次不可变借用 [OK]"
            IR3["&data (ref3)"]
            D --> IR3
            IR3 -.->|"只读访问"| MEM3["内存: [1,2,3,4,5,6]"]
        end
    end
    
    subgraph "C/C++ 允许的内容（危险）"
        CP["int* ptr"]
        CP2["int* ptr2"]
        CP3["int* ptr3"]
        CP --> CMEM["相同内存"]
        CP2 --> CMEM
        CP3 --> CMEM
        RACE["[错误] 可能的数据竞争<br/>[错误] 可能的使用后释放"]
    end
    
    style MEM1 fill:#91e5a3,color:#000
    style MEM2 fill:#91e5a3,color:#000
    style MEM3 fill:#91e5a3,color:#000
    style BLOCK fill:#ffa07a,color:#000
    style RACE fill:#ff6b6b,color:#000
    style CMEM fill:#ff6b6b,color:#000
```

---

## 内部可变性：`Cell<T>` 和 `RefCell<T>`

回想一下，默认情况下 Rust 中的变量是不可变的。有时需要让大部分类型只读，同时允许对单个字段进行写访问。

```rust
struct Employee {
    employee_id : u64,   // 这个必须不可变
    on_vacation: bool,   // 如果我们想允许写访问这个字段，但使 employee_id 不可变呢？
}
```

- 回想一下，Rust 允许对变量有*单个可变*引用和任意数量的*不可变*引用 — 在*编译时*强制执行
- 如果我们想传递一个*不可变*的员工向量，*但*允许 `on_vacation` 字段被更新，同时确保 `employee_id` 不能被改变，该怎么办？

### `Cell<T>` — Copy 类型的内部可变性

- `Cell<T>` 提供**内部可变性**，即对本来只读的引用的特定元素进行写访问
- 通过将值移入和移出工作（`.get()` 需要 `T: Copy`）

### `RefCell<T>` — 带运行时借用检查的内部可变性

- `RefCell<T>` 提供一个使用引用的变体
    - 在**运行时**强制执行 Rust 借用检查，而不是编译时
    - 允许单个*可变*借用，但如果有任何其他引用活跃，则**panic**
    - 使用 `.borrow()` 进行不可变访问，使用 `.borrow_mut()` 进行可变访问

### 何时选择 `Cell` vs `RefCell`

| 标准 | `Cell<T>` | `RefCell<T>` |
|-----------|-----------|-------------|
| 适用于 | `Copy` 类型（整数、布尔、浮点） | 任何类型（`String`、`Vec`、结构体） |
| 访问模式 | 复制值进出（`.get()`、`.set()`） | 就地借用（`.borrow()`、`.borrow_mut()`） |
| 失败模式 | 不会失败 — 无运行时检查 | 如果您在另一个借用活跃时可变借用，则**panic** |
| 开销 | 零 — 只是复制字节 | 小 — 在运行时跟踪借用状态 |
| 何时使用 | 您需要在不可变结构内使用可变标志、计数器或小值 | 您需要在不可变结构内改变 `String`、`Vec` 或复杂类型 |

---

## 共享所有权：`Rc<T>`

`Rc<T>` 允许对*不可变*数据进行引用计数的共享所有权。如果我们想在多个地方存储相同的 `Employee` 而不复制，该怎么办？

```rust
#[derive(Debug)]
struct Employee {
    employee_id: u64,
}
fn main() {
    let mut us_employees = vec![];
    let mut all_global_employees = Vec::<Employee>::new();
    let employee = Employee { employee_id: 42 };
    us_employees.push(employee);
    // 不会编译 — employee 已经被移动
    //all_global_employees.push(employee);
}
```

`Rc<T>` 通过允许共享*不可变*访问来解决这个问题：
- 包含的类型自动解引用
- 当引用计数变为 0 时，类型被 drop

```rust
use std::rc::Rc;
#[derive(Debug)]
struct Employee {employee_id: u64}
fn main() {
    let mut us_employees = vec![];
    let mut all_global_employees = vec![];
    let employee = Employee { employee_id: 42 };
    let employee_rc = Rc::new(employee);
    us_employees.push(employee_rc.clone());
    all_global_employees.push(employee_rc.clone());
    let employee_one = all_global_employees.get(0); // 共享不可变引用
    for e in us_employees {
        println!("{}", e.employee_id);  // 共享不可变引用
    }
    println!("{employee_one:?}");
}
```

> **对于 C++ 开发者：智能指针映射**
>
> | C++ 智能指针 | Rust 等价物 | 关键区别 |
> |---|---|---|
> | `std::unique_ptr<T>` | `Box<T>` | Rust 版本是默认的 — 移动是语言级别的，不是可选的 |
> | `std::shared_ptr<T>` | `Rc<T>`（单线程）/ `Arc<T>`（多线程） | `Rc` 没有原子开销；仅在跨线程共享时使用 `Arc` |
> | `std::weak_ptr<T>` | `Weak<T>`（来自 `Rc::downgrade()` 或 `Arc::downgrade()`） | 相同目的：打破引用循环 |
>
> **关键区别**：在 C++ 中，您*选择*使用智能指针。在 Rust 中，拥有值（`T`）和借用（`&T`）涵盖大多数用例 — 仅在需要堆分配或共享所有权时才使用 `Box`/`Rc`/`Arc`。

### 使用 `Weak<T>` 打破引用循环

`Rc<T>` 使用引用计数 — 如果两个 `Rc` 值互相指向，都永远不会 drop（循环）。`Weak<T>` 解决了这个问题：

```rust
use std::rc::{Rc, Weak};

struct Node {
    value: i32,
    parent: Option<Weak<Node>>,  // 弱引用 — 不阻止 drop
}

fn main() {
    let parent = Rc::new(Node { value: 1, parent: None });
    let child = Rc::new(Node {
        value: 2,
        parent: Some(Rc::downgrade(&parent)),  // 弱引用指向父节点
    });

    // 要使用 Weak，请尝试升级它 — 返回 Option<Rc<T>>
    if let Some(parent_rc) = child.parent.as_ref().unwrap().upgrade() {
        println!("Parent value: {}", parent_rc.value);
    }
    println!("Parent strong count: {}", Rc::strong_count(&parent)); // 1，不是 2
}
```

> `Weak<T>` 在 [避免过度的 clone()](ch17-1-avoiding-excessive-clone.md) 中有更深入的介绍。目前，关键要点：**在树/图结构中使用 `Weak` 作为"反向引用"以避免内存泄漏。**

---

## 结合 `Rc` 与内部可变性

当您结合 `Rc<T>`（共享所有权）与 `Cell<T>` 或 `RefCell<T>`（内部可变性）时，真正的力量就显现了。这允许多个所有者**读取和修改**共享数据：

| 模式 | 使用场景 |
|---------|----------|
| `Rc<RefCell<T>>` | 共享、可变数据（单线程） |
| `Arc<Mutex<T>>` | 共享、可变数据（多线程 — 参见 [ch13](ch13-concurrency.md)） |
| `Rc<Cell<T>>` | 共享、可变 Copy 类型（简单标志、计数器） |

---

# 练习：共享所有权与内部可变性

🟡 **进阶**

- **第 1 部分（Rc）**：创建一个带有 `employee_id: u64` 和 `name: String` 的 `Employee` 结构体。将其放入 `Rc<Employee>` 并克隆到两个单独的 `Vec` 中（`us_employees` 和 `global_employees`）。从两个向量打印以显示它们共享相同的数据。
- **第 2 部分（Cell）**：为 `Employee` 添加 `on_vacation: Cell<bool>` 字段。传递一个不可变的 `&Employee` 引用给一个函数，并从该函数内部切换 `on_vacation` — 而不使引用可变。
- **第 3 部分（RefCell）**：将 `name: String` 替换为 `name: RefCell<String>`，并编写一个通过 `&Employee`（不可变引用）将后缀附加到员工姓名的函数。

**起始代码：**
```rust
use std::cell::{Cell, RefCell};
use std::rc::Rc;

#[derive(Debug)]
struct Employee {
    employee_id: u64,
    name: RefCell<String>,
    on_vacation: Cell<bool>,
}

fn toggle_vacation(emp: &Employee) {
    // TODO：使用 Cell::set() 翻转 on_vacation
}

fn append_title(emp: &Employee, title: &str) {
    // TODO：通过 RefCell 可变借用 name 并 push_str 后缀
}

fn main() {
    // TODO：创建员工，包装在 Rc 中，克隆到两个 Vec，
    // 调用 toggle_vacation 和 append_title，打印结果
}
```

<details><summary>解决方案（点击展开）</summary>

```rust
use std::cell::{Cell, RefCell};
use std::rc::Rc;

#[derive(Debug)]
struct Employee {
    employee_id: u64,
    name: RefCell<String>,
    on_vacation: Cell<bool>,
}

fn toggle_vacation(emp: &Employee) {
    emp.on_vacation.set(!emp.on_vacation.get());
}

fn append_title(emp: &Employee, title: &str) {
    emp.name.borrow_mut().push_str(title);
}

fn main() {
    let emp = Rc::new(Employee {
        employee_id: 42,
        name: RefCell::new("Alice".to_string()),
        on_vacation: Cell::new(false),
    });

    let mut us_employees = vec![];
    let mut global_employees = vec![];
    us_employees.push(Rc::clone(&emp));
    global_employees.push(Rc::clone(&emp));

    // 通过不可变引用切换假期
    toggle_vacation(&emp);
    println!("On vacation: {}", emp.on_vacation.get()); // true

    // 通过不可变引用附加标题
    append_title(&emp, ", Sr. Engineer");
    println!("Name: {}", emp.name.borrow()); // "Alice, Sr. Engineer"

    // 两个 Vec 看到相同的数据（Rc 共享所有权）
    println!("US: {:?}", us_employees[0].name.borrow());
    println!("Global: {:?}", global_employees[0].name.borrow());
    println!("Rc strong count: {}", Rc::strong_count(&emp));
}
// 输出：
// On vacation: true
// Name: Alice, Sr. Engineer
// US: "Alice, Sr. Engineer"
// Global: "Alice, Sr. Engineer"
// Rc strong count: 3
```

</details>