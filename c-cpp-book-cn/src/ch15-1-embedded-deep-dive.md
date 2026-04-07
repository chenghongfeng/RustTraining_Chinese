## MMIO 和易失性寄存器访问

> **您将学到：** 嵌入式 Rust 中类型安全的硬件寄存器访问 — 易失性 MMIO 模式、寄存器抽象 crate，以及 Rust 类型系统如何编码 C 的 `volatile` 关键字无法编码的寄存器权限。

在 C 固件中，您通过指向特定内存地址的 `volatile` 指针访问硬件寄存器。Rust 有等效机制 — 但具有类型安全性。

### C volatile vs Rust volatile

```c
// C — 典型的 MMIO 寄存器访问
#define GPIO_BASE     0x40020000
#define GPIO_MODER    (*(volatile uint32_t*)(GPIO_BASE + 0x00))
#define GPIO_ODR      (*(volatile uint32_t*)(GPIO_BASE + 0x14))

void toggle_led(void) {
    GPIO_ODR ^= (1 << 5);  // 切换引脚 5
}
```

```rust
// Rust — 原始易失性（低级，很少直接使用）
use core::ptr;

const GPIO_BASE: usize = 0x4002_0000;
const GPIO_ODR: *mut u32 = (GPIO_BASE + 0x14) as *mut u32;

/// # Safety
/// 调用者必须确保 GPIO_BASE 是有效的映射外设地址。
unsafe fn toggle_led() {
    // SAFETY：GPIO_ODR 是一个有效的内存映射寄存器地址。
    let current = unsafe { ptr::read_volatile(GPIO_ODR) };
    unsafe { ptr::write_volatile(GPIO_ODR, current ^ (1 << 5)) };
}
```

### svd2rust — 类型安全的寄存器访问（Rust 方式）

实际上，您**永远不会**编写原始易失性指针。相反，`svd2rust` 从芯片的 SVD 文件（与 IDE 调试视图使用的相同 XML 文件）生成一个**外设访问 Crate (PAC)**：

```rust
// 生成的 PAC 代码（您不写这个 — svd2rust 生成）
// PAC 使无效的寄存器访问成为编译错误

// 使用 PAC：
use stm32f4::stm32f401;  // 您的芯片的 PAC crate

fn configure_gpio(dp: stm32f401::Peripherals) {
    // 启用 GPIOA 时钟 — 类型安全，无幻数
    dp.RCC.ahb1enr.modify(|_, w| w.gpioaen().enabled());

    // 设置引脚 5 为输出 — 不能意外写入只读字段
    dp.GPIOA.moder.modify(|_, w| w.moder5().output());

    // 切换引脚 5 — 类型检查的字段访问
    dp.GPIOA.odr.modify(|r, w| {
        // SAFETY：在有效寄存器字段中切换单个位。
        unsafe { w.bits(r.bits() ^ (1 << 5)) }
    });
}
```

| C 寄存器访问 | Rust PAC 等价物 |
|-------------------|---------------------|
| `#define REG (*(volatile uint32_t*)ADDR)` | `svd2rust` 生成的 PAC crate |
| `REG |= BITMASK;` | `periph.reg.modify(\|_, w\| w.field().variant())` |
| `value = REG;` | `let val = periph.reg.read().field().bits()` |
| 错误的寄存器字段 → 静默 UB | 编译错误 — 字段不存在 |
| 错误的寄存器宽度 → 静默 UB | 类型检查 — u8 vs u16 vs u32 |

## 中断处理和关键 section

C 固件使用 `__disable_irq()` / `__enable_irq()` 和具有 `void` 签名的 ISR 函数。Rust 提供类型安全的等价物。

### C vs Rust 中断模式

```c
// C — 传统中断处理程序
volatile uint32_t tick_count = 0;

void SysTick_Handler(void) {   // 命名约定很关键 — 错误 → HardFault
    tick_count++;
}

uint32_t get_ticks(void) {
    __disable_irq();
    uint32_t t = tick_count;   // 在关键 section 内读取
    __enable_irq();
    return t;
}
```

