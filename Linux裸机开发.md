
## 第一章 I.MX6ULL 镜像文件

boot ROM 设备通电后执行的**第一段程序**，它负责初始化最底层的硬件，并引导操作系统或从外部介质加载代码，用户无法修改

### 可烧录镜像的6要素
**空偏移**
镜像最开头的保留区域。BootROM 不从 0x0 读头部，而是从 SD/eMMC 的 0x400（1024 字节）处开始读 IVT。这 1KB 空偏移给分区表、MBR 等留位置，BootROM 直接跳过，镜像有效头部从 0x400 起，前面为填充区域。
**芯片厂商设定**
不是镜像里的字段，而是 NXP 在 BootROM 中硬编码的规则，包括从哪个偏移读、IVT 格式、支持哪些启动设备、USB 下载协议等。它决定镜像必须按什么格式组织，是镜像头部格式的法律依据，写镜像时是在遵守它而不是把它写进镜像。
**IVT（Image Vector Table）**
位于 0x400，是 BootROM 读到的第一个结构，本质是一张指针表。关键字段有 Header（标记 0xD1、长度、版本）、Entry（用户程序 U-Boot 入口地址）、DCD 指针（DCD 在镜像中的位置）、Boot Data 指针（Boot Data 结构的位置）、Self 指针（IVT 自身地址）、CSF/CSFK（安全启动签名相关，普通启动为 0）。它不含逻辑，只告诉 BootROM：DCD 在哪、Boot Data 在哪、初始化完跳哪执行。
**Boot Data（启动数据）**
一个固定结构，核心字段为 Start（整个镜像要拷贝到 DDR 的目标地址）、Length（拷贝的总字节数）、Plugin（插件标志，一般 0）。BootROM 执行完 DCD 让 DDR 可用后，按 Boot Data 把镜像从存储设备搬到 DDR 的 Start，搬 Length 字节，再跳到 IVT 的 Entry 执行，它决定 U-Boot 被搬到内存哪里、搬多少。
**DCD（Device Configuration Data）**
一串寄存器写命令，格式为地址加值加延时的指令流。BootROM 在搬镜像前逐条执行，用于配置时钟（PLL、CCM，把 CPU/DDR 时钟设到目标频率）、DDR3/DDR3L 控制器（MMDC 时序、刷新、模式寄存器，让 DDR 可用）、IOMUX（必要引脚复用）以及其他关键外设（启动介质控制器基础配置）。没有 DCD 初始化 DDR，Boot Data 指定的加载地址就没有可用内存，U-Boot 跑不起来，它是让内存活过来的关键一步。
**bin 文件**
真正的用户程序二进制，i.MX6ULL 上通常就是 U-Boot（u-boot.bin 或 u-boot-dtb.bin）。放在头部之后，由 BootROM 按 Boot Data 搬到 DDR 并跳转执行，头部（IVT/Boot Data/DCD）是为它服务的包装，bin 才是真正干活的 Bootloader 代码

