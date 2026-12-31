# IntelGpu-ComfyUI-Collection


本仓库收集作者**亲自验证过、日常正在使用**的 Intel GPU ComfyUI 组件与插件。

项目来自官方 和 Q群《Intel GPU & ComfyUI 折腾群》的群友作品，QQ群号：220819365 

<img width="240" height="240" alt="group_logo" src="https://github.com/user-attachments/assets/40a6707f-a438-4139-8efa-c7248d0ccb9d" />

---

## IntelGPU的ComfyUI系统优化指南

该优化的 B系列(BMG)显卡,来自官方的**llm-scaler-omni**官方項目；由社区补齐了**A770(DG2) 系列显卡**的支持缺口，针对Comfyui中工作流的执行速度和稳定性，提供了**Windows 平台**的支持，并整合为一份开箱即用的优化指南。建议Agent协助安装


【[Release](https://github.com/allanmeng/IntelGpu-ComfyUI-Collection/releases?q=intel-comfyui-guide&expanded=true)】【[网盘分流](https://pan.quark.cn/s/ba0d8aa09638)】  
【[如何独立安装优化指南](https://allanmeng.github.io/IntelGpu-ComfyUI-Collection/docs/%E5%A6%82%E4%BD%95%E6%89%8B%E5%B7%A5%E5%AE%89%E8%A3%85Intel-Omni%E5%8A%A0%E9%80%9F%E7%BB%84%E4%BB%B6.html)】【已包含优化指南的整合包：[A系列](https://pan.quark.cn/s/fdc5d881f025?pwd=NAyj)　[B系列](https://pan.quark.cn/s/8263a7da1db6)】  
【[关联视频](https://www.bilibili.com/video/BV1okYX6FEH8/)】

项目地址：https://allanmeng.github.io/IntelGpu-ComfyUI-Collection/intel-comfyui-guide/

作者：[@allanmeng](https://github.com/allanmeng)

Tag: Orig，Q群，IntelXPU通用，Windows，整合方案，ComfyUI

---

## ComfyUI-XPUSYS-Monitor

ComfyUI-XPUSYS-Monitor 是一款以 Intel Arc 为核心的 ComfyUI 硬件监控插件，在顶部菜单栏以胶囊形式实时展示 GPU、CPU、内存等关键指标，并提供独家的工作流执行成功率预测功能，让你在点击运行前就能预判本次工作流能否顺利完成。同时完整支持 NVIDIA (CUDA) 和 AMD (ROCm) 平台。


【[网盘下载](https://pan.quark.cn/s/2e7df7be8457) 】【[关联视频](https://www.bilibili.com/video/BV1zoXVBKEXD/)】

项目地址：https://github.com/allanmeng/ComfyUI-XPUSYS-Monitor

作者：[@allanmeng](https://github.com/allanmeng)

Tag: Orig，Q群，IntelXPU通用，Windows，Linux，ComfyUI插件

---

## llama-cpp-python-sycl-win

为 Intel Arc（Alchemist / Battlemage）预编译的 **llama-cpp-python SYCL** wheel 集合，Windows 免编译直接安装。
2026.11.13之后，改用oneAPI2026.2编译，所以请安装对应的toolkit


【[网盘下载](https://pan.quark.cn/s/e20e16cb7c4f) 】 【[提示词反推插件](https://github.com/allanmeng/comfyui-sg-llama-cpp)】  【[环境要求：OneAPI2026.2](https://pan.quark.cn/s/be61433cc224)】

项目地址：https://github.com/allanmeng/llama-cpp-python-sycl-windows

作者：[@allanmeng](https://github.com/allanmeng)

Tag: Fork，Q群，IntelXPU通用，Windows，LLM推理，底层组件

---

## Model-Format-Verifier

MFV是一个无偏、交叉验证的模型量化格式逆向分析工具。 它的核心立场是"不信任文件名、不信任元数据、不信任直方图"——只以文件物理尺寸、张量结构与解包特征为硬证据，通过 nibble 缺失判据、字节 unique 组合、形状自洽性验证等交叉手段，准确识别各种模型，内置的文件名审计会逐段核验文件名声称与文件证据的一致性，并给出保留作者身份的标准化命名建议；同时提供激活位宽（W×A）推导参考。项目既是一个可直接运行的 CLI 工具，也是以五步分析范式组织的 Agent Skill 包，配套案例库与回归测试脚本。

项目地址：https://github.com/allanmeng/model-format-verifier

作者：[@allanmeng](https://github.com/allanmeng)

Tag: Orig，Q群，Windows，独立程序

---

## ComfyUI-Aila-XPU

基于 **Aila 推理引擎**（Arc 原生，SYCL/oneDNN/Level Zero/NF4）的 ComfyUI 插件，提供 VLM 提示词反推、LLM 问答、ASR 转录（可出 SRT）、TTS 合成四合一能力。


【[插件和模型](https://pan.quark.cn/s/c793f4fbb990)】         【[关联视频](https://www.bilibili.com/video/BV1Xv7V6qE5t)】

项目地址：https://github.com/allanmeng/ComfyUI-Aila-XPU

作者：[@allanmeng](https://github.com/allanmeng)

Tag: Orig，Q群，IntelXPU通用，ComfyUI插件

---

## comfyui-sg-llama-cpp

与 llama-cpp-python-sycl 搭配，让用户能够在 ComfyUI 工作流中直接调用 llama.cpp 进行本地大语言模型推理。该节点核心功能是从提示词生成文本响应，并原生支持视觉模型与多模态输入（图像），因此常被用于 ComfyUI 中的提示词反推、提示词增强等场景。


【[搭配引擎 llama-cpp-python-sycl](https://github.com/allanmeng/llama-cpp-python-sycl-windows)】  【[环境要求：OneAPI2026.2](https://pan.quark.cn/s/be61433cc224)】

项目地址：https://github.com/allanmeng/comfyui-sg-llama-cpp

作者：[@allanmeng](https://github.com/allanmeng)

Tag: Fork，Q群，IntelXPU通用，ComfyUI插件

---

## Aila推理引擎

Intel Arc A 系列（DG2）原生推理引擎，基于 SYCL + Aurex 与 Level Zero，提供 OpenAI 兼容 HTTP/SSE 服务及 WebUI/TUI 监控界面。支持 NF4/BF16 量化的 Qwen4-35B-A3B、Qwen3.5 Hybrid 等模型，集成零溢出 ESIMD XMX 算子与原生 Level Zero 解码图。可用环境为 Windows 11 与 Linux；A770 16GB 为主验证平台，v0.4.2已支持双卡多 GPU 并行（DP/PP/PD）与长上下文推理。

【[视频：Qwen3-TTS&ASR部分](https://www.bilibili.com/video/BV1ACEP6NEb6)】【[视频：Qwen4-35B-A3B部分](https://www.bilibili.com/video/BV1icyPzPEnH)】

项目地址：https://github.com/Blackwood416/Aila

作者：[@Blackwood416](https://github.com/Blackwood416) （群内：Blackwood）

Tag: Orig，Q群，DG2/Xe-HPG，Windows，Linux，LLM推理，独立程序

---

## ComfyUI-OmniXPU

Intel llm-scaler-omni 官方套件的独立 fork，为 **Arc A770 / DG2** 补齐 RMS-RoPE 桥接、DG2 注意力路由、INT8 快速路径、DynamicVRAM 裁剪等兼容性。

想体验 dg2 框架的稀疏注意力方案，可以使用 [@ggg233m](https://github.com/ggg233m) 的版本 [Comfyui-OmniXPU](https://github.com/ggg233m/ComfyUI-OmniXPU)，注意这个版本里面有 Core Patch需要安装 

【[A770专用_ComfyUI_加速组件_整合包](https://pan.quark.cn/s/fdc5d881f025?pwd=NAyj#/list/share)】    【[关联视频](https://www.bilibili.com/video/BV1pNHs6aEZD/)】    

项目地址：https://github.com/Blackwood416/ComfyUI-OmniXPU

作者：[@Blackwood416](https://github.com/Blackwood416) （群内：Blackwood）

Tag: Fork，Q群，DG2/Xe-HPG，ComfyUI插件，OmniXPU

---

## omni-xpu-kernel

Intel llm-scaler 中 omni_xpu_kernel 的独立 fork，为 **DG2（A770）** 增加 DPAS attention、ConvRot 融合量化、INT8 快速路径等原生内核，提供 Windows 预编译 wheel。

【[A770专用_ComfyUI_加速组件_整合包](https://pan.quark.cn/s/fdc5d881f025?pwd=NAyj#/list/share)】    【[关联视频](https://www.bilibili.com/video/BV1pNHs6aEZD/)】   

项目地址：https://github.com/Blackwood416/omni-xpu-kernel

作者：[@Blackwood416](https://github.com/Blackwood416)  （群内：Blackwood）

Tag: Fork，Q群，DG2/Xe-HPG，Windows，Linux，底层组件，OmniXPU

---

## int4-omnixpu

面向 Intel Arc XPU 的统一 INT4 模型加载器：同时支持 wa4 格式与 tint4(torchao) 后端量化的非对称 INT4 格式（tint4），经 omni_xpu_kernel 的 oneDNN INT4 GEMM 原生加速。当前正式版主打 w4a16 后端（int4 权重 + 16bit 激活）。


【[wa4 模型下载](https://pan.baidu.com/s/5OWmgfWfYzBzb1R5C7WWPMw)】         【[tint4 / torchao 模型下载](https://pan.quark.cn/s/a324b2c9881b)】

项目地址：https://github.com/JWLHS/int4-omnixpu

作者：[@JWLHS](https://github.com/JWLHS) （群内：老黄书）

Tag: Orig，Q群，IntelXPU通用，ComfyUI插件

---

## XeSS-Video-Enhancement

基于 Intel XeSS 的 Windows 视频增强工具箱，提供 视频超分、双倍帧生成、中文 ComfyUI 节点及独立便携版。支持 AI 深度、光流、多帧融合和流式处理，并内置磁盘空间保护与自动安装脚本。

项目地址：https://github.com/gggz114514-oss/XeSS-Video-Enhancement-Suite

作者：[@gggz114514-oss](https://github.com/gggz114514-oss) （群内：灰葉白鸠）

Tag: Orig，Q群，IntelXPU通用，Windows，ComfyUI插件，独立程序

---

## ComfyUI-OmniXPU

用于激活并调度 Intel XPU (**Xe2 / BMG, Arc Pro B70**) 内核中专用的算子。作为插件，它随 ComfyUI 一同启动，在 prestartup 阶段完成 XPU 加速后端的初始化与算子路由登记，使 ComfyUI 中原本走通用路径的注意力、归一化、量化矩阵乘等计算，自动交由 XPU 专用算子执行。

项目地址：https://github.com/intel/llm-scaler/tree/main/omni/ComfyUI-OmniXPU

作者：[@xiangyuT](https://github.com/xiangyuT)

Tag: Orig，Intel官方，BMG/Xe2，ComfyUI插件，OmniXPU

---

## omni-xpu-kernel

供 llm-scaler 项目使用的原生 Intel XPU (**Xe2 / BMG, B系列**) 内核。该软件包在精简的 PyTorch API 之下融合了 SYCL/ESIMD 内核、基于 oneDNN 的量化 GEMM，以及基于 CUTLASS-SYCL 的注意力后端。

项目地址：https://github.com/intel/llm-scaler/tree/main/omni/omni_xpu_kernel

作者：[@xiangyuT](https://github.com/xiangyuT)

Tag: Orig，Intel官方，BMG/Xe2，Windows，Linux，底层组件，OmniXPU

---

## comfy-aimdo-xpu

AI 模型动态卸载器 (AI Model Dynamic Offloader)该项目是一款 PyTorch 显存（VRAM）分配器。当 PyTorch 原生的显存分配器面临显存压力（不足）时，它能够实现模型权重的按需卸载（Offloading）。


通过 Level Zero 后端在 Linux 和 Windows 上支持Intel XPU

地址：https://github.com/xiangyuT/comfy-aimdo-xpu/

作者：[@xiangyuT](https://github.com/xiangyuT)

Tag: Fork，Intel官方，BMG/Xe2，Windows，Linux，底层组件，OmniXPU

---

## InferRef

这是一个面向推理引擎开发的参考验证框架（核心 Python + 头文件-only C++），它把一次 PyTorch 模型执行固化为机器可读的参考规范（Trace IR + .irtensor 张量载荷），自动切出自包含的最小复现 testcase，让你的自定义引擎（CUDA / SYCL / ROCm / CPU，含 Intel XPU）在不依赖 PyTorch 甚至 Python 的情况下，仅读取 .irtensor 输入、吐出输出，再通过数值比较精确报告首个分歧点；它提供 doctor --device xpu 的 XPU 检查、原生 C++/SYCL 引擎、可进 CI 的 inferref_compare（PASS=0/FAIL=1）与 Agent 盲评基准，适合作为 Intel Arc XPU 推理后端的数值回归护城河。

项目地址：https://github.com/Blackwood416/InferRef

作者：[@Blackwood416](https://github.com/Blackwood416) （群内：Blackwood）

Tag: Orig，Q群，IntelXPU通用，Windows，Linux，开发工具，独立程序

---

## comfy-kitchen-xpu

Intel XPU 集成适用于 Comfy-Org/comfy-kitchen，并由可选的 omni_xpu_kernel 原生包提供支持。该仓库保留了 Comfy Kitchen 的公共 API 和后端调度模型，并在此基础上添加了一个实验性的 Intel XPU 后端、QuantizedTensor（量化张量）集成、目标感知型伴生轮子（companion-wheel）工具。这个后端代码里没有任何架构判断（搜 bmg/dg2/a770/arch 全部无匹配）——架构无关的纯 Python 适配层，它只通过 kernel 的 Python API 加速。这个项目的压力在于追赶官方 ComfyUI Kitchen 的速度。

项目地址：https://github.com/xiangyuT/comfy-kitchen-xpu

作者：[@xiangyuT](https://github.com/xiangyuT)

Tag: Fork，Intel官方,BMG/Xe2，Windows，Linux，底层组件，OmniXPU

---

## ai-toolkit-xpu

ai-toolkit-xpu 是 ostris/ai-toolkit 的 Intel Arc XPU 适配版，让这套开源扩散模型训练套件在 Arc 独显上直接可用——支持 FLUX、Qwen-Image、Krea 2、SDXL、Wan、LTX-2 等全系图像与视频模型，可训 LoRA / LoKr。核心是 5 个 XPU 补丁加全模型 fp64 修复，无需 oneAPI 编译器。A770 上开启可选 xpu_int8 后端，Krea 2 训练提速约 2.25 倍（24.97 → 11.11 s/it），未装或架构不符会自动回退，训练不会失败。另配一键脚本、中文 Web UI 与全自动资源监控。

项目地址：https://github.com/JWLHS/ai-toolkit-xpu

作者：[@JWLHS](https://github.com/JWLHS) （群内：老黄书）

Tag: Fork，Q群，IntelXPU通用，Windows，模型训练，独立程序

---

## comfy-aimdo-xpu

给 **A770（DG2 架构）** 用户准备的显存管家。它解决的是很实际的麻烦：跑大模型时显存不够，ComfyUI 常常直接报错、卡死，甚至整个崩掉。这个组件让模型权重「暂时用不上就先挪到内存里，需要时再搬回显存」，等于变相扩大了可用显存——同样的卡，能跑起更大的模型。已经打包成 Windows 现成安装包，下载装上就能用，不需要自己编译。

【[A770专用_ComfyUI_加速组件_整合包](https://pan.quark.cn/s/fdc5d881f025?pwd=NAyj#/list/share)】    【[关联视频](https://www.bilibili.com/video/BV1pNHs6aEZD/)】    

项目地址：https://github.com/Blackwood416/comfy-aimdo-xpu

作者：[@Blackwood416](https://github.com/Blackwood416) （群内：Blackwood）

Tag: Fork，Q群，DG2/Xe-HPG，Windows，Linux，底层组件，OmniXPU

---

## comfy-mono-decode-xpu

该项目为 ComfyUI 的提示词增强（prompt enhance）功能在 Intel XPU (**A770（DG2 架构）**)平台上提供了定制解码内核，通过替换 Qwen3.5-9B W4A8 文本编码器的解码步骤，在不引入新节点的前提下将官方工作流的提示增强解码速度提升至约 140–149 tok/s

项目地址：https://github.com/Blackwood416/comfy-mono-decode-xpu

作者：[@Blackwood416](https://github.com/Blackwood416) （群内：Blackwood）

Tag: Fork，Q群，DG2/Xe-HPG，Windows，Linux，ComfyUI插件，OmniXPU

---

## comfy-mono-decode-xpu

该项目为 ComfyUI 的提示词增强（prompt enhance）功能在 Intel XPU (**Xe2 / BMG, Arc Pro B70**)平台上提供了定制解码内核，通过替换 Qwen3.5-9B W4A8 文本编码器的解码步骤，在不引入新节点的前提下将官方工作流的提示增强解码速度提升至约 140–149 tok/s。

项目地址：https://github.com/xiangyuT/comfy-mono-decode-xpu

作者：[@xiangyuT](https://github.com/xiangyuT)

Tag: Orig，Intel官方，BMG/Xe2，Windows，Linux，ComfyUI插件，OmniXPU

---

## inferzero

inferzero 是一个用 C++ 从零编写、走 Level Zero 后端的 Intel GPU 本地 LLM 推理引擎，直接加载 GGUF，自带 OpenAI / Anthropic / Ollama 兼容 API 和 Web UI。以笔记本集显起家（Meteor Lake / Lunar Lake / Panther Lake 的 Arc Graphics），2026 年 10 月底起已实测覆盖 Arc 独显（B580 / Pro B60 / Pro B70 / A770 / A750 / A580），支持单卡运行与 --gpus N 多卡切分；同文件下 prompt 处理是 llama.cpp Vulkan / SYCL 的 2.7-7.4 倍。

项目地址：https://github.com/rizagp/inferzero

作者：[@rizagp](https://github.com/rizagp)

Tag: Orig，社区，多架构，Windows，Linux，LLM推理，独立程序

---

## A770-Kernel-Optimization

该项目是面向智能体的技能模块，专为 Intel Arc A770（Xe-HPG/DG2）在 Windows 上优化 SYCL/ESIMD 内核，覆盖 GEMM、Softmax、Flash Attention、稀疏形状、归约、卷积、数值容差、Roofline、启动融合、编译器、VTune、TDR 及 oneMKL/oneDNN 基线。核心原则：A770 实测常量与调度规则仅适用于 A770，其他 Intel GPU 只能迁移方法论并重新测量。

【[关联视频](https://www.bilibili.com/video/BV19n1XzBERp)】

项目地址：https://github.com/Blackwood416/A770-Kernel-Optimization

作者：[@Blackwood416](https://github.com/Blackwood416) （群内：Blackwood）

Tag: Orig，Q群，DG2/Xe-HPG，Windows，Linux，AgentSkill

---

## Xenithium

面向 Intel Arc Pro B70、B65 和 B60（Battlemage 架构专业卡） 的**Linux C++20** 专用推理引擎。它基于 SYCL/ESIMD 与 Level Zero 深度优化，原生支持多卡张量并行（TP），通过 Level Zero 的 P2P 路径与拓扑感知的集合通信降低多卡同步开销。结合 DFlash2、MTP 等投机解码技术，显著提升 Decode 与 Prefill 吞吐。需注意，其多卡扩展效率受限于 PCIe 通道拓扑（非直连时加速比难以线性增长），且优势整体依赖特定硬件、量化模型与投机解码配置，适合在 Linux 下追求极致 Intel GPU 推理吞吐的场景。

项目地址：https://github.com/Niluthon/Xenithium

作者：[@Niluthon](https://github.com/Niluthon)

Tag: Orig，社区，BMG/Xe2，Linux，LLM推理，独立程序

---

## sd-scripts-xpu

sd-scripts-xpu 是 kohya-ss/sd-scripts 的 Intel XPU 适配分支，面向 Arc 显卡提供命令行 LoRA 训练，支持 SDXL、Anima、Lumina，并针对 XPU 做深度性能与显存调优，附 A770 实测数据。相比 ai-toolkit-xpu 的图形化易用路线，其优势在于底层参数可控、脚本灵活、调优更极致，适合熟悉 sd-scripts 生态、追求训练效率的进阶用户。

项目地址：https://github.com/Jianmiao/sd-scripts-xpu

作者：[@Jianmiao](https://github.com/Jianmiao) （群内：Jianmiao坚喵）

Tag: Fork，Q群，IntelXPU通用，Windows，Linux，模型训练，独立程序

---

## ComfyUI-GGUF-XPU

ComfyUI-GGUF-XPU 是 ComfyUI-GGUF 的 Intel 显卡分支，让 GGUF 量化模型在 Arc 上原生加载与推理。仓库自带三套预编译 SYCL 反量化内核，其中 DG2 与 Battlemage 各一份 AOT 版本，另有通用 SPIR-V 版本；程序按 GPU IP 版本自动挑选合适的内核，冷启约毫秒级，对不上的 GPU 回落 JIT。它覆盖 Q4_K、Q6_K、IQ 系列等近二十种量化类型，反量化按 SYCL、Kitchen、Triton、PyTorch 逐级派发，兼顾速度与兼容性。

项目地址：https://github.com/ggg233m/ComfyUI-GGUF-XPU

作者：[@ggg233m](https://github.com/ggg233m) （群内：233喵）

Tag: Fork，Q群，IntelXPU通用，ComfyUI插件

---

## Strata-xpu

Strata-xpu 是上游 Strata 推理引擎的一个社区驱动分支，核心使命是为 Intel GPU（尤其是bmg架构）提供深度优化的 SYCL 后端支持。 它并非独立项目，而是扮演着“Intel 特性实验田”的角色：所有 Intel 相关代码严格隔离在 sycl/ 目录下，不触碰上游共享文件，再通过大量 Pull Request 将精度修复、性能优化 和新模型支持，反哺给上游 Niko1221/Strata。相比上游标记为“实验性”的 Intel 支持，Strata-xpu 的优化更激进、更新更前沿。平台方面，它严格遵循 Intel SYCL 生态的现实限制，**锁定在 Linux 上构建运行**。对于B系列Arc用户而言，如果你追求最新优化和更高速度并愿意承担实验风险，Strata-xpu 比上游的 Strata for Intel Arc 支持更值得尝试。

项目地址：https://github.com/xiangyuT/Strata-xpu

作者：[@xiangyuT](https://github.com/xiangyuT)

Tag: Fork，社区，BMG/Xe2，Linux，LLM推理，独立程序

---

## XeStrata

XeStrata 由 MistVVK 维护，起点是 Strata 0.1.24，GPU 计算层已从 CUDA 改写为 SYCL + Level Zero，并选择性合并上游至 0.2.23，实际形态更接近独立发行版。它用同一套 SYCL 代码分别调用 Intel XMX、AMD WMMA 与 NVIDIA Tensor Core，缺少矩阵引擎时回退 DP4a，并提供纯开源工具链的 free 构建和引入 oneMKL/cuBLAS 的 contrib-llvm 构建。平台方面，它**提供Linux和Windows版本**，支持 Intel Arc A/B 系列、AMD RDNA2+ 及 NVIDIA Pascal+，建议 12GB+ 显存。如果你想要一个开箱即用、吞吐优先、功能超出纯推理的独立引擎，并接受它与上游主线逐渐分叉的现实，XeStrata 是比 Strata-xpu 更“重”但也更“全”的选择。

项目地址：https://github.com/MistVVK/XeStrata

作者：[@MistVVK](https://github.com/MistVVK)

Tag: Fork，社区，多架构，Windows，Linux，LLM推理，独立程序

---

## c0ven

专为 Intel Arc 显卡写的 **双卡** Qwen模型的推理引擎：它绕开通用的 GPU 框架，通过 Intel 最底层的 Level Zero 直接驱动显卡，显存分配、命令队列和卡间访问都自己掌控，既不用SYCL及其runtime，也不用oneDNN；矩阵乘因此全由手写 kernel 承担，直接用 OpenCL C 打到显卡的 XMX 矩阵单元，再由 ocloc 离线编译成对应芯片的二进制。它只服务 Qwen3.8-Flash-Next 和 Qwen4-35B-A3B，把每层拆给两张卡同时计算，卡上放不下的专家权重交给 CPU 补算，再用加载时录好的命令列表摊掉每次启动开销。项目运行在 **Linux** （xe 驱动）上，一套 CMake 配置就能编译出A系与B系两代显卡各自的kernel，换卡不用改代码。@zhaoyshine 实现了 dg2（A770 双卡）的适配。

该项目也适配单卡，但不推荐，只算是兜底不报错。

项目地址：https://github.com/zhaoyshine/c0ven

作者：[@zhaoyshine](https://github.com/zhaoyshine) （群内：tron）

Tag: Fork，Q群，多架构，Linux，LLM推理，独立程序

---

## npux

面向 **Intel NPU**的自研推理后端：核心路径绕开 OpenVINO runtime， 直接使用编译器 C 接口（VCL）与 Level Zero 扩展（ZE_extension_graph）在 NPU3720 上执行； 同时支持 Intel Arc GPU（PyTorch XPU）参与 SDXL 计算，让 NPU 与 GPU 共用同一份 DRAM 原始权重池并行推理。 NPUX 自研整图执行后端只保留 NPU 与 CPU 两套；原实验性自研 OpenCL GPU 后端与离线 QDQ 实验已移除。

项目地址：https://github.com/Jianmiao/npux

作者：[@Jianmiao](https://github.com/Jianmiao) （群内：Jianmiao坚喵）

Tag: Orig，Q群，NPU，Windows，底层组件，性能加速

---

## xe-serve

一款专为 Linux 下的 Intel Arc Battlemage（Xe2 架构）独立显卡打造的轻量级 C++20 大模型推理引擎。它基于底层 Level-Zero 接口开发，完全摆脱了臃肿的 oneAPI、SYCL 与 Python 依赖，内置硬件级调优的预编译 Xe2 内核，安装即用。该引擎支持直接加载 Hugging Face 公开的 EXL3、XeBit 及原生 FP8/MXFP4 权重，无需繁琐的离线转换；并通过显存-内存-NVMe 三级流式卸载技术，让 10GB 显存起步的显卡（B570 至 Pro B70）也能流畅运行 Qwen4、DeepSeek 等大型模型，同时原生兼容 OpenAI 与 Anthropic 等主流 Agent 编程接口。

项目地址：https://github.com/SergiioB/xe-serve

作者：[@SergiioB](https://github.com/SergiioB)

Tag: Orig，社区，BMG/Xe2，Linux，Windows，LLM推理，独立程序

---

## qwen4-a770-zen5-opt

本项目针对 Intel Arc A770 16GB + Ryzen 7 9700X（Zen 5） 平台，系统优化 Qwen4-35B-A3B 模型的推理性能。基于 llama.cpp（Vulkan XMX + Zen 5 VNNI）与 Strata SYCL 双引擎，提供算子补丁、硬件取证、逐 token 等价校验及瓶颈拆账报告，并附带可复用的 Windows 快速部署脚本与实测数据。

项目地址：https://github.com/solosunny211/qwen4-a770-zen5-opt

作者：[@solosunny211](https://github.com/solosunny211) （群内：mmm）

Tag: Orig，Q群，DG2/Xe-HPG，Windows，LLM推理，性能加速

---

## arc-b65-llm-bench

该项目是 Intel Arc Pro B65 双卡平台的本地 LLM 推理基准库，强调测试可复现、结果可审计。仓库公开测试规范、冻结题库、测试台账与原始结果，覆盖多模型、长上下文及双卡张量并行场景，并提供性能对比数据和在线看板，整体面向 Linux/SYCL 环境，适合需要严谨性能参考的开发者。

[查看交互看板](https://fogliaye91-cmd.github.io/arc-b65-llm-bench/)

项目地址：https://github.com/fogliaye91-cmd/arc-b65-llm-bench

作者：[@fogliaye91-cmd](https://github.com/fogliaye91-cmd) （群内：Yerik）

Tag: Orig，Q群，BMG/Xe2，LLM推理，Bench

---

## xpu-fast-ops

面向**PTL/Xe3-LPG**架构GPU的开源原生 SYCL 2020 + oneDNN + Triton-XPU 算子与推理栈，专注量化 DiT 与 VLM 模型。它在B390核显（iGPU）上实现约 87–89% 峰值的 INT8 ConvRot GEMM、分块 INT8 SageAttention、在线 ConvRot LoRA 与 32 GB UMA 零换页调度，可作 ComfyUI / comfy-kitchen 后端或 MOSS-Image 5B、Krea 2 12B 独立引擎。**BMG/Xe2-HPG**架构GPU也可使用，但需要手工自编译pyd文件。

项目地址：https://github.com/chaster987/xpu-fast-ops

作者：[@chaster987](https://github.com/chaster987) （群内：xst）

Tag: Orig，Q群，PTL/Xe3-LPG，Windows，底层组件，ComfyUI

---

## ComfyUI-RAMMap-Empty

一个专为 Windows 打造的 ComfyUI 内存清理插件，通过逆向 Sysinternals RAMMap v1.60 的底层实现，将 5 项“Empty”内存回收功能直接封装为节点。它无需安装 RAMMap 软件，直接调用 NtSetSystemInformation 等系统接口并自动启用所需特权，支持安全开关与执行前后内存快照对比。使用时需以**administrator**身份运行 ComfyUI。

【[完整的图文介绍和使用说明](https://www.bilibili.com/opus/1285792756118061093)】 【[Sysinternals RAMMap v1.60 软件](https://learn.microsoft.com/en-us/sysinternals/downloads/rammap)】 【[软件和插件的网盘](https://pan.quark.cn/s/639b7320c491)】

项目地址：https://github.com/yfl111/ComfyUI-RAMMap-Empty

作者：[@yfl111](https://github.com/yfl111) 

Tag: Orig，社群，Windows，独立程序，ComfyUI
