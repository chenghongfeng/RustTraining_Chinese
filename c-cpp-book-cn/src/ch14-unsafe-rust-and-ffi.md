# Unsafe Rust

> **您将学到：** 何时以及如何使用 `unsafe` — 原始指针解引用、FFI（外部函数接口）用于从 Rust 调用 C 反之亦然、用于字符串互操作的 `CString`/`CStr`，以及如何围绕不安全代码编写安全包装器。

- `unsafe` 解锁了 Rust 编译器通常不允许的功能的访问权限
    - 解引用原始指针
    - 访问*可变的*静态变量
    - https://doc.rust-lang.org/book/ch19-01-unsafe-rust.html
- 权力越大，责任越大
    - `unsafe` 告诉编译器："我，程序员，负责维护编译器通常保证的不变式"
    - 必须保证没有别名可变和不可变引用、没有悬挂指针、没有无效引用、...
    - `unsafe` 的使用应限制在尽可能小的作用域
    - 所有使用 `unsafe` 的代码都应该有"安全"注释描述假设

### Unsafe Rust 示例
```rust
unsafe fn harmless() {}
fn main() {
    // Safety：我们正在调用一个无害的不安全函数
    unsafe {
        harmless();
    }
    let a = 42u32;
    let p = &a as *const u32;
    // Safety：p 是指向将保留在作用域内的变量的有效指针
    unsafe {
        println!("{}", *p);
    }
    // Safety：不安全；仅用于说明目的
    let dangerous_buffer = 0xb8000 as *mut u32;
    unsafe {
        println!("About to go kaboom!!!");
        *dangerous_buffer = 0; // 这在大多数现代机器上会 SEGV
    }
}
```

### 简单 FFI 示例（Rust 库函数被 C 使用）

## FFI 字符串：CString 和 CStr

FFI 代表 *外部函数接口* — Rust 用于调用用其他语言（如 C）编写的函数的机制，反之亦然。

在与 C 代码接口时，Rust 的 `String` 和 `&str` 类型（没有空终止符的 UTF-8）与 C 字符串（空终止的字节数组）不能直接兼容。Rust 为此从 `std::ffi` 提供了 `CString`（拥有的）和 `CStr`（借用的）：

| 类型 | 类比 | 何时使用 |
|------|-------------|----------|
| `CString` | `String`（拥有的） | 从 Rust 数据创建 C 字符串 |
| `&CStr` | `&str`（借用的） | 从外国代码接收 C 字符串 |

```rust
use std::ffi::{CString, CStr};
use std::os::raw::c_char;

fn demo_ffi_strings() {
    // 创建一个 C 兼容字符串（添加空终止符）
    let c_string = CString::new("Hello from Rust").expect("CString::new failed");
    let ptr: *const c_char = c_string.as_ptr();

    // 将 C 字符串转回 Rust（不安全，因为我们信任指针）
    // Safety：ptr 是有效的且是空终止的（我们上面刚创建的）
    let back_to_rust: &CStr = unsafe { CStr::from_ptr(ptr) };
    let rust_str: &str = back_to_rust.to_str().expect("Invalid UTF-8");
    println!("{}", rust_str);
}
```

> **警告**：`CString::new()` 如果输入包含内部空字节（`\0`）将返回错误。始终处理 `Result`。您将在下面的 FFI 示例中广泛看到 `CStr` 的使用。

- FFI 方法必须用 `#[no_mangle]` 标记以确保编译器不会破坏名称
- 我们将把 crate 编译为静态库
    ```
    #[no_mangle]
    pub extern "C" fn add(left: u64, right: u64) -> u64 {
        left + right
    }
    ```
- 我们将编译以下 C 代码并将其链接到我们的静态库。
    ```
    #include <stdio.h>
    #include <stdint.h>
    extern uint64_t add(uint64_t, uint64_t);
    int main() {
        printf("Add returned %llu\n", add(21, 21));
    }
    ```

### 复杂 FFI 示例
- 在以下示例中，我们将创建一个 Rust 日志接口并将其暴露给 [PYTHON] 和 `C`
    - 我们将看到相同的接口如何从 Rust 和 C 本地使用
    - 我们将探索使用 `cbindgen` 等工具为 `C` 生成头文件
    - 我们将看到 `unsafe` 包装器如何充当安全 Rust 代码的桥梁

## Logger 辅助函数
```rust
fn create_or_open_log_file(log_file: &str, overwrite: bool) -> Result<File, String> {
    if overwrite {
        File::create(log_file).map_err(|e| e.to_string())
    } else {
        OpenOptions::new()
            .write(true)
            .append(true)
            .open(log_file)
            .map_err(|e| e.to_string())
    }
}

fn log_to_file(file_handle: &mut File, message: &str) -> Result<(), String> {
    file_handle
        .write_all(message.as_bytes())
        .map_err(|e| e.to_string())
}
```

