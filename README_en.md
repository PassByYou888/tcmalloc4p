# tcmalloc4p

> **Z-series open-source navigation**: this project is part of the Z-series open-source ecosystem. Project entry [zpascal.net](https://zpascal.net/) · Capability and download overview [zpascal.net](https://zpascal.net/) · Desktop workbench [Z-Studio](https://zpascal.net/zstudio.html) · GitHub [@PassByYou888](https://github.com/PassByYou888) · Feedback [Issues](https://github.com/PassByYou888/tcmalloc4p/issues)

> Chinese version: [README.md](README.md) | English version: [README_en.md](README_en.md)

> **Development philosophy: human-centered, AI-assisted.** All of Lao Zhang's projects follow this principle: without AI, people can still competently take over and continue the existing development. For example, you can take a repository's code and carry on development completely independently of AI, relying on the source code, documentation and standard engineering workflows; AI is a force that accelerates development, not a barrier to taking over a project.

tcmalloc for Pascal (tcmalloc — Google Performance Tools)

---

## Supported systems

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

## Supported compilers and IDEs

- Delphi XE10 and later
- FPC
- CodeTyphon

---

## Why tcmalloc4p was made

- It is a memory-manager (MM) built on the side, much like the jemalloc work, with slightly different dependencies.

### Windows: the following DLLs are prebuilt

- 32-bit systems use **libtcmalloc_minimal_ia32.dll**
- 64-bit systems use **libtcmalloc_minimal_x64.dll**
- **Note: the Windows prebuilt libraries require the vcruntime runtime (VS2022).**

### Linux: build it yourself before use

- On Linux, do not copy a `.so` directly without a matching build; Linux is an open-source OS, so if there is no prebuilt binary, compile it yourself.
- gperftools ships developer debugging programs that reference some third-party libraries, so the `.so` cannot simply be copied — do not install tcmalloc the jemalloc way.
- After adding `tcmalloc4p.pas` to your project, build gperftools as follows and you can use it.
- The IoT build has been tested on Raspberry Pi 4.
- On a bare Ubuntu-like system, install the prerequisites first: `sudo apt-get install autoconf automake libtool`
- Debian can build and install directly.

```batch
git clone https://github.com/gperftools/gperftools
cd gperftools
./autoconf
./configure
make -j4
sudo make install PREFIX=/usr/lib
```

### OSX and IOS: build or install before use

- For an iOS static library you need to build it yourself.
- For an OSX dynamic library you need to install it.
- **My macOS broke while I was working on a project today, so OSX is untested; please test it yourself and message me if anything goes wrong.**

```batch
$ git clone https://github.com/gperftools/gperftools
$ cd gperftools
$ ./autoconf
$ ./configure
$ make -j2
$ make install
```

# Update notes

**2024-12** All DLLs are now built with VS2022 uniformly, and the dependency libraries have been updated accordingly.

---

by.qq600585

2021-6

---

## Project dependencies

- This repository is a standalone project and declares no mandatory dependency on other repositories in the family; toolchains, third-party components, models and other requirements for building and running are described in the appropriate sections above.

---

## Technology Systems

Classified by source files:

- Foundation library (S01)

---

## Code Statistics

- Code lines (non-empty, non-comment): 359
- Physical lines: 555
- Code files: 6
- Language breakdown: Pascal 270 (75.2%); C/C++ 89 (24.8%)
- Counting rules: code lines are non-empty, non-comment lines; binaries and form/project descriptor files are excluded.

---

## Hypothetical AI Regeneration Cost Estimate

> Note: This repository was not necessarily written entirely by AI; much of the code may be human-written. The figures below are only a hypothetical budget for regenerating the entire codebase with AI from scratch, not actual expenses. Based on December 2026 API list prices (1 USD ≈ 7.1 CNY), assuming daytime work (no DeepSeek off-peak discount) and, based on statistical estimates, an average of 3 or more failed attempts per project; here we conservatively assume 3 failures (1 success + 3 failed retries = 4 attempts in total), with 5x source tokens for input and 2x for output per attempt, excluding caching and Batch discounts.
>
> No project is conjured out of thin air: every project is built through repeated failures, setbacks, and retries, which is the normal way an AI agent develops software. Before agents and the AI era became mainstream, the author also frequently overturned his own designs and architectures; each overturn was a step forward, and each overturn meant starting over from scratch. Traces of this evolution can be seen in projects such as ZServer4D and in the path from ZNet to ZNetV2.

- Source size: about 4,759 tokens (estimated at 3.34 characters/token)
- Estimated token consumption: about 95,180 input tokens, about 38,072 output tokens
- DeepSeek (deepseek-v4-pro daytime): about ¥1.88（$0.27）
- Claude (Claude Sonnet 5.5/5.6): about ¥4.05（$0.57）
- GPT (GPT-6.2 Sol): about ¥4.05（$0.57）

---

## Licensing and legal risk self-assessment checklist

> This checklist is an engineering self-assessment. It is not legal advice and does not warrant clean title; read the root `LICENSE`, `THIRD_PARTY_NOTICES.md` and `LICENSES/` before use or distribution.

- **Root license**: MIT (see the root `LICENSE`); third-party components (if any) retain their own licenses.
- **Source redistribution**: keep the root `LICENSE`, copyright notices, source-file headers and third-party license notices; when modifying third-party files, keep the original notices and state the changes.
- **Binary and model distribution**: ship this repository's license and third-party notices with the package; if Release assets contain third-party libraries or models, attach their full license texts and attribution as required upstream.
- **Commercial / closed-source distribution**: you may use the original parts after retaining the copyright and license notices; if GPL/LGPL/proprietary third-party files are included, check their obligations item by item and replace them or obtain a license first.
- **Patents and standards**: where codecs, algorithms, models or industry standards are involved, the repository license grants no patent license; perform your own FTO / patent assessment before commercial distribution.
- **No warranty**: the software is provided "as is", without warranties of merchantability, fitness for a particular purpose or non-infringement; use at your own risk.
- **Conclusion**: if you cannot accept any residual risk above, replace the relevant components, obtain a license, or stop using or distributing the project.

## About the author

**Lao Zhang (QQ: 600585)** — independent developer (PassByYou888), long-time maintainer of the Z-series open-source projects. Projects and feedback: <https://github.com/PassByYou888>.
