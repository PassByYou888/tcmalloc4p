# tcmalloc4p
tcmalloc for pascal (tcmalloc - google performance tools)

## 系统支持

- ARM Linux
- MIPS Linux
- IA32 Linux
- X64 Linux
- win32
- win64
- server2012
- server2016
- server2019
- ROS

## 编译器和IDE平台支持

- delphiXE10以上的版本
- fpc
- codetyphon


## 制作tcmalloc4p的导火索

- 顺手做的MM,过程和jemalloc差不多的东西,依赖项有点变化


### windows 预编译下列了动态库

- 32位系统使用 **libtcmalloc_minimal_ia32.dll**
- 64位系统使用 **libtcmalloc_minimal_x64.dll** 
- **提示：windows预编译库需要vcruntime依赖库(vs2022)**

### Linux 编译后才能用

- linux在没有对号版本的情况下,不要直接复制.so动态库,linux是开源操作系统,没有预编译项目就自己编译吧
- gperftools内置了面向开发者调试的程序,所以会引用一些三方库,不可以直接复制so,不要用jemalloc的方式装tcm
- 在工程引入tcmalloc4p.pas后,按下列方式编译gperftools即可使用
- iot系统已在树莓派4p测试通过
- ubuntu这类linux如果是裸系统需要提前部署一些东西，sudo apt-get install autoconf automake libtool
- debian系统可以直接编译安装

```batch
git clone https://github.com/gperftools/gperftools
cd gperftools
./autoconf
./configure
make -j4
sudo make install PREFIX=/usr/lib
```


### OSX and IOS 编译后才能用

- 如果使用IOS静态链接库,需要自己编译
- 如果使用OSX动态库,需要安装
- **我今天做项目时,macos坏掉了,所以osx我没有测试,你自己测试一下吧,有问题给我来消息**

```batch
$ git clone https://github.com/gperftools/gperftools
$ cd gperftools
$ ./autoconf
$ ./configure
$ make -j2
$ make install
```

# 更新说明

**2024-12** 全部动态库统一使用VS2022构建,依赖库同步更新

---

by.qq600585

2021-6

---

## 技术体系构成

按项目源码文件归类：

- 基础库体系（S01）

## 代码量统计

- 代码行（非空、非注释）：359 行
- 物理行：555 行
- 代码文件：6 个
- 语言构成：Pascal 270 行（75.2%）；C/C++ 89 行（24.8%）
- 统计口径：代码行为非空且非注释行，不统计二进制、窗体与工程描述文件。
