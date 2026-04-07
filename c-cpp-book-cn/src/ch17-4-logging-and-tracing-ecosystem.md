## 日志和追踪：syslog/printf → `log` + `tracing`

> **您将学到：** Rust 的双层日志架构（facade + backend）、`log` 和 `tracing` crate、带 span 的结构化日志，以及这如何替换 `printf`/`syslog` 调试。

C++ 诊断代码通常使用 `printf`、`syslog` 或自定义日志框架。Rust 有标准化的双层日志架构：**facade** crate（`log` 或 `tracing`）和**backend**（实际日志实现）。

### `log` facade — Rust 的通用日志 API

`log` crate 提供的宏镜像 syslog 严重性级别。库使用 `log` 宏；二进制文件选择 backend：

```rust
// Cargo.toml
// [dependencies]
// log = "0.4"
// env_logger = "0.11"    # 众多 backend 之一

use log::{info, warn, error, debug, trace};

fn check_sensor(id: u32, temp: f64) {
    trace!("Reading sensor {id}");           // 最细粒度
    debug!("Sensor {id} raw value: {temp}"); // 开发时详细信息

    if temp > 85.0 {
        warn!("Sensor {id} high temperature: {temp}°C");
    }
    if temp > 95.0 {
        error!("Sensor {id} CRITICAL: {temp}°C — initiating shutdown");
    }
    info!("Sensor {id} check complete");     // 正常运行
}

fn main() {
    // 初始化 backend — 通常在 main() 中执行一次
    env_logger::init();  // 由 RUST_LOG 环境变量控制

    check_sensor(0, 72.5);
    check_sensor(1, 91.0);
}
```

```bash
# 通过环境变量控制日志级别
RUST_LOG=debug cargo run          # 显示 debug 及以上
RUST_LOG=warn cargo run           # 仅显示 warn 和 error
RUST_LOG=my_crate=trace cargo run # 每模块过滤
RUST_LOG=my_crate::gpu=debug,warn cargo run  # 混合级别
```

### C++ 比较

| C++ | Rust（`log`） | 备注 |
|-----|-------------|-------|
| `printf("DEBUG: %s\n", msg)` | `debug!("{msg}")` | 格式在编译时检查 |
| `syslog(LOG_ERR, "...")` | `error!("...")` | Backend 决定输出到哪里 |
| `#ifdef DEBUG` 围绕日志调用 | `trace!` / `debug!` 在 max_level 时编译掉 | 禁用时零成本 |
| 自定义 `Logger::log(level, msg)` | `log::info!("...")` — 所有 crate 使用相同 API | 通用 facade，可交换 backend |
| 每文件日志详细程度 | `RUST_LOG=crate::module=level` | 基于环境，无需重新编译 |

### `tracing` crate — 带 span 的结构化日志

`tracing` 用**结构化字段**和 **span**（计时作用域）扩展了 `log`。这对于您想要跟踪上下文的诊断代码特别有用：

```rust
// Cargo.toml
// [dependencies]
// tracing = "0.1"
// tracing-subscriber = { version = "0.3", features = ["env-filter"] }

use tracing::{info, warn, error, instrument, info_span};

#[instrument(skip(data), fields(gpu_id = gpu_id, data_len = data.len()))]
fn run_gpu_test(gpu_id: u32, data: &[u8]) -> Result<(), String> {
    info!("Starting GPU test");

    let span = info_span!("ecc_check", gpu_id);
    let _guard = span.enter();  // 此作用域内的所有日志都包含 gpu_id

    if data.is_empty() {
        error!(gpu_id, "No test data provided");
        return Err("empty data".to_string());
    }

    // 结构化字段 — 机器可解析，不仅仅是字符串插值
    info!(
        gpu_id,
        temp_celsius = 72.5,
        ecc_errors = 0,
        "ECC check passed"
    );

    Ok(())
}

fn main() {
    // 初始化 tracing subscriber
    tracing_subscriber::fmt()
        .with_env_filter("debug")  // 或使用 RUST_LOG 环境变量
        .with_target(true)          // 显示模块路径
        .with_thread_ids(true)      // 显示线程 ID
        .init();

    let _ = run_gpu_test(0, &[1, 2, 3]);
}
```

`tracing-subscriber` 输出：
```rust
2026-02-15T10:30:00.123Z DEBUG ThreadId(01) run_gpu_test{gpu_id=0 data_len=3}: my_crate: Starting GPU test
2026-02-15T10:30:00.124Z  INFO ThreadId(01) run_gpu_test{gpu_id=0 data_len=3}:ecc_check{gpu_id=0}: my_crate: ECC check passed gpu_id=0 temp_celsius=72.5 ecc_errors=0
```

### `#[instrument]` — 自动 span 创建

`#[instrument]` 属性自动创建带有函数名及其参数的 span：

```rust
use tracing::instrument;

#[instrument]
fn parse_sel_record(record_id: u16, sensor_type: u8, data: &[u8]) -> Result<(), String> {
    // 此函数内的每个日志自动包含：
    // record_id、sensor_type 和 data（如果实现了 Debug）
    tracing::debug!("Parsing SEL record");
    Ok(())
}

// skip：从小值中排除大/敏感参数
// fields：添加计算字段
#[instrument(skip(raw_buffer), fields(buf_len = raw_buffer.len()))]
fn decode_ipmi_response(raw_buffer: &[u8]) -> Result<Vec<u8>, String> {
    tracing::trace!("Decoding {} bytes", raw_buffer.len());
    Ok(raw_buffer.to_vec())
}
```

### `log` vs `tracing` — 使用哪个

| 方面 | `log` | `tracing` |
|--------|-------|-----------|
| **复杂性** | 简单 — 5 个宏 | 更丰富 — span、字段、instrument |
| **结构化数据** | 仅字符串插值 | 键值字段：`info!(gpu_id = 0, "msg")` |
| **计时 / span** | 无 | 是 — `#[instrument]`、`span.enter()` |
| **异步支持** | 基础 | 一流 — span 跨 `.await` 传播 |
| **兼容性** | 通用 facade | 兼容 `log`（有 `log` 桥接） |
| **何时使用** | 简单应用、库 | 诊断工具、异步代码、可观测性 |

> **建议**：对于生产诊断风格项目使用 `tracing`（具有结构化输出的诊断工具）。对于您想要最少依赖的简单库使用 `log`。`tracing` 包含一个兼容层，因此使用 `log` 宏的库仍然可以使用 `tracing` subscriber 工作。

### Backend 选项

| Backend Crate | 输出 | 用例 |
|--------------|--------|----------|
| `env_logger` | stderr，带颜色 | 开发、简单 CLI 工具 |
| `tracing-subscriber` | stderr，格式化 | 使用 `tracing` 的生产环境 |
| `syslog` | 系统 syslog | Linux 系统服务 |
| `tracing-journald` | systemd journal | systemd 管理的服务 |
| `tracing-appender` | 轮转日志文件 | 长期运行的守护进程 |
| `tracing-opentelemetry` | OpenTelemetry collector | 分布式追踪 |

----