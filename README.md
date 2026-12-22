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

---

## AI 重生成成本假设估算

> 说明：本仓库代码不一定是全部由 AI 生成，很多可能由人工编写；以下仅为“如果本项目全部代码由 AI 从零重新生成”的假设性估算，不代表实际发生费用。价格按 2026 年 12 月 API 标价（1 美元 ≈ 7.1 元人民币）；假设白天工作（不使用 DeepSeek 夜间空闲折扣），平均失败 1.5 次（1 次成功 + 1.5 次失败重试，共 2.5 次尝试），每轮尝试按源码 token 的输入 5 倍、输出 2 倍计算，不含缓存与 Batch 折扣。

- 源码规模：约 4,759 tokens（按 3.34 字符/token 抽样换算）
- 假设 token 消耗：输入约 59,488 tokens、输出约 23,795 tokens
- DeepSeek（deepseek-v4-pro 白天价）：约 ¥1.18（$0.17）
- Claude（Claude Sonnet 5.5/5.6）：约 ¥2.53（$0.36）
- GPT（GPT-6.2 Sol）：约 ¥2.53（$0.36）