![image-20200704091452248.png](https://notes-1361987228.cos.ap-beijing.myqcloud.com/20261213113605632.png)

### 启动流程
**上电与启动模式选择**：芯片上电或复位后，CPU 从内部 0x0000 0000 执行固化 BootROM。BootROM 读 BOOT_MODE 引脚，决定从 SD/eMMC、NAND、NOR 或 USB 串行下载启动，确定去哪个设备找镜像。
**跳到固定偏移读 IVT**：选定设备后，BootROM 不从 0x0 读，而是跳到固定偏移处读 IVT。SD/eMMC 为 0x400，前面空偏移直接跳过。读到的第一个结构是 IVT，校验 Header 标记（0xD1）、长度和版本。
**解析 IVT 获取指针**：校验通过后取出 DCD 指针（DCD 位置）、Boot Data 指针（Boot Data 位置）、Entry（用户程序入口）、Self（IVT 自身地址）。此时知道 DCD 在哪、Boot Data 在哪、最终跳哪，但还没搬用户程序。
**执行 DCD 初始化硬件**：按 DCD 指针逐条执行寄存器写命令（地址+值+延时），配置时钟（PLL/CCM）、DDR3/DDR3L 控制器（MMDC 时序/刷新/模式寄存器）、IOMUX 和启动介质控制器。目的是让 DDR 变为可用内存。
**按 Boot Data 搬运镜像到 DDR**：DDR 可用后读 Boot Data，取 Start（拷贝到 DDR 的目标地址）、Length（总字节数）、Plugin 标志，把镜像从存储设备搬到 DDR 的 Start，搬 Length 字节。
**跳转 Entry 执行 bin**：搬运完成后跳到 IVT 的 Entry 执行，即搬进 DDR 的 bin 文件（通常 U-Boot）。BootROM 任务结束，控制权交给 U-Boot。

### ARM-V7

#### 运行模式
- **USR 用户模式**：Linux 用户进程运行于此，资源访问受限，不能直接改模式
- **SYS 系统模式**：Linux 内核运行于此，特权模式但共用用户寄存器组，资源自由访问
- **IRQ 一般中断模式**：硬件产生中断信号时进入
- **FIQ 快速中断模式**：时间紧急的中断，高速信号传输、采集，优先级更高且有独立寄存器
- **SVC 管理模式**：复位后默认模式，系统初始化、软中断（系统调用）进入
- **ABT 数据访问终止模式**：非法访问地址或寄存器、段错误时进入
- **UND 未定义指令模式**：程序跑飞、指令被篡改、执行未定义指令时进入
- **Monitor**：用于用户安全扩展（TrustZone）
- **Hyp**：用于虚拟化扩展
分类：USR 为用户模式；SYS、IRQ、FIQ、SVC、ABT、UND 为特权模式；IRQ、FIQ、SVC、ABT、UND 为异常模式。
#### 通用寄存器 r0–r15
- **r0–r3**：传递函数参数、暂存数据，调用者保存
- **r4–r11**：保存被调函数局部变量、暂存数据，被调用者保存
- **r12**：记录函数调用过程中上一次 sp 指针的值
- **r13 (sp)**：函数堆栈寄存器，指向当前栈顶
- **r14 (lr)**：记录函数返回地址
- **r15 (pc)**：程序计数器，指向下一条要执行的指令
注意：FIQ 模式下 r8–r12 有独立备份寄存器，异常切换时不破坏原模式的值。
#### 程序状态寄存器
- **cpsr**：当前程序状态寄存器，包含运算标志位（N/Z/C/V）、中断禁止位（I/F）、当前运行模式标志位及控制位（如 Thumb 状态位 T）
- **spsr**：备份程序状态寄存器，异常切换模式时硬件自动把切换前的 cpsr 复制到新模式的 spsr，异常返回时恢复。每个异常模式有自己的 spsr，USR 和 SYS 没有
#### 系统寄存器 cp15
cp15 协处理器通过 MCR/MRC 指令访问，管理系统级功能：
- 缓存控制（I-Cache/D-Cache 使能、无效化）
- MMU 页表基址寄存器（TTBR）和转换表控制
- 域访问控制
- 中断向量基址
- 性能监控
Linux 内核启动早期需配置 cp15 开启 MMU 和缓存，是内核运行的关键底层设置。

## 第二章 c语言和sdk

**引入 SDK 头文件**：目的是解决寄存器地址难查难设置的问题。

从 NXP 官方 SDK中取两个文件：

- `devices/MCIMX6Y2/MCIMX6Y2.h`：记录芯片级外设寄存器结构体和c
- `devices/MCIMX6Y2/drivers/fsl_iomuxc.h`：记录引脚复用宏

关键修改：

- `MCIMX6Y2.h` 默认包含 `#include "core_ca7.h"` 和 `#include "system_MCIMX6Y2.h"`，裸机环境不需要，将这两行注释掉，避免依赖冲突和链接错误
- 裸机没有标准库的 `stdint.h`，需手动补类型和寄存器修饰宏：
  - `#define __O volatile`
  - `#define __IO volatile`
  - `#define __I volatile const`
  - `#define uint32_t unsigned int`
  - `#define uint16_t unsigned short`
  - `#define uint8_t unsigned char`

`__O/__IO/__I` 让编译器禁止优化硬件寄存器读写，定宽类型替代标准库类型。补完后两个头文件可在裸机 C 代码中正常使用。

**使用 C 语言**：目的是提高开发效率。裸机用 C 的关键是启动汇编先把 C 运行环境准备好：

- bss 段清零
- 设置栈指针 sp

准备好后再跳转 `main`。SDK 的引入不改变这个流程。

**bin 文件组成**：段是程序的基本组成元素。

- `.text` 段：代码文本
- `.rodata` 段：只读变量，如 `const` 修饰的变量
- `.data` 段：非零的全局变量、静态变量
- `.bss` 段：值为 0 的全局变量、静态变量
- `.comment` 段：存放注释

引入 SDK 头文件后 `.rodata` 可能增加一些常量数据，但整体布局逻辑不变。

**准备 C 语言环境**：C 程序运行前需要做好两件事。

- **bss 段清零**
- **设置栈指针 sp**

**bss 段清零的作用原因**：C 标准规定未初始化或显式初始化为 0 的全局/静态变量，初值必须是 0，编译器把这类变量放进 .bss 段。.bss 段在 bin 文件里不占空间，只记录从哪到哪、多大，因为存一堆 0 太浪费存储，bin 文件里 .bss 区域没有实际数据。但程序运行时这些变量在 DDR 里占着地址，而 DDR 上电后内容是随机的，如果不手动清零，未初始化变量读出来可能是任意垃圾值，程序逻辑就错了。所以启动汇编要按链接脚本导出的 __bss_start 到 __bss_end，把这段地址全部写 0，这样 C 代码里所有未初始化变量才真正是 0。


**为什么裸机开发需要这个**：裸机意味着没有任何现成的软件环境，芯片上电后除了 BootROM 搬进来的程序什么都没有。

SDK 不提供这部分的裸机实现，注释掉 `system_MCIMX6Y2.h` 后就用不到 SDK 的系统初始化。

**裸机程序控制外设**：特点是读数据手册、设寄存器值。

- 找出外设有哪些相关寄存器
- 找出这些寄存器如何设置

引入 SDK 后控制方式从手写寄存器地址变为用 SDK 宏操作，例如配置引脚复用直接在 `fsl_iomuxc.h` 里搜引脚名对应的宏，但读手册确认寄存器含义的步骤仍需保留，SDK 只省去地址查表。

**链接脚本引入**：目的是指定链接地址、起始代码在 `.text` 段的位置以及其他段的位置
基本结构：

```ld
SECTIONS
{
    . = xxx;        /* 链接起始地址 */
    .段名
    {
        xxx
        *(.段名)
    }
    ...
}
```
