# C++ 程序员测试模式

> **您将学到：** Rust 内置测试框架 — `#[test]`、`#[should_panic]`、返回 Result 的测试、用于测试数据的构建器模式、基于 trait 的 mock、使用 `proptest` 的属性测试、使用 `insta` 的快照测试，以及集成测试组织。取代 Google Test + CMake 的零配置测试。

C++ 测试通常依赖外部框架（Google Test、Catch2、Boost.Test）和复杂的构建集成。Rust 的测试框架**内置于语言和工具链中** — 无需依赖、无需 CMake 集成、无需测试运行器配置。

### 测试属性 beyond `#[test]`

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn basic_pass() {
        assert_eq!(2 + 2, 4);
    }

    // 期望 panic — 等价于 GTest 的 EXPECT_DEATH
    #[test]
    #[should_panic]
    fn out_of_bounds_panics() {
        let v = vec![1, 2, 3];
        let _ = v[10]; // Panic — 测试通过
    }

    // 期望带有特定消息子串的 panic
    #[test]
    #[should_panic(expected = "index out of bounds")]
    fn specific_panic_message() {
        let v = vec![1, 2, 3];
        let _ = v[10];
    }

    // 返回 Result<(), E> 的测试 — 使用 ? 而不是 unwrap()
    #[test]
    fn test_with_result() -> Result<(), String> {
        let value: u32 = "42".parse().map_err(|e| format!("{e}"))?;
        assert_eq!(value, 42);
        Ok(())
    }

    // 默认忽略慢速测试 — 使用 `cargo test -- --ignored` 运行
    #[test]
    #[ignore]
    fn slow_integration_test() {
        std::thread::sleep(std::time::Duration::from_secs(10));
    }
}
```

```bash
cargo test                          # 运行所有非忽略的测试
cargo test -- --ignored             # 仅运行忽略的测试
cargo test -- --include-ignored     # 运行包括忽略的所有测试
cargo test test_name                # 运行匹配名称模式的测试
cargo test -- --nocapture           # 显示测试期间的 println! 输出
cargo test -- --test-threads=1      # 串行运行测试（用于共享状态）
```

### 测试辅助：测试数据的构建器模式

在 C++ 中您使用 Google Test 夹具（`class MyTest : public ::testing::Test`）。在 Rust 中，使用构建器函数或 `Default` trait：

```rust
#[cfg(test)]
mod tests {
    use super::*;

    // 构建器函数 — 使用合理默认值创建测试数据
    fn make_gpu_event(severity: Severity, fault_code: u32) -> DiagEvent {
        DiagEvent {
            source: "accel_diag".to_string(),
            severity,
            message: format!("Test event FC:{fault_code}"),
            fault_code,
        }
    }

    // 可重用的测试夹具 — 一组预构建的事件
    fn sample_events() -> Vec<DiagEvent> {
        vec![
            make_gpu_event(Severity::Critical, 67956),
            make_gpu_event(Severity::Warning, 32709),
            make_gpu_event(Severity::Info, 10001),
        ]
    }

    #[test]
    fn filter_critical_events() {
        let events = sample_events();
        let critical: Vec<_> = events.iter()
            .filter(|e| e.severity == Severity::Critical)
            .collect();
        assert_eq!(critical.len(), 1);
        assert_eq!(critical[0].fault_code, 67956);
    }
}
```

### 使用 trait 进行 Mock

在 C++ 中，mock 需要 Google Mock 框架或手动虚函数覆盖。在 Rust 中，为依赖定义一个 trait，并在测试中交换实现：

```rust
// 生产 trait
trait SensorReader {
    fn read_temperature(&self, sensor_id: u32) -> Result<f64, String>;
}

// 生产实现
struct HwSensorReader;
impl SensorReader for HwSensorReader {
    fn read_temperature(&self, sensor_id: u32) -> Result<f64, String> {
        // 真实硬件调用...
        Ok(72.5)
    }
}

// 测试 mock — 返回可预测的值
#[cfg(test)]
struct MockSensorReader {
    temperatures: std::collections::HashMap<u32, f64>,
}

#[cfg(test)]
impl SensorReader for MockSensorReader {
    fn read_temperature(&self, sensor_id: u32) -> Result<f64, String> {
        self.temperatures.get(&sensor_id)
            .copied()
            .ok_or_else(|| format!("Unknown sensor {sensor_id}"))
    }
}

// 被测试的函数 — 对读取器泛型化
fn check_overtemp(reader: &impl SensorReader, ids: &[u32], threshold: f64) -> Vec<u32> {
    ids.iter()
        .filter(|&&id| reader.read_temperature(id).unwrap_or(0.0) > threshold)
        .copied()
        .collect()
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn detect_overtemp_sensors() {
        let mut mock = MockSensorReader { temperatures: Default::default() };
        mock.temperatures.insert(0, 72.5);
        mock.temperatures.insert(1, 91.0);  // 超过阈值
        mock.temperatures.insert(2, 65.0);

        let hot = check_overtemp(&mock, &[0, 1, 2], 80.0);
        assert_eq!(hot, vec![1]);
    }
}
```

### 测试中的临时文件和目录

C++ 测试通常使用平台特定的临时目录。Rust 有 `tempfile`：

```rust
// Cargo.toml: [dev-dependencies]
// tempfile = "3"

#[cfg(test)]
mod tests {
    use super::*;
    use tempfile::NamedTempFile;
    use std::io::Write;

