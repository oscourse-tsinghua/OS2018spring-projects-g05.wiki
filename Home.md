## 写龙芯开发板Flash的参考方法

1. 安装ExtraPuTTy。ExtraPuTTy相当于一个PuTTy的插件，需要在电脑里已有PuTTy的情况下使用。安装后ExtraPuTTy如果找不到PuTTy，需要手动选择路径。不建议使用官方建议的ECOM串口助手，因为可能有病毒；
2. 用Vivado将`lab_environment_v1.00\flash_programmer\programmer_by_uart\programmer_by_uart.bit`烧入FPGA；
3. 打开ExtraPuTTy，波特率设为230400，并**将Serial选项中的Flow Control设为XON/XOFF**；
4. 按reset，然后在串口中键入"x"，最后在上方菜单中选择 File Transfer -> Xmodem 进行传输。

## Linux相关

**以下是编译Linux的理想情况（最终目标）。关于目前在开发板上运行Linux的办法，请先读完这部分，然后读下面“在开发板上运行Linux”一节**

### 下载Linux v4.15 

```sh
git clone git@github.com:torvalds/linux.git
git reset --hard v4.15
```

### 编译

```sh
# 可用 ARCH=mips make help 查看编译选项（此处不要忘记ARCH，否则看到的是不一样的帮助）
ARCH=mips make malta_defconfig # 因为qemu仿真的是malta
ARCH=mips make config # 或 ARCH=mips make nconfig 等
# 修改如下选项：
# Cross-compiler tool prefix (CROSS_COMPILE) [mipsel-linux-gnu-]
ARCH=mips make all
```

若需要编译成U-Boot镜像，使用`ARCH=mips make uImage`，镜像会生成于`arch/mips/boot`。

### 编译用户态程序BusyBox

