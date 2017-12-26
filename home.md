## U-Boot相关

### U-Boot编译方法

1. 编辑`configs/mipsel-linux-gnu`配置：`CONFIG_BAUDRATE` 置为串口波特率（9600），`CONFIG_DEBUG_UART_CLOCK` 置为串口时钟频率（25000000）。目前以太网驱动中的内存映射地址已改成u-boot要求的地址，如果原来写了软件用了旧的地址，请记得更改。
2. 使用`mipsel-linux-gnu`工具链编译，如下

```
export CROSS_COMPILE=mipsel-linux-gnu-
make naivemips_thinpad_defconfig
make all
```

`u-boot`为产生的ELF文件。

### 使用TFTP boot μCore

以下介绍实验版与Windows笔记本电脑直连的方法，如果是其他情况，也可以参考下面的做法。

1. 将电脑与实验版用双绞线相连。现在大部分笔记本电脑的网卡可以自动识别直连线和交叉线，如果你的笔记本不能，你需要用一根交叉线。
2. 运行u-boot。有一些默认设置需要注意，这些设置在u-boot中称为环境变量，可以通过`printenv 环境变量名`命令查看，或通过`setenv 环境变量名 环境变量值`修改。这些设置包括：`ipaddr`表示实验板的IP地址，默认是192.168.1.60；`serverip`表示TFTP服务器的IP地址，默认是192.168.1.30，**请将笔记本电脑与实验板相连的网卡设为此IP，或将此环境变量设为笔记本电脑该网卡的IP**；`bootfile`表示需要被boot的镜像文件名，没有默认值，**需要手动设置**。
3. 下载并安装[Windows下的TFTP服务端](http://tftpd32.jounin.net/)，设置好你要用于文件共享的文件夹。
4. 编译μCore。将**专用于u-boot的镜像**`obj/ucore.ub`复制到共享文件夹下。**注意：为了编译`ucore.ub`，μCore的Makefile已做了修改，请使用更改后的版本。此外，编译此版本需要安装依赖`mkimage`，安装方法：`sudo apt-get install u-boot-tools`。**
5. 在u-boot中运行`tftpboot`，此命令会下载镜像，并将其加载到内存。
6. 在u-boot中运行`bootm`，进行boot。

### U-Boot需要的指令

- add
- addiu
- addu
- and
- andi
- b
- bal
- beq
- beqz
- bgez
- bgtz
- blez
- bltz
- bne
- bnez
- break
- cache
- div
- divu
- jalr
- jr
- lb
- lbu
- lh
- lhu
- li
- lui
- lw
- lwl
- lwr
- madd
- mfc0
- mfhi
- mflo
- move
- movn
- movz
- mtc0
- mul
- mult
- multu
- nop
- nor
- or
- ori
- sb
- sdbbp
- sh
- sll
- sllv
- slt
- slti
- sltiu
- sltu
- sra
- srav
- srl
- srlv
- sub
- subu
- sw
- sync
- wait
- xor
- xori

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