```rust
// Rust — 使用 cortex-m 和关键 section
use core::cell::Cell;
use cortex_m::interrupt::{self, Mutex};

// 受关键 section Mutex 保护的共享状态
static TICK_COUNT: Mutex<Cell<u32>> = Mutex::new(Cell::new(0));

#[cortex_m_rt::exception]     // 属性确保正确的向量表放置
fn SysTick() {                // 如果名称与有效异常不匹配则编译错误
    interrupt::free(|cs| {    // cs = 关键 section token（IRQ 禁用的证明）
        let count = TICK_COUNT.borrow(cs).get();
        TICK_COUNT.borrow(cs).set(count + 1);
    });
}

fn get_ticks() -> u32 {
    interrupt::free(|cs| TICK_COUNT.borrow(cs).get())
}
```

### RTIC — 实时中断驱动并发

对于具有多个中断优先级的复杂固件，RTIC（前身为 RTFM）提供**编译时任务调度，零开销**：

```rust
#[rtic::app(device = stm32f4xx_hal::pac, dispatchers = [USART1])]
mod app {
    use stm32f4xx_hal::prelude::*;

    #[shared]
    struct Shared {
        temperature: f32,   // 任务间共享 — RTIC 管理锁定
    }

    #[local]
    struct Local {
        led: stm32f4xx_hal::gpio::Pin<'A', 5, stm32f4xx_hal::gpio::Output>,
    }

    #[init]
    fn init(cx: init::Context) -> (Shared, Local) {
        let dp = cx.device;
        let gpioa = dp.GPIOA.split();
        let led = gpioa.pa5.into_push_pull_output();
        (Shared { temperature: 25.0 }, Local { led })
    }

    // 硬件任务：在 SysTick 中断上运行
    #[task(binds = SysTick, shared = [temperature], local = [led])]
    fn tick(mut cx: tick::Context) {
        cx.local.led.toggle();
        cx.shared.temperature.lock(|temp| {
            // RTIC 在这里保证独占访问 — 无需手动锁定
            *temp += 0.1;
        });
    }
}
```

**为什么 RTIC 对 C 固件开发者很重要：**
- `#[shared]` 注解替换手动 mutex 管理
- 基于优先级的抢占在编译时配置 — 无运行时开销
- 框架在编译时证明无死锁
- ISR 命名错误是编译错误，不是运行时 HardFault

## Panic 处理程序策略

在 C 中，当固件中出现问题时，您通常会复位或闪烁 LED。Rust 的 panic 处理程序给您结构化控制：

```rust
// 策略 1：停止（用于调试 — 附加调试器，检查状态）
use panic_halt as _;  // panic 时无限循环

// 策略 2：复位 MCU
use panic_reset as _;  // 触发系统复位

// 策略 3：通过 probe 日志（开发）
use panic_probe as _;  // 通过调试探针发送 panic 信息（使用 defmt）

// 策略 4：通过 defmt 日志然后停止
use defmt_panic as _;  // 通过 ITM/RTT 发送丰富的 panic 消息

// 策略 5：自定义处理程序（生产固件）
use core::panic::PanicInfo;

#[panic_handler]
fn panic(info: &PanicInfo) -> ! {
    // 1. 禁用中断以防止进一步损坏
    cortex_m::interrupt::disable();

    // 2. 将 panic 信息写入保留的 RAM 区域（复位后存活）
    // SAFETY：PANIC_LOG 是链接器脚本中定义的保留内存区域。
    unsafe {
        let log = 0x2000_0000 as *mut [u8; 256];
        // 写入截断的 panic 消息
        use core::fmt::Write;
        let mut writer = FixedWriter::new(&mut *log);
        let _ = write!(writer, "{}", info);
    }

    // 3. 触发看门狗复位（或闪烁错误 LED）
    loop {
        cortex_m::asm::wfi();  // 等待中断（停止时低功耗）
    }
}
```

## 链接器脚本和内存布局

C 固件开发者编写链接器脚本定义 FLASH/RAM 区域。Rust 嵌入式通过 `memory.x` 使用相同概念：

