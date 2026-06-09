# ESP32 存储类与属性参考

## C 存储类说明

### static
```c
// 文件作用域：仅在当前编译单元可见
static int internal_counter;
// 函数作用域：仅在当前文件内可调用
static void helper_function(void) {}
```
- 大幅减小符号表 (.symtab / .strtab)
- 允许链接器在 --gc-sections 时更积极优化
- 同一符号在多个 .c 中定义同名 static 不冲突

### const
```c
// 放入 .rodata (Flash)，不占 RAM
const uint8_t lut[256] = { ... };
// const + static 组合
static const int MAX_RETRY = 5;  // .rodata, 不导出符号
```
- const 变量自动放入 Flash (.rodata)，节省 RAM
- const 指针指向的字符数组也放入 Flash
- 注意：const 变量如果地址被取（&var），会增加 .rodata 中一个指针

### extern
```c
// .h 文件: 声明但不定义
extern int global_var;
// .c 文件: 唯一定义点
int global_var = 0;
```
- .h 中 `int foo;` 不加 extern → 每个包含的 .c 都定义一个 tentatively defined 符号
- 可能导致多个弱符号浪费链接时间
- -fno-common 模式下，这类重复定义直接报链接错误

### volatile
```c
// ISR 和 task 间共享的变量
volatile bool event_occurred;
// 硬件寄存器
volatile uint32_t * const reg = (uint32_t *)0x3FF44000;
```
- 阻止编译器优化掉对变量的读写
- 每次访问都从内存加载/写入（不缓存到寄存器）
- 过多 volatile 阻止优化：增加代码大小和访问延迟

### inline
```c
// 建议编译器内联
static inline int min(int a, int b) { return a < b ? a : b; }
```
- ≤20 字节且调用频繁的小函数适合内联
- 消除 call/return 开销和栈帧
- 过度 inline 导致 .text 膨胀
- ISR 中意外内联可能导致无法设断点、IRAM 膨胀

## ESP-IDF 属性宏

### IRAM_ATTR
```c
#include "esp_attr.h"
void IRAM_ATTR isr_handler(void *arg) { /* ISR 代码 */ }
```
- 作用：将函数放入 IRAM，避免 Flash cache miss
- 必须用于：所有中断服务函数 (ISR)
- 必须用于：Flash cache 禁用期间调用的函数
- 代价：IRAM 仅 ~128KB，用一点少一点
- ESP32: ISR 不在 IRAM → Flash cache miss → 中断延迟不可控

### DRAM_ATTR
```c
void DRAM_ATTR flash_write_critical(void) { }
```
- 罕见，仅用于 flash 编程/擦除期间
- Flash cache 被禁用时，Flash 中的代码不可执行

### RTC_DATA_ATTR / RTC_NOINIT_ATTR
```c
RTC_DATA_ATTR int wakeup_count;      // 深度睡眠保留，启动时初始化
RTC_NOINIT_ATTR int boot_count;       // 深度睡眠保留，热启动不清零
void RTC_IRAM_ATTR rtc_wake_handler(void) { }  // 深度睡眠唤醒代码
```
- RTC SLOW 仅 8KB，空间极度有限

### EXT_RAM_ATTR / SOC_EXTRAM_DATA_ATTR
```c
EXT_RAM_BSS_ATTR uint8_t large_buffer[1024*1024];  // PSRAM BSS
SOC_EXTRAM_DATA_ATTR int cached_data;              // PSRAM 数据段
```
- DMA 缓冲区绝不能放在 PSRAM（ESP32/S2 上 PSRAM 不可 DMA）
- ESP32-S3 通过 8 线 Octal PSRAM 可以 cache-coherent 访问

### __attribute__((used))
```c
static void __attribute__((used)) init_hook(void) { }
```
- 关键回调、初始化函数、中断向量需要此属性
- 无此属性 → 若无显式调用 → 被 gc-sections 丢弃 → 运行时 crash

## struct 对齐与填充

### 默认对齐规则
```c
struct __attribute__((packed)) {
    uint8_t a;   // offset 0
    uint32_t b;  // offset 1 而非 4
};
// packed 节省 ~3B，但 b 访问变慢（非对齐访问）
```

### 重排优化
```c
// Before: 12 字节 (填充 6 字节) → 浪费 50%
struct { uint8_t a; uint32_t b; uint8_t c; };
// After: 8 字节 (填充 2 字节)
struct { uint32_t b; uint8_t a; uint8_t c; };
```

## C++ 在 ESP-IDF 中的注意事项

### 异常与 RTTI
```cmake
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fno-exceptions -fno-rtti")
```
- exceptions 增加 Flash ~20-50KB
- RTTI 增加 Flash ~5-15KB

### 全局对象
```c++
MyClass obj;  // ❌ 构造函数运行在调度器启动前
```
- C++ 全局对象构造函数在 start_cpu0/main_task 中被调用
- 构造函数中调用 FreeRTOS API (xTaskCreate, vSemaphoreCreate...) → panic

## 常见错误模式

### .h 中定义变量
```c
// ❌ 错误：每个包含此 .h 的 .c 都定义一个副本
int shared_flag;
// ✅ 正确：extern 声明
extern int shared_flag;
```

### ISR 变量缺 volatile
```c
int irq_count;                    // ❌ ISR 中修改但无 volatile
volatile int irq_count;           // ✅
```

### 过度对齐
```c
__attribute__((aligned(4096))) int small_var;  // ❌ 浪费
int small_var;                                  // ✅
```
