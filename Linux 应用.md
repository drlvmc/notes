
## 文件IO



### 1.打开关闭文件

```c
#include "stdio.h"

int main(){
    char* file_name = "testio.txt";
    FILE * ioFile = fopen(file_name,"r");
    if (ioFile == NULL)
    {
        printf("打开失败\r\n");
    }else {
        printf("成功打开\r\n");
    }
    int res =fclose(ioFile);
    if (res==0)
    {
        printf("成功关闭\r\n");
    }else if(res = EOF){
        printf("关闭失败\r\n");
    }
    return 0;
}

```


访问模式（modes）  
r：只读模式。文件存在则打开；文件不存在则报错。只能读。  
w：只写模式。文件存在则清空文件；文件不存在则创建新文件。只能写。  
a：只追加写模式。文件存在则在末尾追加写；文件不存在则创建新文件。只能写，追加到末尾。  
r+：读写模式。文件必须存在，不存在则报错。读写，写入是从头一个一个覆盖，不清空文件。  
w+：读写模式。文件存在则清空文件；文件不存在则创建新文件。读写。  
a+：读追加写模式。文件存在则在末尾追加写；文件不存在则创建新文件。读写，写入追加到末尾。

### 2.写入读取文件

写入读取前记得检查文件的打开模式
#### 写入文件

fput()写入字符，fputs写入字符串，fprintf()格式化写入

#### 读取文件

fget()读取字符，fgets读取字符串，fscanf()格式化读取

### 3.标准输入，输出，错误输出

### 4. 系统调用

#### open()打开文件

`open()` 是 Linux 系统底层的“裸接口”，属于POSIX 标准，无缓冲区，直接操作磁盘这是一个**文件描述符**（File Descriptor, 简称 fd);
`close()`
`write()`
`read()`
`exit()和_exit()`

写入操作后**文件偏移量**会移动到文件末尾，此时直接读取的话会读到空值可以使用lseek函数，设置偏移值到文件开头。

回到开头
lseek(fd, 0, SEEK_SET);
移动到末尾
lseek(fd, 0, SEEK_END);
获取当前值
off_t pos = lseek(fd, 0, SEEK_CUR);

### 5.文件描述符

```c
struct file {
    // ...省略部分...
    atomic_long_t f_count;                  // 引用计数，管理文件对象的生命周期
    struct mutex f_pos_lock;                // 保护文件位置的互斥锁
    loff_t f_pos;                           // 当前文件位置（读写位置）
    // ...省略部分...
    struct path f_path;                     // 记录文件路径
    struct inode *f_inode;                  // 指向与文件相关联的 inode 对象的指针，该对象用于维护文件元数据，如文件类型、访问权限等
    const struct file_operations *f_op;     // 指向文件操作函数表的指针，定义了文件支持的操作，如读、写、锁定等
    // ...省略部分...
    void *private_data;                     // 存储特定驱动或模块的私有数据
    // ...省略部分...
} __randomize_layout
  __attribute__((aligned(4)));
```
在Linux中，文件描述符0、1、2是有特殊含义的：
- 0是标准输入（stdin）的文件描述符
- 1 是标准输出（stdout））的文件描述符
- 2是标准错误（stderr）的文件描述符
## 进程

###  1.使用system函数生成子进程
system函数是标准库中执行shell指令的函数，可以使用man 3 system命令查看其声明

```c
#include <stdio.h>
#include <stdlib.h>
int main()
{
    /*
    根据传入的命令启动一个进程
    参数: 传入可执行的shell命令
    return: 成功返回0 不支持shell返回-1 失败返回非0
    */
    int result = system("ping -c 10 www.atguigu.com");
    if (result != 0)
    {
	   printf("无法执行命令");
        return 1;
    }
	 return 0;
}
```
