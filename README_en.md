# zSound — released under the GPL 3.0 open-source license

> **Z-series open-source navigation**: this project is part of the Z-series open-source ecosystem. Project entry [zpascal.net/capabilities.html?cat=media](https://zpascal.net/capabilities.html?cat=media) · Capability and download overview [zpascal.net](https://zpascal.net/) · Desktop workbench [Z-Studio](https://zpascal.net/zstudio.html) · GitHub [@PassByYou888](https://github.com/PassByYou888) · Feedback [Issues](https://github.com/PassByYou888/zSound/issues)

> Chinese version: [README.md](README.md) | English version: [README_en.md](README_en.md)

> **Development philosophy: human-centered, AI-assisted.** All of Lao Zhang's projects follow this principle: without AI, people can still competently take over and continue the existing development. For example, you can take a repository's code and carry on development completely independently of AI, relying on the source code, documentation and standard engineering workflows; AI is a force that accelerates development, not a barrier to taking over a project.

zSound is a cross-platform audio engine extracted from a game engine; it supports every desktop and mobile platform.

See the documentation for details: https://github.com/PassByYou888/zSound/tree/master/document

---

## Supported development platforms

- Delphi and IDE requirement: Delphi RAD Studio XE10.2.1 or later
- FPC compiler support: FPC 3.0.4 or later; see the bundled [IoT getting-started guide](https://github.com/PassByYou888/ZServer4D/blob/master/Documents/%E5%85%A5%E6%89%8BIOT%E7%9A%84%E5%AE%8C%E5%85%A8%E6%94%BB%E7%95%A5.pdf) for upgrading FPC to the latest GitHub build
- CodeTyphon 6.0 or later (preferably use Online to update to the latest Cross toolchain and related libraries)

---

## Supported CPU architectures, tested with Delphi 11 / Lazarus 3.2.0

- MIPS (fpc little endian), soft float, tests pass on QEMU
- Intel X86 (fpc-x86), soft float
- x86 (Delphi + FPC), hard float
- Intel X64 (fpc-x86_64), soft float
- x86-64 (Delphi + FPC), hard float
- ARM (fpc-arm32-eabi, soft float): ARMV3, ARMV4, ARMV4T, ARMV5, ARMV5T, ARMV5TE, ARMV5TEJ
- ARM (fpc-arm32-eabi, hard float): ARMV6, ARMV6K, ARMV6T2, ARMV6Z, ARMV6M, ARMV7, ARMV7A, ARMV7R, ARMV7M, ARMV7EM
- ARM (fpc-arm64-eabi, hard float): ARMV8, aarch64

# Changelog

### 2021-09-22

- Updated the foundation libraries; tell me if you hit a compile failure.

### 2020-03

- Kernel update
- ZDB data upgrade
- The BASS engine gained Android armv8 64-bit support

### 2018-05-21

- Fixed an exception reported when a zSound application closes
- Many foundation-library updates

### 2018-04-12

Fixed a memory out-of-bounds bug in the kernel: the symptom was a random "memory cannot be accessed" error that was hard to pin down with normal debugging; it was caused by an out-of-bounds memory access.

- create by.qq600585

---

## Project dependencies

- Toolchains, third-party components, models and other dependencies needed for building and running are described in the sections above.
- Related repositories and projects:[ZServer4D](https://github.com/PassByYou888/ZServer4D)。

---

## Technology Systems

Classified by source files:

- Audio codec and speech (S16)
- Foundation library (S01)

---

## Code Statistics

- Code lines (non-empty, non-comment): 107,642
- Physical lines: 128,650
- Code files: 84
- Language breakdown: Pascal 107,188 (99.6%); ASM 415 (0.4%); Shell/Bat/PS 39 (0.0%)
- Counting rules: code lines are non-empty, non-comment lines; binaries and form/project descriptor files are excluded.

---

## Hypothetical AI Regeneration Cost Estimate

> Note: This repository was not necessarily written entirely by AI; much of the code may be human-written. The figures below are only a hypothetical budget for regenerating the entire codebase with AI from scratch, not actual expenses. Based on December 2026 API list prices (1 USD ≈ 7.1 CNY), assuming daytime work (no DeepSeek off-peak discount) and, based on statistical estimates, an average of 3 or more failed attempts per project; here we conservatively assume 3 failures (1 success + 3 failed retries = 4 attempts in total), with 5x source tokens for input and 2x for output per attempt, excluding caching and Batch discounts.
>
> No project is conjured out of thin air: every project is built through repeated failures, setbacks, and retries, which is the normal way an AI agent develops software. Before agents and the AI era became mainstream, the author also frequently overturned his own designs and architectures; each overturn was a step forward, and each overturn meant starting over from scratch. Traces of this evolution can be seen in projects such as ZServer4D and in the path from ZNet to ZNetV2.

- Source size: about 1,177,011 tokens (estimated at 3.34 characters/token)
- Estimated token consumption: about 23,540,220 input tokens, about 9,416,088 output tokens
- DeepSeek (deepseek-v4-pro daytime): about ¥466（$65.65）
- Claude (Claude Sonnet 5.5/5.6): about ¥1,003（$141）
- GPT (GPT-6.2 Sol): about ¥1,003（$141）

---

## Licensing and legal risk self-assessment checklist

> This checklist is an engineering self-assessment. It is not legal advice and does not warrant clean title; read the root `LICENSE`, `THIRD_PARTY_NOTICES.md` and `LICENSES/` before use or distribution.

- **Root license**: GPL-3.0 (see the root `LICENSE`); third-party components retain their own licenses, registered as far as possible in `THIRD_PARTY_NOTICES.md` and `LICENSES/`.
- **Source redistribution**: keep the root `LICENSE`, copyright notices, source-file headers and third-party license notices; when modifying third-party files, keep the original notices and state the changes.
- **Binary and model distribution**: ship this repository's license and third-party notices with the package; if Release assets contain third-party libraries or models, attach their full license texts and attribution as required upstream.
- **Commercial / closed-source distribution**: GPL code and its derivative works may not be relicensed as closed-source proprietary; you must provide the corresponding source code under the GPL and keep attribution. Check third-party compatibility item by item; if that is not done, replace the component or obtain a license.
- **Patents and standards**: where codecs, algorithms, models or industry standards are involved, the repository license grants no patent license; perform your own FTO / patent assessment before commercial distribution.
- **No warranty**: the software is provided "as is", without warranties of merchantability, fitness for a particular purpose or non-infringement; use at your own risk.
- **Conclusion**: if you cannot accept any residual risk above, replace the relevant components, obtain a license, or stop using or distributing the project.

## About the author

**Lao Zhang (QQ: 600585)** — independent developer (PassByYou888), long-time maintainer of the Z-series open-source projects. Projects and feedback: <https://github.com/PassByYou888>.