到[BusyBox网站](http://www.busybox.net/)下载BusyBox 1.28.2，编译：

```sh
make defconfig
make menuconfig
# 选以下两个选项
# 1. Busybox Settings -> Build Options -> Build BusyBox as a static binary
# 2. 交叉编译器名字
make
```

然后生成文件系统镜像

```sh
dd if=/dev/zero of=rootfs.img bs=4096 count=1024
mkfs.ext3 rootfs.img
mkdir _install
sudo mount -o loop rootfs.img _install # 注意：mount 之后 _install 所有者会变成 root
sudo make install # make install 实则是把文件复制到_install文件夹中
sudo umount _install
```

### 运行

```sh
qemu-system-mipsel -kernel vmlinux -serial mon:stdio -nographic -append "console=ttyS0 root=/dev/sda init=/bin/sh" path/to/rootfs.img
```

若需要调试，首先安装`gdb-multiarch`，然后

```sh
qemu-system-mipsel -kernel vmlinux -serial mon:stdio -nographic -append "console=ttyS0 root=/dev/sda init=/bin/sh" path/to/rootfs.img -s -S
# 打开另一个终端
gdb-multiarch vmlinux
(gdb) set arch mips
(gdb) target remote :1234
# 可以使用 layout asm 或者 layout regs 方便调试（使用layout后需要focus CMD将焦点重新置于命令窗口）
```

### 在开发板上运行Linux

1. 目前先使用[这个Linux](https://git.net9.org/shanker/linux-naivemips)；

2. 编辑`arch/mips/boot/dts/thinpad/naivemips-thinpad.dts`，更改串口中断号、总内存、时钟频率等，其中串口的时钟频率设为波特率*16；

3. 把`drivers/tty/serial/naivemips-uart.c`中的波特率都从115200改成9600，时钟改为9600*16；

4. `mkdir busybox/dev`（因为git不存空文件夹）

5. 默认配置选用`ARCH=mips make thinpad_defconfig`；

6. 执行`ARCH=mips make nconfig`更改设置：a.交叉编译器；b.改`Machine selection -> Machine type`为`Thinpad-NG`（对，不是`NSCSCC`，`Thinpad-NG`里用的是我们想要的串口驱动）；c.`Kernel type -> Timer frequency`改为`24MHz`（不然对于我们的龟速SoC太快）；

7. 执行`ARCH=mips make all`和`ARCH=mips make uImage`编译出U-boot使用的镜像；

8. 用U-boot来启动。如果想设置内核参数，**不要**使用`setenv bootargs`命令，此命令出于不明原因不起作用，请在`ARCH=mips make nconfig`中设Kernel hacking -> Built-in kernel command line。

### 附1：让Kernel panic报详细的错误信息

1. 编辑arch/mips/Kconfig，添加`select HAVE_DEBUG_BUGVERBOSE`；
2. 执行`ARCH=mips make nconfig`，会发现Kernel hacking里`DEBUG_BUGVERBOSE`变成y了。保存并重新编译即可。

### 附2：输出调试

使用`pr_notice`进行输出调试，用法与`printf`相同。（`printk`的用法不一样）

## U-Boot相关

适用于nCore的U-Boot已移动到[此repo](https://github.com/roastduck/u-boot-naivemips)，相关文档见[此Wiki](https://github.com/roastduck/u-boot-naivemips/wiki)。

## μCore相关

适用于nCore的μCore已移动到[此repo](https://github.com/roastduck/ucore-thumips)。

## μCore+相关

请使用[此repo](https://github.com/roastduck/ucore_plus)。

## 监控程序使用方法

### 编译监控程序

监控程序在[Neptunus](https://git.net9.org/wyl8899/Neptunus)项目的monitor文件夹下。

- 监控程序需要`mips-sde-elf`交叉编译器，与我们使用的`mipsel-linux-gnu`不同。不能直接将Makefile中的`mips-sde-elf`改为`mipsel-linux-gnu`，因为这会导致编译错误，并且除了Makefile，Term中也调用了交叉编译器。可以在[这里](https://sourcery.mentor.com/GNUToolchain/package12725/public/mips-sde-elf/mips-2014.05-24-mips-sde-elf-i686-pc-linux-gnu.tar.bz2)下载此交叉编译器。

- 这个交叉编译器是i686的，不能在64位系统上直接运行，需要在Linux上配置32位兼容。并且，Windows的Ubuntu子系统就算配了兼容也用不了（官方不支持），所以要用虚拟机。具体地，执行以下命令：

```
sudo dpkg --add-architecture i386
sudo apt-get update
sudo apt-get install libc6:i386 libncurses5:i386 libstdc++6:i386
sudo apt-get install gcc-multilib g++-multilib
```

- 把这个编译器的`bin/`目录加进`$PATH`。注意：不能直接把可执行文件赋值进系统`/usr/bin/`，因为它会使用相对路径。

- 执行`make ON_FPGA=y`。`ON_FPGA`一定要设，不然串口地址会错。还可以设`EN_TLB=y`来打开TLB，但是这个版本用到了`tlbr`和`tlbp`，我们没有实现，所以暂时跑不了。

- 执行`mips-sde-elf-objcopy -j .text -O binary flash.img flash.bin`，将`flash.bin`写入flash。

### 修改Term（终端）

监控程序在[Neptunus](https://git.net9.org/wyl8899/Neptunus)项目的term文件夹下。

- 执行`sudo -H pip install pyserial`安装Python2的串口模块

- 修改term.py的第172行，将波特率设成相应的值（目前是9600）

- 修改term.py的第187行，将`Main()`改为`Main(False)`，因为我们的板子不会打印欢迎信息

- Term也需要使用`mips-sde-elf`交叉编译器，但是上一节说的改`$PATH`的方法只能作用于shell，Term还是会找不到编译器。可以暂时修改第12行的`CCPREFIX`常量，将地址硬编码进去

### 运行

- 因为Term也需要使用`mips-sde-elf`交叉编译器，所以要在虚拟机里连接串口。在虚拟机的可移动设备选项，将Linux Foundation Thinpad使用权交给虚拟机

- 记得打开网页把串口模式设为直连而非CPLD

- 执行`ls /dev | grep /dev/ttyACM`找出你的串口叫什么序号

- 访问串口需要管理员权限，所以我们用sudo执行Term。具体地，执行`sudo -H ./term.py 上一步找出的串口名`

Term支持的命令与其repo上的略有不同，记录如下：

- `R`：查看所有通用寄存器的值

- `D`：查看某地址开始若干字节的内存。此命令会交互式地要求你输入地址（16进制不带0x字样，下同）和字节数（10进制，下同）

- `U`：与`D`相同，但长度单位改为字（32位）

- `A`：向某地址开始的连续内存写入数据或指令。首先此命令会交互式地要求你输入起始地址，然后会要求你输入每一个字（32位）的数据或指令，你既可以输入十六进制数，也可以输入汇编指令

- `G`：运行某地址开始的程序

注1：虽然其repo上说的命令格式像是命令名+参数在一行，但事实上参数是要交互式输入的。

注2：可能出现的问题：如果板子向Term发出了串口信息，但Term崩溃了，这个信息就会留在Linux的串口缓冲区里没人读，下次打开Term时读到的可能就是旧的值。解决方法可以是重启Linux，也可以手动写一个python程序，仿照他的方式把串口缓冲区读空。

## 功能测试情况
测例编号|是否实现|仿真通过|硬件通过
--------|--------|--------|---------
n1      |√       |√       |√ 
n2      |√       |√       |√ 
n3      |√       |√       |√ 
n4      |√       |√       |√ 
n5      |√       |√       |√ 
n6      |√       |√       |√ 
n7      |√       |√       |√ 
n8      |√       |√       |√ 
n9      |√       |√       |√ 
n10     |√       |√       |√ 
n11     |√       |√       |√
n12      |√       |√       |√
n13     |√       |√       |√ 
n14     |√       |√       |√ 
n15     |√       |√       |√ 
n16     |√       |√       |√ 
n17     |√       |√       |√ 
n18     |√       |√       |√ 
n19     |√       |√       |√ 
n20     |√       |√       |√ 
n21     |√       |√       |√ 
n22     |√       |√       |√ 
n23     |√       |√       |√ 
n24     |√       |√       |√ 
n25     |√       |√       |√ 
n26     |√       |√       |√ 
n27     |√       |√       |√ 
n28     |√       |√       |√ 
n29     |√       |√       |√ 
n30     |√       |√       |√ 
n31     |√       |√       |√ 
n32     |√       |√       |√ 
n33     |√       |√       |√ 
n34     |√       |√       |√ 
n35      |√       |√       |√
n36      |√       |√       |√
n37     |√       |√       |√
n38     |√       |√       |√
n39     |√       |√       |√
n40     |√       |√       |√
n41     |√       |√       |√
n42     |√       |√       |√
n43     |√       |√       |√
n44     |√       |√       |√
n45      |√       |√       |√
n46     |√       |√       |√
n47     |√       |√       |√ 
n48     |√       |√       |√ 
n49     |√       |√       |√
n50     |√       |√       |√
n51     |√       |√       |√ 
n52     |√       |√       |√ 
n53     |√       |√       |√
n54     |√       |√       |√ 
n55     |√       |√       |√
n56     |√       |√       |√
n57     |√       |√       |√
n58     |√       |√       |√
n59     |√       |√       |√
n60     |√       |√       |√
n61     |√       |√       |√
n62     |√       |√       |√
n63     |√       |√       |√ 
n64     |√       |√       |√
n65     |√       |√       |√ 
n66     |√       |√       |√
n67     |√       |√       |√
n68     |√       |√       |√
n69     |√       |√       |√
n70     |√       |√       |√
n71     |√       |√       |√
n72     |√       |√       |√
n73     |√       |√       |√
n74     |√       |√       |√
n75     |√       |√       |√
n76     |√       |√       |√
n77     |√       |√       |√
n78     |√       |√       |√
n79     |√       |√       |√
n80     |√       |√       |√ 
n81     |√       |√       |√ 
n82     |√       |√       |√ 
n83     |√       |√       |√ 
n84     |√       |√       |√ 
n85     |√       |√       |√ 
n86     |√       |√       |√
n87     |√       |√       |√
n88     |√       |√        |√ 
n89     |√       |√        |√ 
n90     |√       |√        |√ 
n91     |√       |√        |√ 
n92     |√       |√        |√ 
n93     |√       |√        |√ 