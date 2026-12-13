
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

### 烧录镜像

