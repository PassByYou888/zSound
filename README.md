# zSound 遵循gpl3.0开源协议

zSound是从游戏引擎剥离而出的跨平台音频引擎，它支持所有桌面和手机平台

详见使用文档 https://github.com/PassByYou888/zSound/tree/master/document


## 开发平台支持

- Delphi及IDE要求：Delphi Rad studio XE10.2.1 or Last
- FPC编译器支持:FPC3.0.4 or last,可参看本项目随附的[IOT入手指南](https://github.com/PassByYou888/ZServer4D/blob/master/Documents/%E5%85%A5%E6%89%8BIOT%E7%9A%84%E5%AE%8C%E5%85%A8%E6%94%BB%E7%95%A5.pdf)将FPC升级至github最新的版本
- CodeTyphon 6.0 or last（尽量使用Online更新到最新的Cross工具链+相关库）

## CPU架构支持，test with Delphi 11/lazarus 3.2.0

- MIPS(fpc-little endian), soft float, test pass on QEMU 
- intel X86(fpc-x86), soft float
- x86 (Delphi + FPC), hard float
- intel X64(fpc-x86_64), soft float
- x86-64 (Delphi + FPC), hard float
- ARM(fpc-arm32-eabi,soft float):ARMV3,ARMV4,ARMV4T,ARMV5,ARMV5T,ARMV5TE,ARMV5TEJ
- ARM(fpc-arm32-eabi,hard float):ARMV6,ARMV6K,ARMV6T2,ARMV6Z,ARMV6M,ARMV7,ARMV7A,ARMV7R,ARMV7M,ARMV7EM
- ARM(fpc-arm64-eabi,hard float):ARMV8，aarch64


# 更新日志

### 2021-9-22

- 更新了基础库，如果发现不能编译这种问题，给我说声

### 2020-3

- 内核更新
- ZDB数据升级
- bass引擎新增Android-armv8 64位支持

### 2018-5-21

- 修复zSound的应用程序在关闭时报告异常的问题
- 大量基础库更新

### 2018-4-12

修复内核中的内存越界bug：该bug的症状为无故提示内存无法访问，通过正常debug很难排除，这是是内存越界时所造成的bug



- create by.qq600585

---

## 技术体系构成

按项目源码文件归类：

- 音频编解码与语音体系（S16）
- 基础库体系（S01）

## 代码量统计

- 代码行（非空、非注释）：107,642 行
- 物理行：128,650 行
- 代码文件：84 个
- 语言构成：Pascal 107,188 行（99.6%）；ASM 415 行（0.4%）；Shell/Bat/PS 39 行（0.0%）
- 统计口径：代码行为非空且非注释行，不统计二进制、窗体与工程描述文件。

---

## AI 重生成成本假设估算

> 说明：本仓库代码不一定是全部由 AI 生成，很多可能由人工编写；以下仅为“如果本项目全部代码由 AI 从零重新生成”的假设性估算，不代表实际发生费用。价格按 2026 年 12 月 API 标价（1 美元 ≈ 7.1 元人民币）；假设白天工作（不使用 DeepSeek 夜间空闲折扣），平均失败 1.5 次（1 次成功 + 1.5 次失败重试，共 2.5 次尝试），每轮尝试按源码 token 的输入 5 倍、输出 2 倍计算，不含缓存与 Batch 折扣。

- 源码规模：约 1,177,011 tokens（按 3.34 字符/token 抽样换算）
- 假设 token 消耗：输入约 14,712,638 tokens、输出约 5,885,055 tokens
- DeepSeek（deepseek-v4-pro 白天价）：约 ¥291（$41.03）
- Claude（Claude Sonnet 5.5/5.6）：约 ¥627（$88.28）
- GPT（GPT-6.2 Sol）：约 ¥627（$88.28）
