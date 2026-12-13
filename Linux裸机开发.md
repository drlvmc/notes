
## 第一章 I.MX6ULL 镜像文件

boot ROM 设备通电后执行的**第一段程序**，它负责初始化最底层的硬件，并引导操作系统或从外部介质加载代码，用户无法修改

![image-20200704091452248.png](https://notes-1361987228.cos.ap-beijing.myqcloud.com/20261213113605632.png)


- 空偏移
  
- 芯片厂商设定
  
- Image vector table，简称IVT

  - 关键数据位置

- Boot data，启动数据

  - 镜像加载地址、大小

- Device configuration data，简称DCD

  - 关键外设的寄存器配置信息（时钟、DDR3相关）

- bin文件