## Logger 结构体
```rust
struct SimpleLogger {
    log_level: LogLevel,
    file_handle: File,
}

impl SimpleLogger {
    fn new(log_file: &str, overwrite: bool, log_level: LogLevel) -> Result<Self, String> {
        let file_handle = create_or_open_log_file(log_file, overwrite)?;
        Ok(Self {
            file_handle,
            log_level,
        })
    }

    fn log_message(&mut self, log_level: LogLevel, message: &str) -> Result<(), String> {
        if log_level as u32 <= self.log_level as u32 {
            let timestamp = Local::now().format("%Y-%m-%d %H:%M:%S").to_string();
            let message = format!("Simple: {timestamp} {log_level} {message}\n");
            log_to_file(&mut self.file_handle, &message)
        } else {
            Ok(())
        }
    }
}
```

## 测试
- 用 Rust 测试功能很简单
    - 测试方法用 `#[test]` 装饰，不属于编译的二进制文件
    - 很容易为测试目的创建 mock 方法
```rust
#[test]
fn testfunc() -> Result<(), String> {
    let mut logger = SimpleLogger::new("test.log", false, LogLevel::INFO)?;
    logger.log_message(LogLevel::TRACELEVEL1, "Hello world")?;
    logger.log_message(LogLevel::CRITICAL, "Critical message")?;
    Ok(()) // 编译器在这里自动 drop logger
}
```
```bash
cargo test
```

## (C)-Rust FFI
- cbindgen 是为导出的 Rust 函数生成头文件的出色工具
    - 可以使用 cargo 安装
```bash
cargo install cbindgen
cbindgen
```
- 函数和结构体可以使用 `#[no_mangle]` 和 `#[repr(C)]` 导出
    - 我们将假设常见的接口模式是将 `**` 传入实际实现，成功返回 0，错误返回非零
    - **透明 vs 不透明结构体**：我们的 `SimpleLogger` 作为*不透明指针*（`*mut SimpleLogger`）传递 — C 端从不访问其字段，所以不需要 `#[repr(C)]`。当 C 代码需要直接读/写结构体字段时使用 `#[repr(C)]`：

```rust
// 不透明 — C 只持有指针，从不检查字段。不需要 #[repr(C)]。
struct SimpleLogger { /* 仅 Rust 字段 */ }

// 透明 — C 直接读/写字段。必须使用 #[repr(C)]。
#[repr(C)]
pub struct Point {
    pub x: f64,
    pub y: f64,
}
```
```c
typedef struct SimpleLogger SimpleLogger;
uint32_t create_simple_logger(const char *file_name, struct SimpleLogger **out_logger);
uint32_t log_entry(struct SimpleLogger *logger, const char *message);
uint32_t drop_logger(struct SimpleLogger *logger);
```

- 注意我们需要大量健全性检查
- 我们必须显式泄漏内存以防止 Rust 自动释放
```rust
#[no_mangle]
pub extern "C" fn create_simple_logger(file_name: *const std::os::raw::c_char, out_logger: *mut *mut SimpleLogger) -> u32 {
    use std::ffi::CStr;
    // 确保指针不为 NULL
    if file_name.is_null() || out_logger.is_null() {
        return 1;
    }
    // Safety：传入的指针要么是 NULL 要么是 0 终止的（按合同）
    let file_name = unsafe {
        CStr::from_ptr(file_name)
    };
    let file_name = file_name.to_str();
    // 确保 file_name 没有垃圾字符
    if file_name.is_err() {
        return 1;
    }
    let file_name = file_name.unwrap();
    // 假设一些默认值；我们将在实际中传入它们
    let new_logger = SimpleLogger::new(file_name, false, LogLevel::CRITICAL);
    // 检查我们能够构造 logger
    if new_logger.is_err() {
        return 1;
    }
    let new_logger = Box::new(new_logger.unwrap());
    // 这防止 Box 在超出作用域时被 drop
    let logger_ptr: *mut SimpleLogger = Box::leak(new_logger);
    // Safety：logger 是非空的且 logger_ptr 是有效的
    unsafe {
        *out_logger = logger_ptr;
    }
    return 0;
}
```

- 我们在 `log_entry()` 中有类似的错误检查
```rust
#[no_mangle]
pub extern "C" fn log_entry(logger: *mut SimpleLogger, message: *const std::os::raw::c_char) -> u32 {
    use std::ffi::CStr;
    if message.is_null() || logger.is_null() {
        return 1;
    }
    // Safety：message 是非空的
    let message = unsafe {
        CStr::from_ptr(message)
    };
    let message = message.to_str();
    // 确保 file_name 没有垃圾字符
    if message.is_err() {
        return 1;
    }
    // Safety：logger 是先前由 create_simple_logger() 构造的有效指针
    unsafe {
        (*logger).log_message(LogLevel::CRITICAL, message.unwrap()).is_err() as u32
    }
}

#[no_mangle]
pub extern "C" fn drop_logger(logger: *mut SimpleLogger) -> u32 {
    if logger.is_null() {
        return 1;
    }
    // Safety：logger 是先前由 create_simple_logger() 构造的有效指针
    unsafe {
        // 这构造一个 Box<SimpleLogger>，当它超出作用域时被 drop
        let _ = Box::from_raw(logger);
    }
    0
}
```