    #[test]
    fn parse_config_from_file() -> Result<(), Box<dyn std::error::Error>> {
        // 创建一个临时文件，drop 时自动删除
        let mut file = NamedTempFile::new()?;
        writeln!(file, r#"{{"sku": "ServerNode", "level": "Quick"}}"#)?;

        let config = load_config(file.path().to_str().unwrap())?;
        assert_eq!(config.sku, "ServerNode");
        Ok(())
        // file 在这里被删除 — 无需清理代码
    }
}
```

### 使用 `proptest` 进行属性测试

不要编写特定的测试用例，而是描述**属性**，这些属性应该对所有输入都成立。`proptest` 生成随机输入并找到最小的失败案例：

```rust
// Cargo.toml: [dev-dependencies]
// proptest = "1"

#[cfg(test)]
mod tests {
    use proptest::prelude::*;

    fn parse_and_format(n: u32) -> String {
        format!("{n}")
    }

    proptest! {
        #[test]
        fn roundtrip_u32(n: u32) {
            let formatted = parse_and_format(n);
            let parsed: u32 = formatted.parse().unwrap();
            prop_assert_eq!(n, parsed);
        }

        #[test]
        fn string_contains_no_null(s in "[a-zA-Z0-9 ]{0,100}") {
            prop_assert!(!s.contains('\0'));
        }
    }
}
```

### 使用 `insta` 进行快照测试

对于产生复杂输出（JSON、格式化的字符串）的测试，`insta` 自动生成和管理参考快照：

```rust
// Cargo.toml: [dev-dependencies]
// insta = { version = "1", features = ["json"] }

#[cfg(test)]
mod tests {
    use insta::assert_json_snapshot;

    #[test]
    fn der_entry_format() {
        let entry = DerEntry {
            fault_code: 67956,
            component: "GPU".to_string(),
            message: "ECC error detected".to_string(),
        };
        // 第一次运行：在 tests/snapshots/ 中创建快照文件
        // 后续运行：与保存的快照比较
        assert_json_snapshot!(entry);
    }
}
```

```bash
cargo insta test              # 运行测试并审查新的/更改的快照
cargo insta review            # 交互式审查快照更改
```

### C++ vs Rust 测试比较

| **C++（Google Test）** | **Rust** | **备注** |
|----------------------|---------|----------|
| `TEST(Suite, Name) { }` | `#[test] fn name() { }` | 无需 suite/class 层次结构 |
| `ASSERT_EQ(a, b)` | `assert_eq!(a, b)` | 内置宏，无需框架 |
| `ASSERT_NEAR(a, b, eps)` | `assert!((a - b).abs() < eps)` | 或使用 `approx` crate |
| `EXPECT_THROW(expr, type)` | `#[should_panic(expected = "...")]` | 或使用 `catch_unwind` 进行细粒度控制 |
| `EXPECT_DEATH(expr, "msg")` | `#[should_panic(expected = "msg")]` | |
| `class Fixture : public ::testing::Test` | 构建器函数 + `Default` | 无需继承 |
| Google Mock `MOCK_METHOD` | Trait + 测试实现 | 更显式，无宏魔法 |
| `INSTANTIATE_TEST_SUITE_P`（参数化） | `proptest!` 或宏生成的测试 | |
| `SetUp()` / `TearDown()` | 通过 `Drop` 实现 RAII — 清理是自动的 | 变量在测试结束时 drop |
| 单独的测试二进制文件 + CMake | `cargo test` — 零配置 | |
| `ctest --output-on-failure` | `cargo test -- --nocapture` | |

----

### 集成测试：`tests/` 目录

单元测试驻留在代码旁边的 `#[cfg(test)]` 模块中。**集成测试** 驻留在 crate 根目录的单独 `tests/` 目录中，测试您的库作为外部使用者会如何使用：

```
my_crate/
├── src/
│   └── lib.rs          # 您的库代码
├── tests/
│   ├── smoke.rs        # 每个 .rs 文件是一个单独的测试二进制文件
│   ├── regression.rs
│   └── common/
│       └── mod.rs      # 共享测试辅助（不是测试本身）
└── Cargo.toml
```

```rust
// tests/smoke.rs — 像外部用户一样测试您的 crate
use my_crate::DiagEngine;  # 只能访问公共 API

#[test]
fn engine_starts_successfully() {
    let engine = DiagEngine::new("test_config.json");
    assert!(engine.is_ok());
}

#[test]
fn engine_rejects_invalid_config() {
    let engine = DiagEngine::new("nonexistent.json");
    assert!(engine.is_err());
}
```

```rust
// tests/common/mod.rs — 共享辅助，不是测试二进制文件
pub fn setup_test_environment() -> tempfile::TempDir {
    let dir = tempfile::tempdir().unwrap();
    std::fs::write(dir.path().join("config.json"), r#"{"log_level": "debug"}"#).unwrap();
    dir
}
```

```rust
// tests/regression.rs — 可以使用共享辅助
mod common;

#[test]
fn regression_issue_42() {
    let env = common::setup_test_environment();
    let engine = my_crate::DiagEngine::new(
        env.path().join("config.json").to_str().unwrap()
    );
    assert!(engine.is_ok());
}
```

**运行集成测试：**
```bash
cargo test                          # 运行单元和集成测试
cargo test --test smoke             # 仅运行 tests/smoke.rs
cargo test --test regression        # 仅运行 tests/regression.rs
cargo test --lib                    # 仅运行单元测试（跳过集成）
```

> **与单元测试的关键区别**：集成测试无法访问私有函数或 `pub(crate)` 项。这迫使您验证您的公共 API 是否足够 — 一个有价值的设计信号。用 C++ 的术语来说，就像只测试公共头文件，没有 `friend` 访问权限。

----