```ld
/* memory.x — 放在 crate 根目录，被 cortex-m-rt 使用 */
MEMORY
{
  /* 根据您的 MCU 调整 — 这些是 STM32F401 值 */
  FLASH : ORIGIN = 0x08000000, LENGTH = 512K
  RAM   : ORIGIN = 0x20000000, LENGTH = 96K
}

/* 可选：为 panic 日志保留空间（见上面的 panic 处理程序）*/
_panic_log_start = ORIGIN(RAM);
_panic_log_size  = 256;
```

```toml
# .cargo/config.toml — 设置目标和链接器标志
[target.thumbv7em-none-eabihf]
runner = "probe-rs run --chip STM32F401RE"  # 通过调试探针 flash 并运行
rustflags = [
    "-C", "link-arg=-Tlink.x",              # cortex-m-rt 链接器脚本
]

[build]
target = "thumbv7em-none-eabihf"            # 带硬件 FPU 的 Cortex-M4F
```

| C 链接器脚本 | Rust 等价物 |
|-----------------|-----------------|
| `MEMORY { FLASH ..., RAM ... }` | crate 根目录的 `memory.x` |
| `__attribute__((section(".data")))` | `#[link_section = ".data"]` |
| Makefile 中的 `-T linker.ld` | `.cargo/config.toml` 中的 `-C link-arg=-Tlink.x` |
| `__bss_start__`, `__bss_end__` | `cortex-m-rt` 自动处理 |
| 启动汇编（`startup.s`） | `cortex-m-rt` `#[entry]` 宏 |

## 编写 `embedded-hal` 驱动程序

`embedded-hal` crate 为 SPI、I2C、GPIO、UART 等定义 trait。针对这些 trait 编写的驱动程序可以在**任何 MCU** 上工作 — 这是 Rust 嵌入式重用的杀手级功能。

### C vs Rust：温度传感器驱动程序

```c
// C — 紧密耦合到 STM32 HAL 的驱动程序
#include "stm32f4xx_hal.h"

float read_temperature(I2C_HandleTypeDef* hi2c, uint8_t addr) {
    uint8_t buf[2];
    HAL_I2C_Mem_Read(hi2c, addr << 1, 0x00, I2C_MEMADD_SIZE_8BIT,
                     buf, 2, HAL_MAX_DELAY);
    int16_t raw = ((int16_t)buf[0] << 4) | (buf[1] >> 4);
    return raw * 0.0625;
}
// 问题：这个驱动程序只适用于 STM32 HAL。移植到 Nordic = 重写。
```

```rust
// Rust — 可在任何实现 embedded-hal 的 MCU 上工作的驱动程序
use embedded_hal::i2c::I2c;

pub struct Tmp102<I2C> {
    i2c: I2C,
    address: u8,
}

impl<I2C: I2c> Tmp102<I2C> {
    pub fn new(i2c: I2C, address: u8) -> Self {
        Self { i2c, address }
    }

    pub fn read_temperature(&mut self) -> Result<f32, I2C::Error> {
        let mut buf = [0u8; 2];
        self.i2c.write_read(self.address, &[0x00], &mut buf)?;
        let raw = ((buf[0] as i16) << 4) | ((buf[1] as i16) >> 4);
        Ok(raw as f32 * 0.0625)
    }
}

// 可在 STM32、Nordic nRF、ESP32、RP2040 — 任何具有 embedded-hal I2C 实现的芯片上工作
```

```mermaid
graph TD
    subgraph "C 驱动程序架构"
        CD["温度驱动程序"]
        CD --> STM["STM32 HAL"]
        CD -.->|"移植 = 重写"| NRF["Nordic HAL"]
        CD -.->|"移植 = 重写"| ESP["ESP-IDF"]
    end

    subgraph "Rust embedded-hal 驱动程序架构"
        RD["Tmp102<Tmp102>"]
        RD --> HAL["embedded-hal traits"]
        HAL -.->|" STM32 实现"| STMH["STM32 HAL"]
        HAL -.->|" Nordic 实现"| NRFH["Nordic HAL"]
        HAL -.->|" ESP32 实现"| ESPH["ESP-IDF"]
    end
```