- 我们可以用 Rust 测试我们的 (C)-FFI，或通过编写 (C)-程序
```rust
#[test]
fn test_c_logger() {
    // c".." 创建一个 NULL 终止字符串
    let file_name = c"test.log".as_ptr() as *const std::os::raw::c_char;
    let mut c_logger: *mut SimpleLogger = std::ptr::null_mut();
    assert_eq!(create_simple_logger(file_name, &mut c_logger), 0);
    // 这是手动创建 c"..." 字符串的方式
    let message = b"message from C\0".as_ptr() as *const std::os::raw::c_char;
    assert_eq!(log_entry(c_logger, message), 0);
    drop_logger(c_logger);
}
```
```c
#include "logger.h"
...
int main() {
    SimpleLogger *logger = NULL;
    if (create_simple_logger("test.log", &logger) == 0) {
        log_entry(logger, "Hello from C");
        drop_logger(logger); /* Needed to close handle, etc.*/
    }
    ...
}
```

## 确保不安全代码的正确性
- TL;DR 版本是使用 `unsafe` 需要深思熟虑
    - 始终记录代码所做的安全假设并与专家一起审查
    - 使用 cbindgen、Miri、Valgrind 等可以帮助验证正确性的工具
    - **永远不要让 panic 跨越 FFI 边界展开** — 这是 UB。在 FFI 入口点使用 `std::panic::catch_unwind`，或在配置中设置 `panic = "abort"`
    - 如果结构体跨 FFI 共享，用 `#[repr(C)]` 标记它以保证 C 兼容的内存布局
    - 查阅 https://doc.rust-lang.org/nomicon/intro.html（"Rustonomicon" — 不安全 Rust 的黑暗艺术）
    - 寻求内部专家的帮助

### 验证工具：Miri vs Valgrind

C++ 开发者熟悉 Valgrind 和 sanitizer。Rust 有这些**加上** Miri，对 Rust 特定的 UB 更精确：

| | **Miri** | **Valgrind** | **C++ sanitizer (ASan/MSan/UBSan)** |
|---|---------|-------------|--------------------------------------|
| **捕捉内容** | Rust 特定 UB：堆叠借用、无效 `enum` 判别式、未初始化读取、别名违规 | 内存泄漏、释放后使用、无效读/写、未初始化内存 | 缓冲区溢出、释放后使用、数据竞争、UB |
| **如何工作** | 解释 MIR（Rust 的中级 IR）— 无本机执行 | 在运行时对编译的二进制文件进行工具化 | 编译时工具化 |
| **FFI 支持** | ❌ 无法跨越 FFI 边界（跳过 C 调用） | ✅ 适用于任何编译的二进制文件，包括 FFI | ✅ 如果 C 代码也用 sanitizer 编译则有效 |
| **速度** | 比本机慢约 100 倍 | 比本机慢约 10-50 倍 | 比本机慢约 2-5 倍 |
| **何时使用** | 纯 Rust `unsafe` 代码、数据结构不变量 | FFI 代码、完整二进制集成测试 | FFI 的 C/C++ 端、性能敏感的测试 |
| **捕捉别名 bug** | ✅ 堆叠借用模型 | ❌ | 部分（TSan 用于数据竞争） |

**建议**：**两者都使用** — 纯 Rust 用 Miri，FFI 用 Valgrind：

- **Miri** — 捕捉 Valgrind 无法看到的 Rust 特定 UB（别名违规、无效 enum 值、堆叠借用）：
    ```
    rustup +nightly component add miri
    cargo +nightly miri test                    # 在 Miri 下运行所有测试
    cargo +nightly miri test -- test_name       # 运行特定测试
    ```
    > ⚠️ Miri 需要 nightly，无法执行 FFI 调用。将不安全的 Rust 逻辑隔离到可测试的单元中。

- **Valgrind** — 您已经熟悉的工具，适用于包括 FFI 在内的编译二进制文件：
    ```
    sudo apt install valgrind
    cargo install cargo-valgrind
    cargo valgrind test                         # 在 Valgrind 下运行所有测试
    ```
    > 捕捉 FFI 代码中常见的 `Box::leak` / `Box::from_raw` 模式中的泄漏。

