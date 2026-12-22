# tcmalloc4p

> **开发理念：以人类为中心，借助 AI 的力量。** 老张的所有项目都坚持这一原则：离开 AI 之后，人类仍然可以胜任并接手现有的开发。例如，你现在使用一个仓库的代码继续开发，可以完全脱离 AI，依靠源码、文档和常规工程流程独立完成；AI 只是加速开发的力量，不是接手项目的门槛。
tcmalloc for pascal (tcmalloc - google performance tools)

---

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

---

## 编译器和IDE平台支持

- delphiXE10以上的版本
- fpc
- codetyphon

---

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

## 项目依赖关系

- 本仓库为独立项目，未声明对其他同系列仓库的强制依赖；构建与运行所需的工具链、第三方组件与模型等条件见上文对应章节。

---

## 技术体系构成

按项目源码文件归类：

- 基础库体系（S01）

---

## 代码量统计

- 代码行（非空、非注释）：359 行
- 物理行：555 行
- 代码文件：6 个
- 语言构成：Pascal 270 行（75.2%）；C/C++ 89 行（24.8%）
- 统计口径：代码行为非空且非注释行，不统计二进制、窗体与工程描述文件。

---

## AI 重生成成本假设估算

> 说明：本仓库代码不一定是全部由 AI 生成，很多可能由人工编写；以下仅为“如果本项目全部代码由 AI 从零重新生成”的假设性估算，不代表实际发生费用。价格按 2026 年 12 月 API 标价（1 美元 ≈ 7.1 元人民币）；假设白天工作（不使用 DeepSeek 夜间空闲折扣），按统计学估算，平均每个项目会失败 3 次以上；这里按 3 次失败保守计算（1 次成功 + 3 次失败重试，共 4 次尝试），每轮尝试按源码 token 的输入 5 倍、输出 2 倍计算，不含缓存与 Batch 折扣。
>
> 所有项目都不是凭空造出来的，而是在反反复复的失败、跌倒与重试中不断尝试做出来的，这也是 AI 智能体开发项目的常态。在智能体与 AI 时代普及之前，作者经常推翻自己的设计与架构；每一次推翻都是一次进步，每一次推翻也都是从头再来。大家可以从 ZServer4D，以及从 ZNet 到 ZNetV2 等项目的演进中看到这种蛛丝马迹。

- 源码规模：约 4,759 tokens（按 3.34 字符/token 抽样换算）
- 假设 token 消耗：输入约 95,180 tokens、输出约 38,072 tokens
- DeepSeek（deepseek-v4-pro 白天价）：约 ¥1.88（$0.27）
- Claude（Claude Sonnet 5.5/5.6）：约 ¥4.05（$0.57）
- GPT（GPT-6.2 Sol）：约 ¥4.05（$0.57）

---

## 关于作者

**老张（QQ: 600585）** — 独立开发者（PassByYou888），长期维护 Z 系开源项目。项目与反馈：<https://github.com/PassByYou888>。