- **cargo-careful** — 使用额外运行时检查运行测试（在常规测试和 Miri 之间）：
    ```
    cargo install cargo-careful
    cargo +nightly careful test
    ```

## Unsafe Rust 总结
- `cbindgen` 是 (C) FFI 到 Rust 的出色工具
    - 在另一个方向使用 `bindgen` 用于 FFI 接口（查阅大量文档）
- **不要假设您的不安全代码是正确的，或者从安全 Rust 使用它是可以的。很容易犯错误，即使看似正确的代码也可能因微妙的原因而错误**
    - 使用工具验证正确性
    - 如果仍有疑问，寻求专家建议
- 确保您的 `unsafe` 代码有注释，明确记录假设及其正确性原因
    - `unsafe` 代码的调用者也应在安全方面有相应的注释，并遵守限制

# 练习：编写安全的 FFI 包装器

🔴 **挑战** — 需要理解 unsafe 块、原始指针和安全 API 设计

- 围绕一个 `unsafe` FFI 风格函数编写一个安全的 Rust 包装器。这个练习模拟调用一个将格式化字符串写入调用者提供的缓冲区的 C 函数。
- **第 1 步**：实现不安全函数 `unsafe_greet`，将问候语写入原始 `*mut u8` 缓冲区
- **第 2 步**：编写安全包装器 `safe_greet`，分配 `Vec<u8>`，调用不安全函数，并返回 `String`
- **第 3 步**：为每个 unsafe 块添加适当的 `// Safety：` 注释

**起始代码：**
```rust
use std::fmt::Write as _;

/// 模拟 C 函数：将 "Hello, <name>!" 写入缓冲区。
/// 返回写入的字节数（不包括空终止符）。
/// # Safety
/// - `buf` 必须指向至少 `buf_len` 个可写字节
/// - `name` 必须是指向空终止 C 字符串的有效指针
unsafe fn unsafe_greet(buf: *mut u8, buf_len: usize, name: *const u8) -> isize {
    // TODO：构建问候语，将字节复制到 buf，返回长度
    // 提示：使用 std::ffi::CStr::from_ptr 或手动迭代字节
    todo!()
}

/// 安全包装器 — 公共 API 中没有 unsafe
fn safe_greet(name: &str) -> Result<String, String> {
    // TODO：分配 Vec<u8> 缓冲区，创建空终止名称，
    // 在带 Safety 注释的 unsafe 块内调用 unsafe_greet，
    // 将结果转回 String
    todo!()
}

fn main() {
    match safe_greet("Rustacean") {
        Ok(msg) => println!("{msg}"),
        Err(e) => eprintln!("Error: {e}"),
    }
    // 预期输出：Hello, Rustacean!
}
```

<details><summary>解决方案（点击展开）</summary>

```rust
use std::ffi::CStr;

/// 模拟 C 函数：将 "Hello, <name>!" 写入缓冲区。
/// 返回写入的字节数，或如果缓冲区太小则返回 -1。
/// # Safety
/// - `buf` 必须指向至少 `buf_len` 个可写字节
/// - `name` 必须是指向空终止 C 字符串的有效指针
unsafe fn unsafe_greet(buf: *mut u8, buf_len: usize, name: *const u8) -> isize {
    // Safety：调用者保证 name 是有效的空终止字符串
    let name_cstr = unsafe { CStr::from_ptr(name as *const std::os::raw::c_char) };
    let name_str = match name_cstr.to_str() {
        Ok(s) => s,
        Err(_) => return -1,
    };
    let greeting = format!("Hello, {}!", name_str);
    if greeting.len() > buf_len {
        return -1;
    }
    // Safety：buf 指向至少 buf_len 个可写字节（调用者保证）
    unsafe {
        std::ptr::copy_nonoverlapping(greeting.as_ptr(), buf, greeting.len());
    }
    greeting.len() as isize
}

/// 安全包装器 — 公共 API 中没有 unsafe
fn safe_greet(name: &str) -> Result<String, String> {
    let mut buffer = vec![0u8; 256];
    // 为 C API 创建空终止版本的 name
    let name_with_null: Vec<u8> = name.bytes().chain(std::iter::once(0)).collect();

    // Safety：buffer 有 256 个可写字节，name_with_null 是空终止的
    let bytes_written = unsafe {
        unsafe_greet(buffer.as_mut_ptr(), buffer.len(), name_with_null.as_ptr())
    };

    if bytes_written < 0 {
        return Err("Buffer too small or invalid name".to_string());
    }

    String::from_utf8(buffer[..bytes_written as usize].to_vec())
        .map_err(|e| format!("Invalid UTF-8: {e}"))
}

fn main() {
    match safe_greet("Rustacean") {
        Ok(msg) => println!("{msg}"),
        Err(e) => eprintln!("Error: {e}"),
    }
}
// 输出：
// Hello, Rustacean!
```

</details>