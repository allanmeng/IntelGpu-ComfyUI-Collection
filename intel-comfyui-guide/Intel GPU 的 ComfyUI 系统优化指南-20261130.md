# Intel GPU 的 ComfyUI 系统优化指南

优化指南版本：**20261130**  
适配 aimdo 版本：官方包 **`0.6.0`**（两线一致，**保持 ComfyUI 的 pin，不要动**）+ provider **`0.6.0+torch215.bmg.oneapi262`**（B 系列）/ **`0.6.1+xpu.2.g9bdb4fd`**（A770）  
适配 kitchen 版本：**0.2.41**（仅 bmg 需要）  
符合以上 aimdo 版本和 kitchen 版本的 ComfyUI 内核最新版本：**0.46.3**

**📌 本版本更新说明（20261130）**：

- 🔴 **最重要的一条（必读）：本版多了一个组件 `comfy-mono-decode-xpu`（Qwen3.5 W4A8 解码加速插件），它和前面所有组件都不一样。** 前面那些组件都是「下载 whl / zip，装进去就完事」；这一个**要么用本包里的预编译包，要么在你自己的机器上现场用 oneAPI 编译**——它**没有**官方 wheel，也**没有** provider 那一层版本锚。装之前请先读第 8 节，特别是「它到底是什么」那一小节。**不装完全不影响出图，装了失败也不影响出图**（只是没加速）。
- ✅ **ComfyUI 0.45.2 → 0.46.3**：`requirements.txt` 的 pin **没动**——仍是 `comfy-kitchen==0.2.41` / `comfy-aimdo==0.6.0`。所以 **kitchen provider 与 B 系列 aimdo provider 都不用换**，沿用 20261111 那两份即可。
    - ✅ **A770 也不用动官方包**：A770 那份 provider 虽然沿 `0.6.1` 版本线构建，但 **XPU 实现与 6.13 的崩溃守卫都在它自己内部**（`_vendor/comfy_aimdo/`，`model_vbar.py` 35,756 B），插件加载 provider 时会整体接管官方模块。所以官方包保持 ComfyUI 自带的 `0.6.0` 即可，装 provider 就生效。详见第三部分第 6 节「A770 必读」/ 6.13。
    - ⚠️ 但 0.46.x 有一处**行为变化会直接影响排查**：`dynamic_vram_supported()`（`main.py:282`）**只认 NVIDIA / AMD ROCm ≥ 7.14，不含 XPU**。也就是说 **Intel 显卡必须显式带 `--enable-dynamic-vram`**，否则 `aimdo_enabled` 恒为 False，DynamicVRAM 不启用，连本版新增的 UR hook 实测探针都会静默跳过。你的启动 bat 如果是照本指南配的（带这个参数），不受影响；自己改过启动行的，务必核对一遍（详见第四部分「验证清单」第一条）。
- **omni_xpu_kernel（B 系列）**：`0.2.0b3+torch215.bmg-20261111.gb348fc1b.oneapi262` → **`0.2.0b3+torch215.bmg-20261130.g6e05bcfa.oneapi262`**（**28,652,979 B / 109 条目**）
    - 🆕 **含上游 #796：CuTe FP32 D72 vision attention**——**Qwen3-VL / Qwen3.5 系 vision encoder** 的视觉注意力（`head_dim=72` 的 FP32 QKV）第一次能上 DPAS，而不再退回通用 SDPA。新增 `cute.supports_fp32_d72_bhld()` 与 `torch.ops.cute_fmha.sdp_bhld_fp32_d72`。受益面不止一个模型：**MiniMax H3 图像编辑**（TE = Qwen3-VL-32B）与 **Qwen-Image 2.1 图像编辑**（TE = Qwen3-VL-8B）用的是同一个 `Qwen35VisionAttention` 类（`Qwen3VLVisionModel` 继承自 `Qwen35VisionModel`），两者都会命中。
    - 📊 **B580 实测数值**（对 FP64 参考）：三个 shape 误差分别是官方 FP32 SDPA 的 **0.53× / 0.69× / 0.25×**；`Inf` / `NaN` / `FLT_MAX` 行为与参考一致；±2¹²³ 级大值输出全有限（内部 2⁻³² 缩 V 的溢出保护生效）。
    - 📊 **`supports_*` 能力位仍是 17 项全 True**（与上一版同口径），kitchen 侧 17/17 命中；`native_capabilities()` 30 项全 True。
    - oneDNN 仍是 **2026.1 发行包（3.13.2）**，`dnnl.dll` **77,463,616 B**——与 torch 2.15 内置的 3.13.3 不同源，但 kernel 走绝对路径加载自己那份，两者隔离。
    - 🔧 本地编译改动继续保留（相对上游）：`supported_torch_minors` 含 `2.15`；`get_torch_cxx_standard()` 由 `== "2.14"` 改为 `(major, minor) >= (2, 14)`；Windows 并行编译。
- **ComfyUI-OmniXPU（B 系列）**：`ComfyUI-OmniXPU.bmg-20261130.zip`（**39 个文件 / 22 个 Component**，105,907 B）
    - 🆕 同步上游 `intel/llm-scaler` main 三笔：**#793** Qwen3.5 GDN prefill 的 Q/K L2 归一化保持 FP32（`qwen35_gdn_precision`，**默认开**）；**#794** MiniMax H3 INT8 ConvRot 文本投影（`h3_te_int8_cr_adapter`，**默认关**，要 `OMNIXPU_H3_TE_INT8_CR=1` 才开）；**#796** 新增 `adapters/vision_attention.py`，把 Qwen3-VL / Qwen3.5 系 vision encoder 的视觉注意力接到上面那个 FP32 D72 内核（MiniMax H3 与 Qwen-Image 2.1 图像编辑都走它）。
    - 🔄 **`ur_loader.dll` 的自动降级逻辑已撤销**：20261111 版那套「探测 `sycl9.dll` 是否静态链接 UR loader、命中就自动关掉 AIMDO UR hook」的启发式**已删除**——它会误判一台本来正常的机器。现在**只有你显式设 `OMNIXPU_AIMDO_UR_FALLBACK=1` 才会关**；同时启动时用一次 64 MB 分配**实测** hook 有没有真的在记账，把「hook 没被调用」和「调用了没记账」分开报（详见 6.11）。
    - ⚠️ 仍需保留的本地补丁：`adapters/attention.py` 的 `_VALIDATED_ROUTED_TORCH_BY_TARGET` 里 `bmg` / `ptl-h` 白名单补 `(2, 15)`。**漏了不报错，只是 6 条 CUTE 快路径静默回退**。本版上游又把 `ptl-h` 收回到 `{(2,11),(2,12)}`，包内已按本地口径重新补齐。
- **comfy-aimdo XPU provider**：**B 系列不变** —— 仍是 `0.6.0+torch215.bmg.oneapi262`（143,350 B / 19 条目 / `aimdo_xpu.dll` 253,440 B / 89 导出 / 锚 `["0.6.0"]` / rev `6472c2dd`）。
    - **A770 侧升到 `0.6.1+xpu.2.g9bdb4fd`**（152,723 B / 19 条目 / `aimdo_xpu.dll` 265,216 B / 93 导出 / sha256 `E5221B4B…` / rev `9bdb4fd0`）。它锚接受 **`0.5.5` / `0.5.6` / `0.6.0` / `0.6.1` / `0.6.1+xpu.2.g9bdb4fd`** 五档。
    - 🔴 **A770 必读：只装 provider，官方包保持 `0.6.0` 不用动。** 本版按 A770 作者反馈更正了一个旧错误（以前写「修复在官方包里、必须升 0.6.1」）：**PyPI 的官方 `comfy-aimdo` 是纯上游（CUDA / ROCm）包，不含任何 XPU 代码** —— `0.6.0` 与 `0.6.1` 的 `comfy_aimdo/model_vbar.py` **逐字节相同（6,881 B）**，`xpu` / `sycl` / `UR_L0` / `AIMDO_XPU` 关键字出现次数**全是 0**。6.13 的守卫全在 **provider wheel 的 `_vendor/comfy_aimdo/model_vbar.py`（35,756 B）** 里，插件加载 provider 时把该目录**前置**到 `comfy_aimdo.__path__`（`runtime_bootstrap.py:485`），运行时命中的就是它。**所以装 provider = 修复生效**，与官方包装 `0.6.0` 还是 `0.6.1` 无关；留在 `0.6.0` 还能让 `check_provider_alignment.py` 保持全绿。
    - 两线节奏不同属**正常**：B 系列严格跟 ComfyUI 的 pin（`0.6.0`），A770 那份自带**宽锚**、`0.6.0`~`0.6.1` 都能命中（**不必**为了用它去升官方包）。**不要**为了「两边一致」去给 B 系列换 0.6.1——那份锚只有 `0.6.0`，换了会被**明确拒绝**。
- 🆕 **`comfy-mono-decode-xpu`（本版新增，双线各一份）**：
    - B 系列 `comfy-mono-decode-xpu-0.1.0+torch215.bmg.1-win-cp313.zip`（**9,861,538 B / 71 文件**，内含 `_C.cp313-win_amd64.pyd` **34,080,768 B**，AOT 目标 `bmg`）
    - A770 `comfy-mono-decode-xpu-0.1.0+torch215.dg2.3-win-cp313.zip`（**11,730,850 B / 71 文件**，内含 `_C.cp313-win_amd64.pyd` **41,974,272 B**）
    - 它**是 ComfyUI 自定义节点插件，不是 provider whl**：不注册任何节点、不带 `provider.json`、不受 ComfyUI 的 pin 约束。它只加速 **Qwen3.5-9B 的 W4A8 decode**（TextGenerate / MTP），其它模型零收益。详见第 8 节。
- **A770（dg2）侧其余三件**：
    - 内核 `omni_xpu_kernel-0.2.0b3+torch215.dg2.1-…whl` **与上一版逐字节相同**（sha256 `8665F1DB…`，27,260,501 B / 112 条目）——**本版未重编，不用重装**。
    - 插件换 `ComfyUI-OmniXPU.dg2-20261130.zip`（**74 文件 / 184,141 B**）。
    - aimdo provider 见上（`0.6.1+xpu.2.g9bdb4fd`；**官方包仍保持 ComfyUI 自带的 `0.6.0`，不要升**）。**A770 仍不需要 kitchen provider**。
- **ComfyUI-GGUF-XPU**：沿用 **20260912** 版（本版无代码变化）。
- **🧰 工具沿用**：`check_provider_alignment.py`（包根目录，本版未改动）——一条命令体检「ComfyUI pin ↔ 官方包 ↔ provider 锚 ↔ torch」是否对齐。
- ⚠️ **本包不含一键安装 bat**：安装 bat 由维护者单独发布，本版未随包提供。
- ⭐ **仍然不要装 `pyzes`**（详见 6.10）：它会让 `torch.xpu.device_count()` 第二次调用崩掉，ComfyUI 在导入阶段直接起不来。**换 ComfyUI / 换 oneAPI 版本都不会改变这条结论。**

> 🔮 **前瞻提醒**：本包锚定 **PyTorch 2.15.0+xpu + ComfyUI 0.46.3 + oneAPI runtime 2026.2.0**。
>
> - torch 与 provider 是**精确匹配**：torch 换 minor，provider 就会被**明确拒绝**（响亮失败、退回纯官方包，不会半残运行，但会明显变慢）。
> - **kitchen 0.2.41 是下一个会变的锚**：ComfyUI 的 master 分支已经 pin 到 `comfy-kitchen==0.2.42`（v0.46.4 及更早仍是 0.2.41）。等你升到 pin 0.2.42 的 ComfyUI，本包这份 0.2.41 provider 会被**明确拒绝**，届时需要换 0.2.42 版 provider（顺序：先让 ComfyUI 装好官方 0.2.42，再装 provider）。
> - oneAPI 那一层是**硬 ABI 依赖**（见 1.1），不是「建议升级」。
> - `comfy-mono-decode-xpu` **不受任何 pin 约束**，但也因此**没有任何版本号可依**（`version = 0.1.0` 从未变过）——它只能按 commit 对齐，见第 8 节。

---

## 目录

- [第一部分：背景说明](#第一部分背景说明)
- [第二部分：优化思路](#第二部分优化思路)
- [第三部分：安装](#第三部分安装)
- [第四部分：验证与故障排查](#第四部分验证与故障排查)
- [第五部分：实测数据与 FAQ](#第五部分实测数据与-faq)
- [第六部分：内核升级后的组件检查与恢复](#第六部分内核升级后的组件检查与恢复)
- [附录：文件清单对照](#附录文件清单对照)

---

## 第一部分：背景说明

### 为什么 Intel GPU 在 ComfyUI 下又慢又"不稳"

| 问题     | 根因                                                                                                                |
| ------ | ----------------------------------------------------------------------------------------------------------------- |
| **慢**  | ComfyUI 的算子生态长期以 CUDA（NVIDIA）为中心，Intel 显卡只能走 PyTorch 通用路径（eager 逐算子执行），量化模型（GGUF/INT8/FP8）的解包、反量化大量在 CPU 或通用实现上完成 |
| **更慢** | Intel GPU 没有成熟的"算子分发层"——装了量化模型也没有原生 kernel 可调，全部回退到慢速路径                                                           |
| **不稳** | 消费级卡显存小（12–16GB）+ Windows WDDM 驱动调度开销大，大模型贴满显存时 OOM、卡死、花屏频发                                                       |
| **生态** | `torch.xpu`（PyTorch 的 Intel GPU 后端）是后起之秀，周边配套（手写 kernel 库、显存管理）远不如 CUDA 成熟                                        |

**一句话**：Intel GPU 的瓶颈不在硬件，而在"软件生态没跟上"——量化算子和显存管理缺两条腿。

### Intel llm-scaler-omni 的价值和问题

**价值：官方为 ComfyUI 打造的 XPU 优化套件**

Intel 官方仓库 `intel/llm-scaler` 的 omni 系列，把"两条腿"补上了：  
地址：<https://github.com/intel/llm-scaler/tree/main/omni>

| 组件                         | 作用                                                                                                            |
| -------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **omni_xpu_kernel**        | **计算方**：SYCL/ESIMD 手写内核库——norm（RMSNorm/LayerNorm）、rotary、INT8 FFN、FP8 GEMM、GGUF 解包、SVDQuant INT4，量化加速的唯一计算终点  |
| **comfy-kitchen XPU fork** | **分发壳（零计算）**：QuantizedTensor 解包 + registry 选路，把量化算子（GGUF/rope/convrot…）路由到 omni_xpu_kernel 原生 kernel          |
| **ComfyUI-OmniXPU**        | **接线方**：启动自动 patch ComfyUI 的模型层，adapter 让 norm/FP8/INT8-FFN/attention 等普通张量路径**直连 kernel**（不经 kitchen）；无需改工作流 |
| **comfy-aimdo XPU**        | DynamicVRAM 显存管理：按需换页（VBAR fault）、权重驱逐，防 OOM（20260912 起为 provider 架构，独立发行 `comfy-aimdo-xpu-runtime`）          |

官方验证面：Arc Pro B70/B60 专业卡。

**问题：官方套件的三个受限点**

1. **专注 B 系列（BMG 架构）**：官方内核只编译 `bmg` 目标（B580/B60/B70），**A 系列（A770 等 DG2 架构）原版不支持**——需社区手搓内核（见安装 2.1）。社区的 dg2 内核不只是"能跑"：它额外带了 **DG2 SDP 注意力侧车**（ESIMD/DPAS 路线；B 系列走的是 CUTE）与一批 A770 实测调优，所以 **A770 与 B 系列在注意力引擎、adapter 集上都是两条独立路线**（对照见 6.9）
2. **优选专业卡**：官方文档以 B60/B70 为基准验证，消费级 B580 部分场景（显存贴满）需要额外处理
3. **Windows 支持度有限**：官方 Windows 便携版只验证到 torch 2.12；torch 2.13/2.14 均需本地适配编译（本包已为你编译好）；组件版本联动、升级后互相覆盖，维护门槛高

---

## 第二部分：优化思路

### 提速：量化算子加速链路（终点：omni_xpu_kernel 原生 kernel）

**核心**：所有量化加速的**计算终结点都是 omni_xpu_kernel 原生 kernel**（SYCL/ESIMD）；comfy-kitchen **不实现任何计算**，只充当"分发壳"。

量化算子（INT8/GGUF/rope/convrot/SVDQuant…）有两条到达 kernel 的路径，取决于权重以什么形式参与计算：

```text
优化前: 量化算子 → eager 通用路径（CPU/慢速实现）

路径① QuantizedTensor 承载（int8_tensorwise/convrot/GGUF/svdquant…）
量化算子 → comfy-kitchen(xpu backend) 分发壳 → omni_xpu_kernel 原生 kernel

路径② 普通张量承载（OmniXPU adapter patch：norm/FP8/INT8-FFN/attention）
模型计算 → 直连 omni_xpu_kernel 原生 kernel（不经 kitchen）
```

**为什么路径① 必须经过分发壳**（不能直接"量化算子 → kernel"）：

```text
量化权重以 QuantizedTensor（comfy-kitchen 定义的数据结构）承载，
scale/zero_point/group 等量化元数据封装在内部；
omni_xpu_kernel 的算子只认原始 tensor（x / weight / weight_scale / bias），
不认识 QuantizedTensor 对象
→ kitchen 层负责：解包元数据 + registry 按 capability 约束（dtype/形状）选 backend
→ 约束不匹配时回落 eager（CPU 慢路径）
```

> 补充：**xpu backend 是纯薄壳**——`backends/xpu/rope.py` 整个文件靠一句 `from omni_xpu_kernel import rotary`；`int8_linear` 非编译路径直接 `return _int8.int8_linear(...)`（`_int8 = omni_xpu_kernel.int8`）。零计算、零重写，实际算的 100% 是 omni_xpu_kernel。

三个组件边界一目了然：

```text
omni_xpu_kernel    = 计算方 —— SYCL/ESIMD 内核（norm/rotary/int8/fp8/gguf/svdquant）
comfy-kitchen(xpu) = 分发壳 —— QuantizedTensor 解包 + registry 选路，零计算
ComfyUI-OmniXPU    = 接线方 —— 启动自动 patch 模型层；adapter 直连路径的发起者
```

**实测效果**（Arc B580，Krea2 GGUF Q4_0，8 步）：

| 配置                     |      每步耗时 |          提升 |
| ---------------------- | --------: | ----------: |
| 不优化（KJNodes 加载）        | 4.00 s/it |           — |
| 三件套（UnetLoaderGGUF 加载） | 2.50 s/it | **快 37.5%** |


### 稳定：comfy-aimdo XPU（DynamicVRAM）

原理：显存贴满时，把不活跃的模型权重"换页"到系统内存（VBAR fault/驱逐），需要时再调回，避免 OOM。

> ⚠️ **20260912 起更换为 provider 架构**：XPU 实现不再覆盖官方 `comfy_aimdo` 包，而是作为独立发行 `comfy-aimdo-xpu-runtime` 与官方包**精确配对**。好处是**升级 ComfyUI 不再互相覆盖**；代价是版本必须严格对齐（provider 内部写死了可接受的官方版本）。
>
> → 安装方式、前置条件与排错见[第三部分第 6 节](#6-comfy-aimdo-xpu-安装选装)。

---

## 第三部分：安装

### 0. 不熟悉命令行？让 AI 助手帮你装

如果你不想手动执行命令、改配置文件，**最简单的方式**：

> 把本文件夹（含本指南和全部安装包）直接交给一个 AI 助手（如 WorkBuddy / 其他支持读取本地文件的 agent），对它说：**"请阅读《Intel GPU 的 ComfyUI 系统优化指南-20261130.md》，按我的显卡（A770 或 B 系列）帮我完成安装、配置和验证。"**

AI 助手会替你完成以下全部工作：

- 读取本指南 + 检查你的环境（显卡型号、torch 版本、ComfyUI 版本）
- 安装对应的 kernel wheel（按 A/B 系列选对版本）
- 部署 OmniXPU 节点 / GGUF-XPU 节点到 `custom_nodes\`
- 修改启动 bat 的环境变量（按你的显卡选对一组）
- 按第四部分的清单验证是否生效
- 跑一次 `check_provider_alignment.py`，确认三个组件版本对齐

> 💡 前提：AI 助手需要能访问本机文件（WorkBuddy 等桌面助手支持）。装完如有报错，直接把错误日志贴给助手即可。

### 1. 环境要求

| 项       | 要求                                                                                               |
| ------- | ------------------------------------------------------------------------------------------------ |
| 显卡      | **B 系列**：Arc B580 / B60 / B70（BMG 架构）<br />**A 系列**：Arc A770（DG2 架构）——本版**两线文件都带**，装各自子目录的那份（A770 见 2.1 / 3.1）                          |
| 操作系统    | Windows 10/11 64 位                                                                               |
| 硬件平台    | **x64**（本包 kernel wheel 的 tag 是 `cp313-cp313-win_amd64`，ARM64 装不上）                               |
| Python  | **3.13**（3.12 装不上——wheel 的 `cp313` tag 是硬约束）                                                     |
| PyTorch | **2.15.0+xpu**（ComfyUI XPU 版自带；`torch.version.xpu` 应为 `20260101`）                                |
| ComfyUI | **0.46.x**（本版实测 0.46.3；pin 为 `comfy-kitchen==0.2.41` / `comfy-aimdo==0.6.0`）                     |
| 显卡驱动    | Intel Arc 最新驱动                                                                                   |
| oneAPI  | **仅编译需要**；runtime 不需要（本包 wheel 已自带 `dnnl.dll` 与全部 `.pyd`）                                             |

**先确认环境**（命令行执行）：

```text
python -c "import torch; print(torch.__version__, torch.xpu.is_available())"
:: 应输出: 2.15.0+xpu True
```

### 1.1 oneAPI runtime 三包（2026.2）—— 本版必读

本版**双线**（B 系列 bmg / A770 dg2）的 kernel 与 aimdo 全部用 **oneAPI 2026.2** 编译。用户端如果还停在更早的 runtime（`2026.1.2`），加载 `_C` 时会直接失败。

**升级命令**（把 `<ComfyUI根>` 换成你自己的路径）：

```text
"<ComfyUI根>\python\python.exe" -m pip install --no-deps intel-sycl-rt==2026.2.0
"<ComfyUI根>\python\python.exe" -m pip install --no-deps intel-cmplr-lib-ur==2026.2.0
"<ComfyUI根>\python\python.exe" -m pip install --no-deps intel-cmplr-lib-rt==2026.2.0
```

**三条必须都装，缺一条都起不来。** 这不是保守说法，是实测出来的：

| 已升的包 | `torch.xpu.device_count()` 的结果 |
|---|---|
| 只升 `intel-sycl-rt` | 崩（`torch/xpu/__init__.py` 里 access violation） |
| 再补 `intel-cmplr-lib-ur` | **仍然崩** |
| 再补 `intel-cmplr-lib-rt` | ✅ `[1, 1, 1]` 通过 |

原因：三包各自提供不同的 runtime 组件 —— `intel-sycl-rt` 提供 `sycl9.dll` 等 7 个 SYCL runtime 库（落在 `python/Library/bin/`），`intel-cmplr-lib-ur` 提供 Unified Runtime 的 loader，`intel-cmplr-lib-rt` 提供 `libmmd.dll` 与 **`ur_adapter_level_zero_v2.dll`**。前两包齐了以后**静态符号 87/87 全部满足**，看起来"应该能跑"，但真正缺的是第三包里的 L0 adapter —— **静态符号全对、runtime ABI 不兼容**，这就是它难查的原因。

**执行的三个硬要求**：

- ⛔ **三条命令之间不要启动 ComfyUI、不要 `import torch`**。中途启动会让 DLL 以旧版驻留，后面的升级不生效。
- ⛔ **不要用 `pip install -U torch` 来"顺手升级"**。torch 的 XPU 包把 `intel-sycl-rt==2026.1.2` 写在依赖里，`-U` 会把三包**静默拉回 2026.1.2**，白做一遍。
- ✅ 装完 `pip check` 会报依赖冲突（torch 声明要 2026.1.2，你装了 2026.2.0）—— **这是预期行为，忽略即可**，不要为了消掉它去降版本。

**核对装好了**：

```text
"<ComfyUI根>\python\python.exe" -m pip list | findstr /I "intel-sycl-rt intel-cmplr"
:: 应输出三行，版本均为 2026.2.0
```

```text
"<ComfyUI根>\python\python.exe" -c "import torch; print([torch.xpu.device_count() for _ in range(3)])"
:: 应输出: [1, 1, 1]
```

> 💡 **装错的典型症状**：`OSError: [WinError 126]`、或 `0xc0000139`（找不到指定的入口点）、或 `_C.cp313-win_amd64.pyd` 加载失败。看到这些先查三包版本，**别去怀疑显卡驱动**。
>
> 📌 **这层依赖是单向的**：2026.2 编译的组件**必须**配 2026.2.0 runtime；而 2026.1.2 编译的旧组件配 2026.2.0 runtime**反而没问题**。所以"升 runtime"永远安全，"升组件"才需要同步升 runtime。

**再确认一个容易忽略的点：`pyzes` 必须不存在**

```text
python -c "import pyzes" 2>&1 | findstr ModuleNotFoundError && echo OK
:: 应输出一行含 ModuleNotFoundError 的内容 + OK
:: 若命令无输出（即 import 成功），请立刻执行：python -m pip uninstall -y pyzes
```

> ⚠️ **为什么要卸它**：`pyzes` 是 Level Zero Sysman 的第三方 Python 绑定。torch **只在 Linux 上**声明这个依赖，Windows 上却仍会尝试使用它；而它内置的 Windows DLL 候选路径已经过时，会导致 `device_count()` 第二次调用崩掉，进而让 ComfyUI 在**导入阶段直接起不来**（详见 6.10）。卸载它没有任何功能损失。

**确认 device_count 稳定**（必须连调多次，它第一次必然成功）：

```text
python -c "import torch; print([torch.xpu.device_count() for _ in range(3)])"
:: 应输出: [1, 1, 1]
```

### 2. omni_xpu_kernel 安装

> **内核 wheel 按显卡系列区分，选你对应的那个，不要混装。**

> ⚠️ 官方版本内核也支持 Panther Lake H, 新一代酷睿 Ultra 200 系列集显，但必须在集显环境下编译才可使用，不能直接用下方内容

#### 2.1 A770 显卡安装（社区 fork，dg2）

A 系列官方原版不支持，使用社区维护者 Blackwood416 的 dg2 内核。同架构 A750 可能会报错。

> 🔄 **后续升级**：从这个项目找更新包 → <https://github.com/Blackwood416/omni-xpu-kernel>

**安装文件**（本包 `A770(dg2)/` 目录）：

```
omni_xpu_kernel-0.2.0b3+torch215.dg2.1-cp313-cp313-win_amd64.whl
SHA256: 8665F1DB1E9A5A82C1E2C6FF950FF8CA2A40C960592642F97EEA866E2EEFC2CD
        27,260,501 B / 112 条目
        （torch 2.15.0+xpu 重打；社区 fork 独立源码树；含 dg2 专用 convrot 量化与
          s8u4 GEMM 源文件、6 个 DG2 DPAS 注意力内核头；内置 dnnl.dll 77 MB）
```

**安装方法**：

```text
python -m pip install omni_xpu_kernel-0.2.0b3+torch215.dg2.1-cp313-cp313-win_amd64.whl
```

> ⚠️ **这个 wheel 只认 Python 3.13 + PyTorch 2.15.0+xpu + DG2（Arc A770）。** torch 2.13 / 2.14 与 2.15 的 **C++ ABI 不兼容**，装错版本 `_C` 直接加载失败（不是"跑慢"，是 import 就报错）。**旧构型对照**：torch 2.14 栈请用 20261026 版包的 `0.2.0b3+torch214.dg2`；torch 2.13 栈只有 `0.2.0b1+torch213.dg2.2`。

**与 bmg 那份的实质差异**（同一个 `0.2.0b3` 基版本，但是**两棵不同的源码树**，实读核对）：

| 项 | A770（dg2） | B 系列（bmg） |
|---|---|---|
| 文件 / 体积 | `…+torch215.dg2.1-…whl`（112 条目 / 27,260,501 B） | `…+torch215.bmg-20261130.g6e05bcfa.oneapi262-…whl`（109 条目 / 28,652,979 B） |
| 源码树 | 社区 fork（**独立发版、独立维护**） | `intel/llm-scaler` 官方 |
| 注意力原生件 | `lgrf_uni/lgrf_sdp*.pyd`（ESIMD/DPAS 侧车，1,158,656 B） | `cute/cute_fmha_torch*.pyd`（CUTE FMHA）+ sol_attn 一族 |
| fork 专属内容 | `csrc/int8_convrot_quant_dg2.cpp`、`csrc/onednn_s8u4_gemm.cpp`、6 个 `flash.attn.b.mha.dg2*.h` | 无（换成 9 个 `cute/sol_attn_*` 源文件与头） |
| `supports_*` 能力位 | **16 项**（缺 `supports_group_norm_stats3d`） | **17 项** |
| 构建溯源 | **无** `_build_info.py`，文件名也无 build tag | 有 `_build_info.py`，文件名带 `20261130.g6e05bcfa.oneapi262` |

> ⚠️ **A770 少的那一项是 `supports_group_norm_stats3d`**：comfy-kitchen 0.2.41 里依赖这项能力的 3D group-norm VAE 提速会回落 eager（**按能力门控推断，未在 A770 实机复测**）。这是社区 fork 尚**未跟进**的算子，**不是安装错误**，等它出新版即可。
>
> 📌 **所以 2.2 里那条 `_build_info` 命令在 A770 上跑不了**（文件不存在）。A770 查版本用：

```text
python -c "import omni_xpu_kernel as o; print(o.__version__, o.__xpu_target__)"
:: 应输出: 0.2.0b3+torch215.dg2.1 dg2
```

> **A770 的能力位自查**（应为 16 项全 True）：

```text
python -c "import omni_xpu_kernel as o; n=[x for x in dir(o.kitchen) if x.startswith('supports_')]; print(len(n), '项; False:', [x for x in n if not getattr(o.kitchen,x)()] or '无')"
:: 应输出: 16 项; False: 无
```

**版本号提示**：A770 线本版为 **`0.2.0b3+torch215.dg2`**（`dg2` 目标、**无构建号**），B 系列线为 `0.2.0b3+torch215.bmg`（`bmg` 目标、带 `20261130.g6e05bcfa.oneapi262`）——两条线**后缀不同、独立发版、不保证同步**。区分两条线**看 `torchNNN` 与 `dg2`/`bmg` 后缀，不要看 `bN` 数字**。`dg2` 目标另有 `a770` / `arc-a770` 别名。

**一个容易踩的坑（缺 `pi_level_zero.dll`）**：A770 的 wheel 在启动时导入 `sycl9.dll`、`dnnl.dll`、`torch_xpu.dll`、`c10_xpu.dll`。torch 的 XPU pip 包会自动拉齐 SYCL / Unified Runtime 全家（`intel-sycl-rt`、`intel-cmplr-lib-ur`…），**但一个残缺的 oneAPI 安装如果缺 `pi_level_zero.dll`，`_C` 会加载失败**。ComfyUI 便携版环境已满足这一条，**不需要单独装 oneAPI**。

#### 2.2 B 系列显卡安装（官方支持，bmg）

> 说明：bmg wheel 覆盖整个 BMG 系列（B580/B60/B70），内核在启动时自动识别显卡型号。

> 🔄 **后续升级**：B 系列官方内核来自 llm-scaler-omni 项目 → <https://github.com/intel/llm-scaler/tree/main/omni/omni_xpu_kernel>

- 安装文件（本包 `B系列(bmg)/` 目录）：

```
omni_xpu_kernel-0.2.0b3+torch215.bmg-20261130.g6e05bcfa.oneapi262-cp313-cp313-win_amd64.whl
SHA256: 70978300E829371033555FCB3C1A73DFC60D6EF65731ED5B107A426DBA3343F3
        28,652,979 B / 109 条目
        （20261130 全量重编：torch 2.15.0+xpu / CUTE + BMG AOT / 含 #796 FP32 D72
          vision attention / 内置 dnnl.dll 77 MB）
```

- 安装方法：

```text
python -m pip install omni_xpu_kernel-0.2.0b3+torch215.bmg-20261130.g6e05bcfa.oneapi262-cp313-cp313-win_amd64.whl
```

**文件名里那串 `20261130.g6e05bcfa.oneapi262` 是什么？**

它是 **PEP 427 build tag**，由维护者加的构建标记：`20261130` = 编译日期，`g6e05bcfa` = 源码 commit 前 8 位（= 含 #796 的那次提交）。加上它是因为**上游长期不改版本号**（一直是 `0.2.0b3`），不加标记的话每次重编的产物都同名、互相覆盖，事后分不清是哪次编的。

> ✅ 它**只影响文件名**：`pip` 解析出的版本仍是 `0.2.0b3+torch215.bmg`，包内 `dist-info` 目录名不变，所以 6.3 的版本核对命令照常用。

**装完后可以查这份产物是何时、用哪套工具链编的**：

```text
python -c "from omni_xpu_kernel._build_info import BUILD_INFO as B; print(B['build_tag'], B['torch_version'], B['onednn'])"
:: 应输出: 20261130.g6e05bcfa.oneapi262 2.15.0+xpu 2026.2
```

**装完核对能力位**（应为 17 项全 True）：

```text
python -c "import omni_xpu_kernel as o; n=[x for x in dir(o.kitchen) if x.startswith('supports_')]; print(len(n), '项; False:', [x for x in n if not getattr(o.kitchen,x)()] or '无')"
:: 应输出: 17 项; False: 无
```

> ⭐ **`supports_group_norm_stats3d` 在 20261031 版就已补齐，本版保持不变** —— `supports_*` 仍为 17 项全 True。20261026 及更早的 kernel 缺这个符号，导致 comfy-kitchen 0.2.41 的 VAE 提速项一直走 eager 回退；本版继续带着它，这条链路不会再退回去。

### 3. ComfyUI-OmniXPU 安装

#### 3.1 A770 用户

> 🔄 **A770 节点后续升级**：从这个项目找更新包 → <https://github.com/Blackwood416/ComfyUI-OmniXPU>

**安装**

解压**本包 `A770(dg2)/` 目录**的 `ComfyUI-OmniXPU.dg2-20261130.zip` 到 `ComfyUI\custom_nodes\`（解压后即得 `ComfyUI-OmniXPU` 文件夹）  
重启 ComfyUI 后自动加载（日志出现 `[OmniXPU]` 即成功）。

```
ComfyUI-OmniXPU.dg2-20261130.zip
SHA256: 4B7947116356BB1FC5E66F9A426BE9E2F66D65061235217EC0E8704BD978778F
        184,141 B / 74 个文件 / 35 个 Component / CRLF 0 个
        （含 vendor/kitchen 内置厨房后端 + 自测脚本 + UPSTREAM_README.md）
```

**它自带厨房后端，不需要再装 kitchen provider**

ComfyUI 0.46.x 的 `requirements.txt` 固定 `comfy-kitchen==0.2.41`，而**官方 PyPI 包不含 XPU 后端**（只有 `ascend` / `cuda` / `eager` / `hip` / `triton`）。这份插件在 `vendor/kitchen/` 里内置了同一套后端（钉 `xiangyuT/comfy-kitchen-xpu@3a5728c`），**插件 import 时**把官方包缺的那 5 组模块 graft 进 `comfy_kitchen`，并把 `xpu` 提到 registry 分发优先级第一位：

```text
[OmniXPU] Kitchen XPU backend grafted onto comfy-kitchen 0.2.41: 14 modules, … capabilities
[OmniXPU] Kitchen backend priority: ['xpu', 'ascend', 'cuda', 'triton', 'eager']
```

> 📌 **官方 0.2.41 上 graft 依然会打**：插件里的门槛是 `patches/kitchen_backend.py` 的 `REQUIRED_KITCHEN = (0, 2, 40)`，`0.2.41 >= 0.2.40` 成立（已读插件源码核对）。它做的是「官方包缺哪几个模块就补哪几个」，与具体版本号无关。

| 场景 | 行为 |
|---|---|
| 没装 kitchen provider（**推荐**） | 走 vendor graft，两组件（内核 + 插件）即可 |
| 装了 `comfy_kitchen_xpu_runtime-0.2.41` | graft 检测到已有 xpu 后端 → **自动跳过**，改走正式 provider 分发层（两者不打架） |
| `comfy-kitchen` 低于 0.2.40 | graft 跳过 → 厨房加速整体不可用，但**不崩** |
| 想回到原版行为 | `set OMNIXPU_KITCHEN_GRAFT=0` |

> 📌 **为什么还要动优先级**：只注册后端、不置顶优先级是**无效**的——registry 仍按 `ascend → cuda → triton → eager` 分发，日志里 `available: True` 一切正常，实际全是 eager 在干活。作者在 A770 上实测这一项要命：**1.010 → 1.128 s/it**（白丢约 12%），而且**不报任何错**。这段置顶逻辑是本版 dg2 插件里最关键的一处修复。

**A770 的启动文件（bat）相关设置**

在启动 bat 的 `python main.py ...` 之前加入环境变量：

```text
:: OMNIXPU加速相关（A770 / dg2）

:: ① MiniMax H3 必设：不设会在第 3 个 attention stage 报 DEVICE_LOST
set UR_L0_USE_IMMEDIATE_COMMANDLISTS=1

:: ② 注意力后端：保持注释即为默认 torch（不 patch，最稳）
::    A770 的 ESIMD/DPAS 侧车需显式开启；auto 永不自动选 ESIMD
::    仅建议 D128 长序列 / H3 类负载开启（实测判据见下方表格）
:: set OMNI_ATTN_BACKEND=esimd
```

再给 `python main.py` 那行加上 aimdo 开关（可选，见第三部分第 6 节）：

```text
python main.py --enable-dynamic-vram ...
```

> 💡 **不需要写 `OMNIXPU_ENABLE=1` / `OMNIXPU_ATTENTION=1`**——这些适配器**默认就是开的**，写 `=1` 是空操作（只有 `=0` 才有意义，用于关闭）。A770 的完整开关表见 6.9。

**要不要开 ESIMD？先看判据**（A770 实测，D=128 / FP16 / H=32，驱动 32.0.101.8860）：

| 形状 / 场景                                | 谁更快       | 实测（ESIMD vs PyTorch SDPA）                                            |
| -------------------------------------- | --------- | -------------------------------------------------------------------- |
| D128，q_len == 2048 或 ≥ 4096            | **ESIMD** | L2048 2.75 vs 3.29 ms · L4096 8.8 vs 12.6 ms · L8192 34.7 vs 41.4 ms |
| D128，q_len ∈ [1024,2048) 或 (2048,4096) | **torch** | ESIMD 慢 1.1–1.6×                                                     |
| D64 形状（如 FP16/D64）                     | **torch** | ESIMD 只有 0.57–0.92×                                                  |
| H3 大形状 (1,20683,56,128) BF16           | **ESIMD** | 405–410 vs 431–451 ms                                                |

> 判据已经写进 adapter：**ESIMD 不赢的契约会自动回退 PyTorch SDPA**，所以开了不会崩，但也拿不到收益。想省心就保持默认（不开）；主跑 H3 / D128 长序列再开。

#### 3.2 B 系列用户

> 🔄 **B 系列节点后续升级**：官方节点来自 llm-scaler-omni 项目 → <https://github.com/intel/llm-scaler/tree/main/omni/ComfyUI-OmniXPU>

**安装**

解压**本包 `B系列(bmg)/` 目录**的 `ComfyUI-OmniXPU.bmg-20261130.zip` 到 `ComfyUI\custom_nodes\`（解压后即得 `ComfyUI-OmniXPU` 文件夹）  
重启 ComfyUI 后自动加载（日志出现 `[OmniXPU]` 即成功）。

**B 系列启动文件（bat）相关设置**

在启动 bat 的 `python main.py ...` 之前加入环境变量（**按你的显卡选一组**）：

```text
:: OMNIXPU加速相关（B系列 / bmg）
set OMNIXPU_ENABLE=1
set OMNIXPU_DEBUG=0

:: 注意力后端：默认 CUTE FMHA（b2 内核起支持，长序列自注意力更快，
::   d128/H3/Wan 形状自动命中，其余自动回退 torch SDPA）
set OMNI_ATTN_BACKEND=cute

:: 手动强制回退 PyTorch SDPA（仅故障排查 / A/B 对比 / 低版本内核时用）：
:: set OMNI_ATTN_BACKEND=torch
```

#### 3.3 通用启动文件思路（可选）：bat 自动判定显卡，走对应分支

上面 A770 与 B 系列是两套手动变量（B 系列 `cute`；A770 默认 `torch`、要提速再开 `esimd`），分享或换机时容易配错。更省心的做法是把它合并成**一份通用启动 bat**：启动开头先检测显卡型号，按结果自动设置对应的一组变量，一套文件通吃：

- **判定方式**：bat 里调 PowerShell 读显卡型号（WMI `Win32_VideoController`），按名称特征分流——`Arc B5xx`（如 B580）→ **bmg**；`Arc A3xx–A7xx`（如 A770）→ **dg2**；两者都不匹配（核显 / 其他 / 未知）→ **兜底**。
- **各分支动作**：bmg → 设上面 B 系列那组（`OMNI_ATTN_BACKEND=cute` 等）；dg2 → 设 `UR_L0_USE_IMMEDIATE_COMMANDLISTS=1`（ESIMD 按需再开）；兜底 → 保留 `UR_L0_USE_IMMEDIATE_COMMANDLISTS=1`（无 Level Zero 设备时被忽略，无副作用）、**不设** `OMNI_ATTN_BACKEND`（即保持默认 torch SDPA、不打 attention 补丁，最保守、不会出错）。
- **效果**：A770 / B 系列 / 其他显卡用户拿到同一份 bat 都能直接跑，无需手工改型号；检测不到时自动走兜底而不是报错；想固定某档也可手动指定、跳过检测。
- 提示：完整实现代码段较长，需要时可按此思路自行扩展启动 bat（或参考维护者发布的示例 bat 中的 GPU 分支段）。

### 4. ComfyUI 原生稀疏注意力（Model Sparse Attention，选装，**仅 B 系列用户**）

> ⚠️ **本版起不再提供 `ComfyUI-SolAttn` 插件包。** ComfyUI 0.35.0+ 已**内置**稀疏注意力节点；上游（intel/llm-scaler）已把旧的 `ComfyUI-SolAttn_xpu` 自定义节点与 **Patch Sol-Attn** 工作流入口**标记为 deprecated**。
>
> 分工是：**ComfyUI 拥有节点、模型 patch、稀疏选择与 MiniMax-H3 布局**；ComfyUI-OmniXPU 让合格的 XPU 调用得以进入；Kitchen 负责分发；`omni_xpu_kernel` 提供原生算子。**不再需要**独立 Sol 节点、Triton 安装，或 `SOL_ATTN_XPU_EXPERIMENTAL=1` 开关。

> ⚠️ **仅限 B 系列（BMG）**：底层仍是内核的 `cute.sol_attn` 算子，**A770（DG2）不支持**（A770 用户请跳过本小节）。

**稀疏注意力是什么**：训练无关的稀疏注意力——只计算部分 token 对，加速**长序列**自注意力（高分辨率生图 / 长视频 / H3 等）。不匹配的注意力形状自动回退 dense（安全）。

#### 4.1 用哪个节点、怎么接线

在节点搜索里找 **Model Sparse Attention**（分类 **model/patch**，API class ID `BlockSparseAttention`）。

1. 从模型自带的维护模板起步，加载匹配的 diffusion model / text encoder / VAE。
2. **先**接模型 LoRA 与采样 / shift 节点。
3. **再**加 **Model Sparse Attention**，把它的 `model` 输出接到 sampler / guider 的模型输入。
4. 选定 method 并**显式设置参数**；模板原有的 conditioning / latent / 输出连线保持不动。

MiniMax-H3 的模型路径：

```text
Model loader → 可选模型 LoRA → MiniMaxH3SigmaShift
             → Model Sparse Attention → guider/sampler
```

> 稀疏节点是**按传入模型的采样配置**换算 start/end 百分比的，所以 **shift 必须在稀疏节点之前**。要跑 dense 对照，就把稀疏节点旁路掉、把未 patch 的模型直接接给 guider/sampler（用基座模型的 dense 配方比对；在 VSA 权重上关掉稀疏节点同时也会去掉它学到的 coarse 分支）。

#### 4.2 三种方法的配方（完整配方，不是可互换的内核开关）

以下为 MiniMax-H3 在 864×480 与 1344×768、5 秒输入上验证过的起始配置：

| 设置                              | SOL                        | SLA                                   | VSA                                               |
| ------------------------------- | -------------------------- | ------------------------------------- | ------------------------------------------------- |
| UI `method` / API `selection`   | `sol-attn`                 | `sla`                                 | `vsa`                                             |
| 模型                              | MiniMax-H3 基座              | 基座 + 匹配的 Turbo-SLA LoRA（strength 1.0） | 匹配的 FastH3 VSA checkpoint（含 learned coarse gates） |
| 步数                              | 20                         | 4                                     | 4                                                 |
| 采样器 / 调度器                       | `res_multistep` / `simple` | `euler` / `simple`                    | `euler` / `simple`                                |
| 引导                              | `BasicGuider`（单条件）         | `BasicGuider`（单条件）                    | `BasicGuider`（单条件）                                |
| 视频 / 音频 shift                   | 12 / 3                     | 6 / 3                                 | 12 / 3                                            |
| 选择参数                            | `tau=1.3`                  | `keep_percent=15.0`                   | `keep_percent=10.0`                               |
| `start_percent` / `end_percent` | 0.2 / 1.0                  | 0.0 / 1.0                             | 0.0 / 1.0                                         |
| `extra_tokens`                  | 256                        | 256                                   | 0                                                 |
| `sink_conditioning`             | `exact_kv_and_rows`        | `exact_kv_and_rows`                   | VSA 原生前缀处理                                        |
| `min_tokens`                    | 12288                      | 12288                                 | 12288                                             |
| `dense_blocks`                  | 空                          | 空                                     | 空                                                 |


**权重怎么选**

- **SOL**：自适应阈值、**无需稀疏训练**。`tau` 越大越稀疏，但它是阈值**不是精确保留比例**。
- **SLA**：必须配**为它训练过的权重**——`minimax_h3_fl2v_turbo_4step_v0.1_768p_sla_comfyui_bf16.safetensors`（放 `models/loras`）+ `minimax_h3_fl2va_pruned_int8_convrot.safetensors`。
- **VSA**：必须配**匹配的 FastH3 checkpoint**（含 `to_gate_compress` 层；**只报 missing-gate 警告 ≠ 配置成功**）。实测的 INT8 转换件：`minimax_h3_fastvideo_vsa_datafree_1300step_4step_int8_convrot.safetensors`，放 `models/diffusion_models`。
- ⚠️ **不要**在任意 dense 权重上选 SLA / VSA 只为压步数。

**参数含义与易错点**

- `keep_percent` 单位是**百分比**：15% 要写 `15.0`，不是 `0.15`。
- VSA 用 4×4×4 视频立方体、**忽略 `extra_tokens`**（保持 0）；它的原生前缀处理与 sink 选择器相互独立。
- SOL / SLA 的音视频配方保持 `sink_conditioning=exact_kv_and_rows`。
- 序列长度由**实际输入**推导；**短于 `min_tokens`、被排除的 block、以及稀疏窗口外的步，仍然走 dense**（这是预期行为，不是没生效）。
- 节点默认窗口从 0.2 起、默认 SLA keep 是 10% —— 上面训练过的配方要显式设成表里的值。

#### 4.3 从旧工作流迁移（4 步）

1. 先**备份**原工作流；把 **Patch Sol-Attn** 换成 **Model Sparse Attention**，按 4.1 重连模型路径。⚠️ 旧节点 ID 与保存的 widget 列表**不自动兼容**。
2. 老 SOL 配方选 `method=sol-attn`，逐项复核 `tau` / 稀疏窗口 / `min_tokens` / sinks / augmentation。⚠️ **不要**搬运旧的 CUDA 向 widget（`int8_qk`、`use_tma`）——原生后端自己选实现。**输出不承诺等价。**
3. 迁移完把旧插件**移出** `custom_nodes`（备份放到该目录之外），并**删掉**启动 bat 里遗留的 `SOL_ATTN` / `SOL_ATTN_XPU_EXPERIMENTAL` 设置。
4. 重启 ComfyUI，用迁移后的工作流实跑一段验证。

#### 4.4 确认稀疏真的在跑

- `OMNIXPU_ENABLE` 与 `OMNIXPU_SPARSE_ATTENTION` 保持开启（**两个默认都开**）；**OmniXPU Status** 节点应报 `sparse_attention_adapter` applied。注意把 `OMNIXPU_SPARSE_ATTENTION=0` 只是关掉 XPU 资格适配器，**它不是一个方法选择器**。
- 首次运行把稀疏节点的 `verbose` 打开，去 `BlockSparseAttention` 日志里看究竟是"稀疏执行"还是"为何仍是 dense"；**窗口外的 dense 调用是预期**。
- 节点找不到 → 查 ComfyUI 版本与内置节点 import 日志；adapter 被 skipped → 查配套的 Kitchen provider 与原生稀疏 API 是否完整（上游资格契约若再变，可能还要更新 adapter）。
- ⚠️ **只看节点导入成功不算数**——要整段输出画面连贯、尺寸 / 时长符合预期、音频可用，才算过。

> 📄 上游权威说明：`omni/docs/SPARSE_ATTENTION.md`（llm-scaler 仓库内）。

### 5. ComfyUI Kitchen XPU 安装（选装；provider 架构）
> 🔄 **后续升级**：从这个项目找更新包 → https://github.com/xiangyuT/comfy-kitchen-xpu

> ⚠️ **provider 架构说明**：kitchen 走 **xiangyuT provider 架构**——官方 `comfy-kitchen` 由 ComfyUI `requirements.txt` 自动安装（官方 PyPI 版，不含 xpu 后端），XPU 实现打包为独立 **provider 发行 `comfy_kitchen_xpu_runtime`**，由 ComfyUI-OmniXPU 启动时（prestartup）按契约路由激活。**不再互相覆盖，与 ComfyUI 依赖管理兼容**。

> ⚠️ **本版为 0.2.41，必须配 ComfyUI 0.46.x**：ComfyUI 的 `requirements.txt` 固定官方 `comfy-kitchen==0.2.41`，provider 内部写死了可接受的版本（`compatible_versions: ["0.2.41"]`）。**三方必须同时对齐**：ComfyUI 的 pin ↔ 官方包版本 ↔ provider 锚。若你的 ComfyUI 不是 0.46.x（官方包不是 0.2.41），请勿使用本 provider，否则会在启动日志看到 `compatible_versions` 不匹配的拒绝提示（见第四部分）。

> kitchen **不分显卡系列**：provider wheel 本版位于 **`B系列(bmg)/`**（**本版起从包根目录移入**），manifest 里 `xpu_targets: ["bmg", "dg2"]`，两种架构都认——所以 **A770 也能装同一份**（`A770(dg2)/` 里没有单独的 kitchen 包）。但 A770 **默认不需要**它，见下一条；官方 comfy-kitchen 由 ComfyUI 自动装好，无需手动处理。

> 💡 **A770 说明：不必装这个 provider**。A770 的插件（`ComfyUI-OmniXPU.dg2-20261130.zip`）已经把同一套 XPU 后端**内置在 `vendor/kitchen/`**（钉 `xiangyuT/comfy-kitchen-xpu@3a5728c`），插件 import 时 graft 进官方 `comfy_kitchen` 并把 `xpu` 提到分发优先级第一位（见 3.1）。装了本 provider 也不会冲突：graft 检测到已有 xpu 后端后**自动跳过自己**，改走正式分发层。所以对 A770 而言，**provider 是可选项**——先用插件自带的，发现版本跟不上了再换 provider。

**安装方法（装 provider wheel）**

```text
python -m pip install comfy_kitchen_xpu_runtime-0.2.41-20261111.oneapi262-py3-none-any.whl
```

**生效前提**：ComfyUI-OmniXPU 为 20261130 版（含 `runtime_bootstrap.py`，本包已带）+ 官方 comfy-kitchen 0.2.41（ComfyUI 0.46.x 自动装好）；安装后 **重启 ComfyUI**，启动日志出现 provider active（bootstrap 路由）即生效。

> 🔄 **上一次打包（20261111，对齐 ComfyUI 0.45.2）；本版沿用同一份，未重打**：fork revision `3b476408` → **`bf4392731fd6f1c602488834a0fd9e8051405093`**（merge 上游 kitchen **0.2.41**，零冲突），对应官方 `comfy-kitchen 0.2.41`；`torch_version` 仍是 **`2.15.0+xpu`**；`xpu_targets` 仍为 **`["bmg", "dg2"]`**（架构无关的纯 Python 包）。
>
> 📌 **0.2.41 在 XPU 侧只改了一个文件**：`backends/xpu/w4a8_int8.py`（+33 / −5）。内容是给 **W4A8（INT4 权重）decode 的 1–8 行小批量**加一条预量化快路径 —— 满足条件时不再先把 INT4 反量化成 INT8 权重，而是直接调 `_int8.w4a8_linear_prequantized(...)`。⚠️ **它现在会硬性校验 kernel 是否导出这个符号**：缺 `supports_w4a8_linear_prequantized()` 或返回 False 时**直接抛 `RuntimeError`**（不是静默回退）。本版 kernel `0.2.0b3+torch215.bmg-20261111` 已导出该符号（实测 `supports_w4a8_linear_prequantized() → True`），两边配套、不会触发；但顺序要求更硬了 —— **必须先装本版 kernel wheel，再装本 provider**（provider 的 decode/stats 路由同样仍依赖 kernel 新暴露的算子，含 `group_norm_stats3d`）。

> 💡 kitchen provider 起，`sol_attn`（内核 CUTE sidecar）也纳入 kitchen 分发——即 ComfyUI **原生** Model Sparse Attention 的 `sol-attn` 方法可以在 kitchen 这一层被调度（见第 4 节）。


**ComfyUI 内核升级后还会失效吗？——不会自动跟随，但也不会崩**

provider 架构下官方版与 XPU provider 各司其职，升级 ComfyUI 内核**不会**把 provider 冲掉；但 ComfyUI 抬高了 `comfy-kitchen` 的 pin 时，**版本三角会被打破**：provider 的版本锚不匹配 → 启动日志打印明确拒绝 → **XPU 路由回落 PyTorch 慢路径（不崩，只是变慢）**。此时需要安装与新官方包版本对齐的新 provider（联系包提供者）。

**若升级后发现 xpu 路由未生效**：确认 provider 已装（`pip show comfy-kitchen-xpu-runtime`）+ 官方包版本与 provider 锚一致（0.2.41）+ OmniXPU 为 20261111 版 + 重启 ComfyUI。




**不安装 ComfyUI Kitchen XPU 的损失**

| 路径 | 没有 kitchen 时 |
|---|---|
| norm（RMSNorm/LayerNorm） | ✅ 不受影响（OmniXPU 直连内核） |
| FP8 GEMM / INT8 FFN | ✅ 不受影响（直连） |
| **GGUF 解包**（Q4_0/Q8_0） | ❌ 回落 eager，**丢失 ~37% 的加速** |
| rms_rope / convrot 等通用量化算子 | ❌ 回落 eager |


**结论**：只跑 FP16/FP8 模型可不装；**跑 GGUF 量化模型收益最大**（~37%），但需接受"每次内核升级要重新合并/patch/安装"的维护成本——收益与成本请自行权衡。


### 6. comfy-aimdo XPU 安装（选装）
> 🔄 **A770（DG2）后续升级**：从这个项目找更新包 → https://github.com/Blackwood416/comfy-aimdo-xpu
>
> 🔄 **B 系列（BMG）后续升级**：从这个项目找更新包 → https://github.com/xiangyuT/comfy-aimdo-xpu/

> ⚠️ **20260912 起改用 provider 架构**：**不再**用 `deploy.bat` 覆盖官方 `comfy_aimdo` 包——XPU 实现改为独立发行 **`comfy-aimdo-xpu-runtime`**，与官方 `comfy-aimdo` **精确配对、各司其职**：官方包由 pip 管理，XPU provider 常驻 `site-packages`，**互不覆盖**。旧的"解压 zip + 双击 deploy.bat"装法作废。
>
> ⚠️ **本版两线都有**：B 系列（bmg）与 A770（dg2）各一份，**按显卡装对应那份**。A770 那份的 `torch_version` 同样是 **`2.15.0+xpu`**、锚接受五值（含 `0.6.0`）→ 与 ComfyUI 0.46.x 的 `comfy-aimdo==0.6.0` 也能命中。⚠️ 20261026 版那份 `0.5.6+xpu.1.gf39fb01` 是 **torch 2.14 栈**，本版环境（2.15）**不能**再用。
>
> 🔄 **B 系列那份（20261111 版起沿用至今，本版未变）**：版本号与锚均为 **`0.6.0` / `["0.6.0"]`**；`torch_version` = **`2.15.0+xpu`**；`source.revision` = **`6472c2dd`**；`aimdo_xpu.dll` **253,440 B / sha256 `A4D7FDB6…`**、89 个导出（新增 writable VBAR 三件：`aimdo_xpu_is_mapped_pinned_vbar` / `aimdo_xpu_copy_host_to_vbar` / `aimdo_xpu_needs_small_vbar_copy_workaround`）；vendored 11 个文件、包内 19 个条目。

#### 🔴 A770 必读：官方包不用动，只装 provider 就能拿到崩溃守卫

A770 这份 provider 沿着 **`0.6.1`** 版本线构建，而 **ComfyUI 0.46.3 自带的官方包是 `comfy-aimdo==0.6.0`**。**结论：官方包不用动，只装 provider 一个包即可**—— 6.13 那道崩溃守卫不在官方包里，而在 provider 内部。

```text
python -m pip install --force-reinstall --no-deps comfy_aimdo_xpu_runtime-0.6.1+xpu.2.g9bdb4fd-cp39-abi3-win_amd64.whl
```

**为什么官方包不用升（三条实测，可自行复核）**

1. **官方包是纯上游**：PyPI 的 `comfy-aimdo` 只服务 CUDA / ROCm，**不含任何 XPU 代码**。`0.6.0` 与 `0.6.1` 两版 `comfy_aimdo/model_vbar.py` **逐字节相同**（6,881 B / 6,696 字符）；`xpu` / `sycl` / `UR_L0` / `AIMDO_XPU` 关键字出现次数**全是 0**。`0.6.0 → 0.6.1` 唯一的功能改动在 `malloc_graph.py`（2,755 → 2,949 B：异常路径先恢复 stream 再 `raise`）。
2. **XPU 实现与守卫都在 provider 里**：`_vendor/comfy_aimdo/model_vbar.py` **35,756 B**，含 `_windows_batched_l0_active()` / `_windows_native_cache_trim_allowed()`；连 `malloc_graph.py` 也是 7,240 字符的 XPU 特化版，**已经包含 0.6.1 那处异常处理**。
3. **运行时由插件接管**：插件加载 provider 时执行 `package.__path__ = [str(provider.canonical_root), *list(package.__path__)]`（`runtime_bootstrap.py:485`）——把 provider 的 `_vendor/comfy_aimdo/` **排在官方包前面**。此后 `import comfy_aimdo.model_vbar` 命中的必然是 provider 那份，**与官方包装的是 `0.6.0` 还是 `0.6.1` 无关**。

> 📌 **overlay 只发生在 ComfyUI 进程内**（插件加载 provider 那一刻）。所以你在普通命令行里 `python -c "import comfy_aimdo.model_vbar as m; print(m.__file__)"` 看到的仍是官方那 6,881 B 的路径——**这属正常，不代表修复没生效**。判据只看启动日志：provider 被接受（出现 XPU 独占行 + `DynamicVRAM support detected and enabled`）即说明 overlay 已经发生。

- ⚠️ **不要画蛇添足升到 `0.6.1`**：升了也能跑（锚是五值，收 `0.6.1`），但 `check_provider_alignment.py` 会报 `comfy-aimdo 实装 0.6.1 ≠ requirements pin 0.6.0`；而 `pip install -r ComfyUI/requirements.txt` 又会把它降回 `0.6.0`。**默认就别动它。**
- 🔵 **只有一种情况才考虑升**：你确实想追上游 `malloc_graph.py` 那处异常处理——但如上，provider 的 `_vendor/` 里已经是新写法，实际收益几乎为零。
- ⚠️ **B 系列更不能升**：B 系列那份 provider 的锚只有 `["0.6.0"]`，官方包一旦到 `0.6.1` 会被**明确拒绝**。

**安装文件（按显卡选一份）**

| 你的显卡 | 文件 | 位置 |
|---|---|---|
| **B 系列**（B580 / B60 / B70） | `comfy_aimdo_xpu_runtime-0.6.0+torch215.bmg.oneapi262-cp39-abi3-win_amd64.whl` | 本包 `B系列(bmg)/` |
| **A770**（DG2） | `comfy_aimdo_xpu_runtime-0.6.1+xpu.2.g9bdb4fd-cp39-abi3-win_amd64.whl` | 本包 `A770(dg2)/` |

```
【B 系列】
comfy_aimdo_xpu_runtime-0.6.0+torch215.bmg.oneapi262-cp39-abi3-win_amd64.whl
SHA256: 78B5BC2B1FF2A913DDB29077E125E5FCE136B26E43BE10698D5BC8DAA6FF04E0
        143,350 B / 19 条目 / aimdo_xpu.dll 253,440 B / 89 个导出
        xpu_targets ["bmg"] · 锚 ["0.6.0"] · rev 6472c2dd

【A770】
comfy_aimdo_xpu_runtime-0.6.1+xpu.2.g9bdb4fd-cp39-abi3-win_amd64.whl
SHA256: E5221B4BDFE3534DE62D9966005C1E310ACDF1A3D7CD12503077527F9448517B
        152,723 B / 19 条目 / aimdo_xpu.dll 265,216 B / 93 个导出
        xpu_targets ["dg2"] · 锚 ["0.5.5","0.5.6","0.6.0","0.6.1","0.6.1+xpu.2.g9bdb4fd"] · rev 9bdb4fd0
```

> ⚠️ **两份的差别不止架构**：B 系列锚**只有 `0.6.0`**（严格对齐 0.46.x 的 pin）；A770 那份锚**接受五值**（`0.5.5` / `0.5.6` / `0.6.0` / `0.6.1` / `0.6.1+xpu.2.g9bdb4fd`，向后兼容旧 ComfyUI），`aimdo_xpu.dll` 也更大（265,216 vs 253,440 B、导出 93 vs 89）。**torch 版本不对会被明确拒绝（跳过）**；**架构装错默认不会报错**（`xpu_targets` 只在设了 `OMNI_IMAGE_XPU_TARGET` 时才校验，见 6.2），所以认架构请看 `provider.json` 或 `pip show` 的 Version。内核 wheel 同理分 `bmg` / `dg2`，别混装。

**包名含义（两份命名规则不同，别看错）**

- **B 系列**：`0.6.0` = provider 版本 · **`+torch215.bmg`** = 维护者加的本地版本段（`torch215` 是 torch 锚、`bmg` 是适用架构）。⚠️ 它**只影响文件名**——wheel 内 `METADATA` 的 `Version` 仍是 `0.6.0`，所以 pip 认为"与已装版本相同"。
- **A770**：**`+xpu.2.g9bdb4fd`** 是 fork 里的**真版本号**（`vcs-versioning` 生成，`METADATA` 与 `__version__` 都写着 `0.6.1+xpu.2.g9bdb4fd`）——`xpu.2` 是重建计数、`g9bdb4fd` 是源码 commit 前 8 位。按 PEP 440 它**大于** `0.6.0`，pip 会正常当作升级。
- 共同点：`cp39-abi3` = ABI 下限（最低 Python 3.9，不是"只能装 3.9"）· `win_amd64` = 平台。

> ⚠️ **`--force-reinstall` 只有 B 系列必须**：B 系列 wheel 的 `METADATA` `Version` 仍是 `0.6.0`，pip 会说 `already installed with the same version as the provided wheel` —— 直接 `pip install` 会**什么都不做**。A770 那份版本号带 `+xpu.2.g9bdb4fd`，普通 `pip install` 就会装；只有**重复覆盖同一 dg2 版本**时才需要加。

> 📌 **认架构请看 `provider.json` 的 `xpu_targets`，不要只看文件名**——`bmg` 字样在文件名里出现过，但历史上也发过不带架构字段的构建。

**安装方法**

```text
:: B 系列（只装一个包）
python -m pip install --force-reinstall --no-deps comfy_aimdo_xpu_runtime-0.6.0+torch215.bmg.oneapi262-cp39-abi3-win_amd64.whl

:: A770（只装 provider 一个包；官方 comfy-aimdo 保持 0.6.0 不动）
python -m pip install --force-reinstall --no-deps comfy_aimdo_xpu_runtime-0.6.1+xpu.2.g9bdb4fd-cp39-abi3-win_amd64.whl
```

参数说明：

- `--no-deps`：provider 的 METADATA 里没有依赖声明，加它避免 pip 去动别的包（**两份都建议加**）；
- `--force-reinstall`：**B 系列必加、A770 那份也建议加**——同一份 provider 重装时 pip 会直接跳过（原因见上文「包名含义」那条：它 `METADATA` 的 `Version` 与已装版本相同）。⚠️ 这个版本号是 provider **自己**的，与官方 `comfy-aimdo` 是两个独立 distribution，别混为一谈；A770 换装 `+xpu.3` / `+xpu.4` 或重打同一版本号时同理；
- `--upgrade`：**本版不需要**。A770 的官方包保持 `0.6.0` 即可（见本小节「A770 必读」）。若你确实要升到 `0.6.1`，务必写成 `--upgrade --no-deps comfy-aimdo==0.6.1`（**钉死版本号**；写 `-U comfy-aimdo` 会跳到 PyPI 最新版，一旦越过 provider 锚就被拒）。

> 📌 **装完直接启动验证即可**——本版 A770 只装 provider 一个包，不存在“两步、顺序不能反”这回事。若你额外选择了升官方包到 `0.6.1`，**先后顺序无所谓**（锚同时收 `0.6.0` 与 `0.6.1`，两种中间态都能过校验），两步做完重启一次 ComfyUI 即可。

> ⚠️ **在沙箱 / 受管环境下请把 `--force-reinstall` 换成 `--ignore-installed`**。实测：`--force-reinstall` 若被安全删除策略打断，pip 会把旧包改名成 `~mni_xpu_kernel` 之类却删不掉，导致真身 `dist-info` 只剩 `INSTALLER` + `direct_url.json`，之后所有 pip 操作都报 `Cannot uninstall ... no RECORD file`。`--ignore-installed` 是覆盖写，没有这个中间态。装完顺手看一眼 `ls site-packages/~*` 确认无残留。

> 关于 wheel 名里的 `cp39-abi3`：`abi3` 是**下限**声明（最低 Python 3.9），不是"只能装 3.9"。它按稳定 ABI 打标，pip 允许装在任意 ≥3.9 的 CPython 上（3.13 也行）。本包用 CPython 3.13 构建并实测通过；wheel 内**没有任何 `.pyd`**，唯一二进制是 `aimdo_xpu.dll`，由 `ctypes` 动态加载，与 CPython 版本无关。


**前置条件（缺一即被拒，或被静默跳过）**

| # | 前置 | 具体要求 | 缺了会怎样 |
|---|---|---|---|
| 1 | **ComfyUI-OmniXPU 插件** | 版本已认识 `comfy_aimdo.xpu` 这个 provider 契约（本包 20261130 版即满足） | 装了等于没装，**而且不报错** |
| 2 | **官方 `comfy-aimdo`** | **两条线都保持 ComfyUI 自带的 `0.6.0`**（0.46.x 的 pin）。B 系列锚 `["0.6.0"]`、A770 锚五值（含 `0.6.0`）→ 都命中；**不需要升 `0.6.1`**（守卫在 provider 里，见上「A770 必读」） | 启动打印 `is incompatible`，provider 被拒 |
| 3 | **PyTorch** | 官方 XPU wheel，**精确 `2.15.0+xpu`** | 打印 `does not match provider`，被拒 |
| 4 | **显卡驱动 + VC++ 运行库** | 系统目录有 `ze_loader.dll`（显卡驱动带）与 `MSVCP140.dll`（VC++ 2015-2022 运行库） | `aimdo_xpu.dll` 加载失败 |
| 5 | **启动参数** | 启动 bat 的 python 那行显式加 `--enable-dynamic-vram` | provider 被标成 `skipped`，静默退回旧路径 |

**关于第 2 条（重要）**：不要用 `pip install -U comfy-aimdo`，也不要用别人给的任意版本。官方包和 provider 是**精确配对**的：provider 内部写死了 `compatible_versions`，命中不了就会被拒（拒绝是"响亮"的，会打印原因并退回纯官方包，不会半残运行）。**本版三方已对齐**：ComfyUI 0.46.x 的 `requirements.txt` 里是 `comfy-aimdo==0.6.0`；`B系列(bmg)/` 那份的锚是 `["0.6.0"]`、`A770(dg2)/` 那份的锚是 `["0.5.5", "0.5.6", "0.6.0", "0.6.1", "0.6.1+xpu.2.g9bdb4fd"]` —— **两条线都能命中 `0.6.0`，所以官方包两线都不需要动**。

**⚠️ 这里纠正本指南此前的一个错误说法**

以前的版本写「A770 必须把官方包升到 `0.6.1`，否则 6.13 的修复不生效」。**这是错的**，已按 A770 作者反馈更正：

- 官方 `0.6.0` 与 `0.6.1` 的 `model_vbar.py` **逐字节相同**——升官方包**不会**给 `model_vbar.py` 带来任何变化，因为官方两版都没有 XPU 代码。
- 守卫（`_windows_batched_l0_active()` / `_windows_native_cache_trim_allowed()`）在 **provider 的 `_vendor/comfy_aimdo/model_vbar.py`（35,756 B）** 里，插件加载 provider 时把该目录前置到 `comfy_aimdo.__path__`（`runtime_bootstrap.py:485`），之后所有 `comfy_aimdo.*` 子模块都从 provider 加载。

**所以：官方包留在 `0.6.0`，装 provider 就有完整修复。**

> ⚠️ **两条线都别升官方包**：A770 升了纯属白忙而且让对齐脚本报警；B 系列升了会**被 provider 明确拒绝**（锚只有 `["0.6.0"]`）。两个系列的 provider 版本号不同，但**官方包版本相同**——这才是本版的正确姿势。

**关于第 3 条**：B 系列的目录名 `torch2.15`、A770 的文件名 `+xpu.2.g9bdb4fd`，两份 manifest 的 `torch_version` 都写死 `2.15.0+xpu` —— 对不上就别装。核对：

```text
python -c "import torch; print(torch.__version__)"
:: 期望输出: 2.15.0+xpu
```

**关于 oneAPI**：本包**不需要**完整 oneAPI（6~7GB）。`aimdo_xpu.dll` 需要 `sycl9.dll` 和 `libmmd.dll` 两个 runtime DLL——它们随 torch 的 XPU wheel 一起装到 `python\Library\bin\`，provider 会自己把这个目录加进 DLL 搜索路径。**所以只要 torch 是 XPU 版，这一条就自动满足了。**

**关于显卡型号**：`aimdo_xpu.dll` 编译时没有指定 SYCL AOT 目标，落成的是通用 SPIR-V（`spir64`），启动时按你机器上的实际设备 JIT——**二进制本身不锁机型**。provider 的 manifest 里有 `xpu_targets`，但**默认不校验**（仅当设了 `OMNI_IMAGE_XPU_TARGET` 才比对，见 6.2）——**所以装错架构不会报错，只会静默换成另一条线的实现**，务必自己认准那份。本版 B 系列那份在 **B70 / Win11 / torch 2.15.0+xpu** 上实测通过（`DynamicVRAM support detected and enabled`）；A770 那份由**社区作者在 A770 实机验证**，本指南未做第三方复测。


**开启与关闭**

| 操作 | 方法 |
|---|---|
| **开启** | 启动 bat 的 `python main.py` 参数中加 `--enable-dynamic-vram` |
| **关闭** | 改成 `--disable-dynamic-vram`（保留其他参数） |

> provider 读的是"**显式给了这个参数**"这一件事本身，它**不会**去用 ComfyUI 自己那套 `enables_dynamic_vram()` 的推导逻辑。所以即使你的配置看起来"本来就开着 DynamicVRAM"，也**必须**显式加上。


**验证（启动前自检，30 秒）**

```text
python -c "import importlib.metadata as m;print('官方包', m.version('comfy-aimdo'), '| provider', m.version('comfy-aimdo-xpu-runtime'))"
:: B 系列期望: 官方包 0.6.0 | provider 0.6.0
:: A770 期望: 官方包 0.6.0 | provider 0.6.1+xpu.2.g9bdb4fd
```

> - **B 系列**：官方包必须是 `0.6.0`（这也是 ComfyUI 0.46.x 的 pin）。看到 `0.6.1` 就说明被别的 pip 操作带跑了 → provider 会被拒，装回 `0.6.0`。
> - **A770**：官方包**也应该是 `0.6.0`**（保持 pin）。显示 `0.6.1` 不是错误、但没必要—— 6.13 的守卫在 provider 里，与这个号无关；反倒是 `check_provider_alignment.py` 会因此报不一致。
> - provider 一栏显示 `0.6.0` 时请再看架构：B 系列的 wheel 文件名带 `+torch215.bmg.oneapi262`，但 `METADATA` 里的 `Version` 就是 `0.6.0`，属正常（见本节「包名含义」）。

再检查宿主插件是否认识这个 provider（在 ComfyUI 根目录下执行）：

```text
python -c "import sys; sys.path.insert(0,'ComfyUI/custom_nodes/ComfyUI-OmniXPU'); import runtime_bootstrap as b; print('contract registered :', 'comfy_aimdo.xpu' in b._PROVIDER_CONTRACTS); ps, errs = b.discover_providers(); print('comfy_aimdo.xpu accepted :', 'comfy_aimdo.xpu' in ps); [print('rejected ->', e) for e in errs]"
:: 期望: contract registered : True / comfy_aimdo.xpu accepted : True
```

> 如果你另外装了 `comfy-kitchen` 的 XPU provider，这里可能还会多出一行 `rejected -> comfy_kitchen.xpu: ... is incompatible`。**那是另一个包的版本问题，不影响 aimdo**，可以忽略——它也正说明这套机制是"不匹配就明确拒绝"，而不是悄悄失效。

**启动日志判据**

日志里应该出现下面这些行（前两条是 **XPU 独占**的，官方 CUDA / ROCm 版不会打）：

```text
native Torch XPU allocator retained; arbitrating Unified Runtime USM allocations
arbitrating Unified Runtime USM allocations; PyTorch caching allocator retained
```

再配合 ComfyUI 自己的：

```text
DynamicVRAM support detected and enabled
```

> ⚠️ 不要用 `WDDM adapter match` 当判据 —— 官方 CUDA / ROCm 的 DLL 也会打这句。


**出问题时的对照表**

| 日志 / 报错 | 真实原因 |
|---|---|
| `runtime provider rejected: comfy_aimdo.xpu: official comfy-aimdo 0.6.0 is incompatible; provider accepts ['…']` | provider 的版本锚与**已装**官方 `comfy-aimdo` 版本不配对（B 系列锚只有 `["0.6.0"]`；A770 锚接受 `0.5.5` / `0.5.6` / `0.6.0` / `0.6.1` / `0.6.1+xpu.2.g9bdb4fd`）——通常是官方包被别的 pip 操作改动过，或装了别处给的那份 provider |
| `PyTorch '2.14.0+xpu' does not match provider '2.15.0+xpu'` | torch 版本和本包不配对 |
| `... is not installed` | 官方 `comfy-aimdo` 根本没装 |
| 什么都没报，但也没有 `DynamicVRAM support detected` | ① 启动 bat 没加 `--enable-dynamic-vram`；② 没装 ComfyUI-OmniXPU 插件；③ site-packages 里官方包被改脏 |
| `Error loading aimdo_xpu.dll` / `找不到指定的模块` | 缺 `sycl9.dll`（torch 不是 XPU 版）或 `ze_loader.dll` / `MSVCP140.dll`（驱动 / VC++ 运行库） |
| **A770** 跑大模型 / 显存超卖时进程硬崩：`0xC0000005` 访问冲突，栈里常出现 `ze_intel_gpu64.dll+0x…`、`hostbuf_file_reader_read`、`hostbuf_read_file_slice`、`ModelVBAR.fault` | provider 没被激活（未装 / 装成 B 系列那份被拒），守卫逻辑没加载——**与官方包版本无关**（见 6.13） | 确认 `pip show comfy-aimdo-xpu-runtime` 有输出且 Version 含 `+xpu.2.g9bdb4fd`；应急可设 `UR_L0_USE_IMMEDIATE_COMMANDLISTS=1` |
| `source repository is not the registered contract` | 宿主的 provider 契约和本包来源仓库不一致，说明插件版本不匹配 |

出现"被拒"时不用慌：这套机制是**响亮失败**——provider 会被跳过，ComfyUI 照常能启动，只是没有 XPU 加速。修好上面那一条再重启即可。

> **旧版残留不需要清理**：如果你以前装过旧版 aimdo xpu（那种"把 py 和 dll 直接覆盖进 site-packages"的装法），官方包升级后，旧版多出来的 `aimdo_xpu.dll`、`*.bak` 之类会继续留在 site-packages 里。**这些残留不影响本 provider 工作**——它们既不参与模块加载，也被 provider 自己的 `_vendor/` 目录挡在解析顺序后面。**不需要手工删任何东西。**


**卸载**

```text
python -m pip uninstall comfy-aimdo-xpu-runtime
```

官方 `comfy-aimdo` 包**不会被影响**（它们是两个独立的 distribution），ComfyUI 会回到纯官方路径继续跑。

> **A770 补充**：本节不需要升官方包，所以卸载 provider 后官方包仍是 `0.6.0`（ComfyUI 原配）。**只有你当初自己多升了一步到 `0.6.1`** 时，才需要复原：`python -m pip install --force-reinstall --no-deps comfy-aimdo==0.6.0`（ComfyUI 启动不校验 pin，不还原也能跑，只是对齐脚本会一直报不一致）。

### 7. ComfyUI-GGUF-XPU 安装（选装，GGUF 用户强烈建议）
> 🔄 **后续升级**：从这个项目找更新包 → https://github.com/xiangyuT/ComfyUI-GGUF-XPU

> GGUF 模型（Q4_0/Q8_0 等）想走 kernel 加速，加载器必须用 **ComfyUI-GGUF-XPU 的 `UnetLoaderGGUF` 节点**（走 `kitchen → omni_xpu_kernel.gguf`）。实测比普通加载方式快 ~37%。

**安装文件的下载与部署**

- 安装文件（本包根目录）：`ComfyUI-GGUF-XPU-20260912.zip`
- **本版（20261130）无变化**：沿用 20260912 版压缩包（文件名日期即上次变更日期，属惯例）。上版变更供参考：`loader.py` 的 `IMG_ARCH_LIST` 补入 **`krea2`**（Krea2 GGUF 图像模型不再被当成未知架构），并沿用 20260905 版起含的 Qwen3-VL 视觉塔加载补丁
- 安装方法：解压到 `ComfyUI\custom_nodes\`（解压后即得 `ComfyUI-GGUF-XPU` 文件夹），重启 ComfyUI



**重要提醒：与官方原版 ComfyUI-GGUF 不冲突**

两个插件都注册同名节点 `UnetLoaderGGUF`，同时安装时谁生效取决于加载顺序（字母序靠后的覆盖靠前的）。

---

### 8. comfy-mono-decode-xpu 安装（选装，仅 Qwen3.5-9B W4A8 decode 有收益）

> 📌 **先说结论**：这是本版新增的组件。它**不装完全不影响出图**；装了**编译失败也不影响出图**（`install.py` 设计上永不失败，`MONO_DECODE_XPU=0` 一行关掉）。**所以本节的定位是「进阶可选」，不是必装项。**

#### 8.1 它到底是什么（先分清，再动手）

**它是 ComfyUI 自定义节点插件，不是 provider whl。** 这件事必须先说清，因为它的安装方式和前面四件完全不同：

| 判据 | 前面几件（kernel / kitchen / aimdo） | `comfy-mono-decode-xpu` |
|---|---|---|
| 分发形态 | `….whl` | **一个 zip**，解压就是 `custom_nodes/comfy-mono-decode-xpu/` |
| 版本锚 | wheel 内有 `provider.json`，写死 `compatible_versions` | **没有** `provider.json`，**不受 ComfyUI 的 pin 约束** |
| 版本号可依 | 有（`0.2.41` / `0.6.0` / `0.2.0b3+…`） | **没有**——`pyproject.toml` 里 `version = "0.1.0"` 从未变过，**只能按 commit 对齐** |
| 装完看到什么 | `provider active` / `Found comfy_kitchen backend xpu` | **界面上什么都没有**——`NODE_CLASS_MAPPINGS = {}`，它不注册任何节点 |

它做的事是：在 `omni_xpu_kernel` 的算子之上**再套一层只服务 Qwen3.5 decode 的常驻 kernel**，并用 monkey patch 把 ComfyUI / kitchen 的调用改道过去。依赖方向是 **mono-decode → `omni_xpu_kernel`**（它包的是 `omni_xpu_kernel.int8.w4a8_linear_prequantized`），**不是** → kitchen。

**它加速什么、不加速什么**（上游 README 的硬限制，别指望它在别处生效）：

| 会加速 | 不会加速（自动回退原路径） |
|---|---|
| Qwen3.5-9B 的 **decode**（TextGenerate / MTP 推测解码） | 别的模型（Flux / Qwen-Image / Wan / H3 的 DiT 主链） |
| batch 1、1–8 个 decode row | batch > 1 |
| hidden 4096 / head dim 256 的 Qwen3.5-9B 形状 | 其它 hidden / head dim |
| Packed W4A8 G16 + FP8 组缩放 + ConvRot 256 + 共享 codebook | 其它量化格式（含 prefill、LoRA 权重函数） |

#### 8.2 前置条件（缺一个就别装）

- **ComfyUI-OmniXPU ≥ 20261130 版**（含上游 #793）。老插件也能跑，但文本编码器的数值口径与本指南不同。
- **B 系列**：内核为本包这份 `0.2.0b3+torch215.bmg-20261130.g6e05bcfa`（它导出 `int8.w4a8_linear_prequantized`）；**A770**：社区 fork 的 `dg2.1` 内核同样导出该符号。
- **kitchen**：与 ComfyUI 0.46.x 的 `0.2.41` 对齐（B 系列走 provider，A770 走插件 graft，两条都行）。
- **torch 2.15.0+xpu + Python 3.13**：本包的 `.pyd` 是按这两个精确编的（`cp313`），换 minor 就 `DLL load failed`。
- **只有在你想自己重编时才需要**：VS 2022 + oneAPI 2026.2 的 `icx.exe`。

#### 8.3 安装（用本包的预编译包，推荐）

**B 系列**：

```text
:: 1) 解压本包 B系列(bmg)/ 里的 zip 到 custom_nodes
::    解压后应得到 ComfyUI\custom_nodes\comfy-mono-decode-xpu\
comfy-mono-decode-xpu-0.1.0+torch215.bmg.1-win-cp313.zip

:: 2) 确认原生扩展在位（34,080,768 B）
dir ComfyUI\custom_nodes\comfy-mono-decode-xpu\comfy_mono_decode_xpu\_C.cp313-win_amd64.pyd

:: 3) 重启 ComfyUI，看四行日志（见 8.4）
```

**A770**：

```text
comfy-mono-decode-xpu-0.1.0+torch215.dg2.3-win-cp313.zip
:: 解压后 _C.pyd 为 41,974,272 B（dg2 目标）
```

> ⚠️ **不要 `pip install` 这个目录**。上游是 source-only + 原地编译：`pip install` 既不会给你编好的 `.pyd`，还会在 site-packages 里留一份残缺副本，反而让 ComfyUI 加载错的那一个。

#### 8.4 装完怎么判定它真的在跑

它不注册节点，界面上**完全无感**，只能看日志。启动后应有这四行（本版实机原文）：

```text
[mono_decode_xpu] w4a8 linear installed=True
[mono_decode_xpu] rotate+quant installed=1
[mono_decode_xpu] mono_mlp installed=True
[mono_decode_xpu] layer installed=True
```

- **`layer installed=True` 是主加速那块**（decode 层常驻 kernel + decode attention + 融合 RoPE/KV 写 + 设备端 MTP 循环 + 融合 draft head）。这行不为 True，等于主件没装上。
- ⚠️ **`rotate+quant installed=0` 的假 bug**：如果绕过了 OmniXPU 的 `prestartup_script.py`（例如在独立 python 里手工 `import comfy_kitchen` 验证），kitchen 会退到 eager 后端，这一项就会是 0。**这不是编译失败**，正常启动链下不会出现——判据是和 ② 那步的 kitchen xpu 后端日志一起看。
- 做 A/B 对比用 `MONO_DECODE_XPU_LAYER=0`（关主件、保留其余三件），比同一工作流的 s/it。

#### 8.5 关掉它 / 回滚

```text
:: 整体关闭（推荐，可随时恢复）
set MONO_DECODE_XPU=0

:: 只关某一件（其余照跑）
set MONO_DECODE_XPU_LAYER=0
set MONO_DECODE_XPU_W4=0
```

彻底回滚就是删掉 `custom_nodes\comfy-mono-decode-xpu\` 整个目录，重启 ComfyUI。**它没有往 site-packages 写任何东西，删目录即干净。**

#### 8.6 想自己编（只有你确实需要时）

```text
cd ComfyUI\custom_nodes\comfy-mono-decode-xpu
<ComfyUI根>\python\python.exe install.py --target bmg
:: A770 用 --target dg2
```

- 需要 VS 2022 + oneAPI 2026.2。`install.py` 会自己初始化 `setvars.bat`，但**不会替你装编译器**。
- 单次编译约 **14.5 分钟**（本机实测），产物直接落 `comfy_mono_decode_xpu\_C.cp313-win_amd64.pyd`。
- **`install.py` 永不失败**：没编译器时它打印提示、`exit 0`，ComfyUI 照常启动、decode 走原路径。所以**「ComfyUI-Manager 装成功了」不等于「编出来了」**——唯一判据是 8.3 第 2 步那个 `.pyd` 是否存在。
- ⚠️ 本包**不含**任何 `build_*_win.bat`：上游仓库里也没有 Windows bat，上面这条命令就是官方入口。

#### 8.7 常见症状

| 症状 | 原因 | 处理 |
|---|---|---|
| 装了但四行日志一行都没有 | 目录层级错了（套了两层 `comfy-mono-decode-xpu/comfy-mono-decode-xpu/`） | 解开 zip 时确认 `__init__.py` 直接在 `custom_nodes\comfy-mono-decode-xpu\` 下 |
| `DLL load failed while importing _C` | torch / Python 不是 2.15.0+xpu / 3.13 | 核对 8.2；这是 ABI 不匹配，不是文件损坏 |
| 四行日志在，但工作流没变快 | 工作流不是 Qwen3.5-9B W4A8 decode，或 batch > 1 | 用 8.4 的 A/B 开关确认 `layer` 是否命中；不匹配属预期 |
| `rotate+quant installed=0` | kitchen 退到 eager（多半绕过了 OmniXPU 的 prestartup） | 走正常启动链重启一次 |

## 第四部分：验证与故障排查

### 验证清单（按顺序）


**① 内核就位**：

```text
python -c "import omni_xpu_kernel as o; print(o.__version__, o.__xpu_target__, o.is_available())"
:: B 系列期望: 0.2.0b3+torch215.bmg bmg True
:: A770 期望:   0.2.0b3+torch215.dg2.1 dg2 True
```


**② kitchen xpu 后端生效**：

B 系列走 provider，A770 走插件自带 graft（**两条路只要一条通就行**）：

```text
:: B 系列：看 provider 装没装
python -m pip show comfy-kitchen-xpu-runtime   :: 有输出 = provider 已装

:: A770：看插件 vendor 有没有就位（解压后目录里应有这个文件）
dir ComfyUI\custom_nodes\ComfyUI-OmniXPU\vendor\kitchen\backends\xpu\__init__.py
```

- 重启 ComfyUI：B 系列看 **provider active** / bootstrap 路由行；A770 看 `[OmniXPU] Kitchen XPU backend grafted onto comfy-kitchen 0.2.41: N modules, M capabilities` + `[OmniXPU] Kitchen backend priority: [...]`（见 3.1）
- ⚠️ xpu backend 在 OmniXPU prestartup / import 阶段才挂载：独立 python 下 `import comfy_kitchen` 看到的是官方版（无 xpu），**两条线都属正常**，勿按旧版方式独立验证
- **实测铁证（推荐）**：随便跑一个 INT8 量化模型的工作流，日志里出现

```text
Native ops: int8_tensorwise , emulated ops: ...
```

  即说明 kitchen xpu 后端**真的在服务 INT8 路径**。原因：ComfyUI 官方 `supports_int8_compute()` 对 Intel XPU 是硬编码 `return False`，而 ComfyUI-OmniXPU 的 `quantized_matmul_adapter` 只在**六个 int8 算子全部由 xpu 后端认领**时才把 `int8_tensorwise` 从"emulated"翻回"Native"——**这行出现就等于 runtime 自证**，比只看 provider 装没装硬得多。

**③ 节点生效**（重启 ComfyUI 后看启动日志）：

**B 系列（bmg）**——启动日志**范例**（adapter 顺序来自 20261009 版实测；**版本行已按本版 b3 填写，请以你实际启动日志为准**）：

```
[OmniXPU] omni_xpu_kernel 0.2.0b3+torch215.bmg - available: sdp, norm, rotary, linear_fp8, int8, layout
[OmniXPU] quantized_matmul_adapter: applied
[OmniXPU] sparse_attention_adapter: applied
[OmniXPU] attention[cute]: rebound 59 by-value imports across sys.modules
[OmniXPU] attention_adapter: applied
[OmniXPU] rotary_adapter: skipped (LTX split-half RoPE function not available)
[OmniXPU] norm: H120 FP16 native route enabled (target=bmg)
[OmniXPU] norm: BMG GroupNorm route enabled (target=bmg)
[OmniXPU] norm: SeedVR BMG GroupNorm route enabled (target=bmg)
[OmniXPU] norm: patched Krea2 local RMSNorm.forward
[OmniXPU] norm_adapter: applied
[OmniXPU] norm: patched MiniMax H3 segmented RMS modulation
[OmniXPU] h3_rms_modulation_adapter: applied
[OmniXPU] fp8_model_adapter: applied
[OmniXPU] INT8 FFN: routed eligible lumina.FeedForward, omnigen2.LuminaFeedForward, krea2.SwiGLU through fused kernels
[OmniXPU] int8_ffn_adapter: applied
[OmniXPU] dynamic_vram_boundary_trim: applied
[OmniXPU] lora_memory_adapter: applied
[OmniXPU] seedvr_ada_reshape_patch: applied
[OmniXPU] seedvr_capacity_adapter: applied
[OmniXPU] seedvr_cat_pad_adapter: applied
[OmniXPU] large_video_preprocess_adapter: applied
[OmniXPU] legacy_interpolate_fix: skipped (disabled by env)
[OmniXPU] legacy_median_fix: skipped (disabled by env)
Found comfy_kitchen backend xpu: {'available': True, 'disabled': False, ... 'capabilities': [..., 'int8_linear', ..., 'sol_attn', ...]}
```

> 💡 **判读**：`rotary_adapter: skipped` 与两条 `legacy_*_fix: skipped` 都是**预期**（前者是 LTX 的 split-half RoPE 函数不存在，后两者被 env 主动关掉）——**skipped 不等于故障**，要看具体理由。真正要留意的是本该 `applied` 的适配器变成 `skipped`。

**A770（dg2）**——社区 fork 是**另一套 adapter 集（本版 35 个 Component）**，顺序即插件 `patches/__init__.py` 里 `COMPONENTS` 的定义顺序；内核 `0.2.0b3+torch215.dg2`。**不会出现 B 系列那套 `aimdo_memory_compiler` / `compiler_compat` / `qwen_image21_cache`**：

```
[OmniXPU] omni_xpu_kernel 0.2.0b3+torch215.dg2.1 - available: sdp, norm, rotary, linear_fp8, int8, layout
[OmniXPU] Kitchen XPU backend grafted onto comfy-kitchen 0.2.41: 14 modules, … capabilities
[OmniXPU] Kitchen backend priority: ['xpu', 'ascend', 'cuda', 'triton', 'eager']
[OmniXPU] quantized_matmul_adapter: applied
[OmniXPU] sparse_attention_adapter: skipped (complete native XPU Sol API is unavailable)   ← DG2 无 sol_attn，预期
[OmniXPU] attention[torch]: rebound … by-value imports across sys.modules
[OmniXPU] attention_adapter: applied
[OmniXPU] rotary_adapter: applied
[OmniXPU] a770_rms_rope_bridge: applied          ← A770 专属：RMS-RoPE 融合桥
[OmniXPU] norm_adapter: applied
[OmniXPU] h3_rms_modulation_adapter: skipped (disabled by env)   ← 默认关，见 6.9
[OmniXPU] fp8_model_adapter: applied
[OmniXPU] int8_ffn_adapter: applied
[OmniXPU] int4_gemm_adapter: applied             ← A770 专属
[OmniXPU] dynamic_vram_boundary_trim: applied
[OmniXPU] lora_memory_adapter: applied
[OmniXPU] seedvr_ada_reshape_patch: applied
[OmniXPU] seedvr_vae_decode_fix: applied
[OmniXPU] seedvr_capacity_adapter: applied
[OmniXPU] seedvr_cat_pad_adapter: applied
[OmniXPU] large_video_preprocess_adapter: applied
[OmniXPU] a770_kitchen_compat: applied           ← 注册 convrot 反量化与内核 kitchen 算子
[OmniXPU] a770_int8_native_gate: applied         ← A770 专属
[OmniXPU] a770_int8_direct_cast: skipped (disabled by env)       ← 实验项，默认关
[OmniXPU] legacy_interpolate_fix: skipped (disabled by env)
[OmniXPU] legacy_median_fix: skipped (disabled by env)
[OmniXPU] sdp_cache_lifecycle: applied
[OmniXPU] h3_sampling_prefetch: applied
[OmniXPU] cast_buffer_lifetime: applied          ← 需要 aimdo 生效，否则 skipped (AIMDO not enabled)
[OmniXPU] host_kv_cache_guard: applied
[OmniXPU] qwen21_cache_compat: applied
[OmniXPU] minimax_compat: applied
[OmniXPU] moss_image_compat: applied
[OmniXPU] qwen3vl_compat: applied
[OmniXPU] writable_weight_adapter: applied
[OmniXPU] xpu_ram_staging_adapter: applied
Found comfy_kitchen backend xpu: {'available': True, 'disabled': False, ...}
```

> ⚠️ A770 线由社区**独立发版**，adapter 集与版本号都会随社区版本变化——**以上是"正常情况下应该长这样"的范例，最终以你实际启动日志为准**，不要拿 B 系列的名单去核对。

> **带 `a770_` 前缀的三条**（`a770_rms_rope_bridge` / `a770_kitchen_compat` / `a770_int8_native_gate`）是 A770 专属兼容桥，B 系列不会有。其中 `a770_kitchen_compat` 在**已有 Kitchen XPU 后端**（插件 graft 或 provider）时会把 `int8_linear` 让给后端，但仍会注册 convrot 反量化与内核 kitchen 算子，所以通常仍是 `applied`。

> `Found comfy_kitchen backend xpu` 里 **`available: True`** 是路由生效的铁证（若版本三角不匹配，这里会是 `available: False` 且附带 `unavailable_reason`）。**注意 A770 的 capabilities 里没有 `sol_attn`**（DG2 不支持），这是正常的，不是故障。


**④ 工作流实测**：GGUF 模型请用 **UnetLoaderGGUF** 节点（不要用 GGUFLoaderKJ——不走内核加速），对比速度应有明显提升。

**⑤ mono-decode 生效**（仅当你装了第 8 节那个组件）：

```text
:: 启动日志应有四行
[mono_decode_xpu] w4a8 linear installed=True
[mono_decode_xpu] rotate+quant installed=1
[mono_decode_xpu] mono_mlp installed=True
[mono_decode_xpu] layer installed=True
```

- **`layer installed=True` 才是主加速生效**，其余三件是兜底路径。
- ⚠️ **一项都不出现** = 目录没放对，不是没编出来。**`rotate+quant installed=0`** = kitchen 退到 eager（假 bug，见 8.4）。
- 没装这个组件时，这一条**跳过即可**，不影响出图。

### 常见问题表

| 症状 | 原因 | 解决 |
|---|---|---|
| `pip install` 报错版本不匹配 | wheel 与 torch/Python 不匹配 | 确认 torch 2.15.0+xpu、Python 3.13 |
| kitchen xpu 路由没生效 | **B 系列**：provider 未装 / 官方包版本与锚不一致 / 未重启；**A770**：插件 `vendor/kitchen` 缺失或被 `OMNIXPU_KITCHEN_GRAFT=0` 关掉 | B 系列装 provider wheel + 确认官方 kitchen 0.2.41；A770 确认插件是 `dg2-20261130` 版（见 3.1） |
| 启动日志 `comfy_kitchen backend xpu: available False` | **B 系列**：版本三角不匹配（ComfyUI pin ↔ 官方包 ↔ provider 锚）；**A770**：graft 被跳过（`comfy-kitchen < 0.2.40` 或 env 关闭） | B 系列三者对齐到 0.2.41；A770 升到 ComfyUI 0.46.x 并确认没有设 `OMNIXPU_KITCHEN_GRAFT=0` |
| 节点没加载（无 `[OmniXPU]` 日志） | 解压目录名不对/有 `__pycache__` 残留 | 确认目录名为 `ComfyUI-OmniXPU`，删除 `__pycache__` |
| GGUF 没加速 | 用了 GGUFLoaderKJ 节点 | 改用 **UnetLoaderGGUF** |
| aimdo 装了但没生效（无 XPU 独占日志行） | 启动 bat 没显式加 `--enable-dynamic-vram` | 见第三部分第 6 节前置条件表 |
| `runtime provider rejected: comfy_aimdo.xpu ... provider accepts ['…']` | provider 版本锚与已装官方包不配对（B 系列锚只有 `0.6.0`；A770 收 `0.5.5`/`0.5.6`/`0.6.0`/`0.6.1`/`0.6.1+xpu.2.g9bdb4fd`） | **两项都对齐到 `0.6.0`**（ComfyUI 0.46.x 自带，两线都别动）；仍失败见 6.7 |
| 开启 aimdo 后卡死/极慢 | aimdo 仍在演进，个别工作流可能有回归 | **关闭 aimdo**（把 `--enable-dynamic-vram` 改成 `--disable-dynamic-vram`）并反馈日志 |
| 启动即崩，报 `0xc0000139`（找不到指定的入口点） | **oneAPI runtime 三包没升到 2026.2.0**（本版最常见） | 三条一起升（见 1.1）；**详解见下方「0xc0000139 报错」** |
| 启动时报 `WinError 126`（找不到指定的模块） | 缺 `sycl9.dll`（torch 不是 XPU 版）或 runtime 三包没装 | 确认 torch 2.15.0+xpu；确认三包已装（见 1.1） |
| 找不到 **Model Sparse Attention** 节点 | ComfyUI 低于 0.35.0；或旧 `ComfyUI-SolAttn*` 残留干扰 | 升到 0.46.x；把旧插件移出 `custom_nodes`（见第三部分 4.3） |
| **A770** 跑 H3 报 `UR_RESULT_ERROR_DEVICE_LOST` | 没设 `UR_L0_USE_IMMEDIATE_COMMANDLISTS=1` | bat 里补上该变量（见 3.1） |
| **A770** 装了 dg2 内核但 `_C` 加载失败 | 残缺的 oneAPI 安装缺 `pi_level_zero.dll` | 确认 torch 为 XPU 版（其 pip 包会拉齐 Unified Runtime）；见 2.1 |
| **A770** 装了 bmg 包报 target 不符 | 装错架构线（`bmg` 是 B 系列的） | 换装本包 `A770(dg2)/` 里的 `dg2` 包（见 2.1） |
| **A770** 无 XPU 独占日志行、无 `DynamicVRAM support detected` | ① 装错架构（装了 `bmg` 那份 provider）；② 官方包版本被别的 pip 操作改过；③ bat 没显式加 `--enable-dynamic-vram` | 换装本包 `A770(dg2)/` 的 `0.6.1+xpu.2.g9bdb4fd` 那份 + 显式加启动参数（见 6.7 / 6.9） |
| **A770** 厨房加速"看起来开了"但没提速 | 插件只注册了 xpu 后端、没置顶 registry 优先级（旧版插件的坑） | 换用本版 `dg2-20261130` 插件；启动日志应出现 `Kitchen backend priority: ['xpu', …]`（见 3.1） |
| **A770** 3D VAE 的 group-norm 仍走 eager | dg2 内核缺 `supports_group_norm_stats3d`（16 vs bmg 的 17 项） | 社区 fork 尚未跟进该项，等它出新内核；**不是安装错误**（见 2.1） |
| **A770** 开了 ESIMD 反而更慢 | 形状不在 ESIMD 的胜出区间（D64 / D128 中段） | 按 3.1 判据表决定；或直接保持默认不开 |
| 启动直接崩 `AssertionError: Torch not compiled with CUDA enabled` | **装了多余的 `pyzes`**（torch 只在 Linux 声明它）→ `device_count()` 第二次调用崩，`xpu_available` 变 False 后回落到 CUDA 分支 | `pip uninstall -y pyzes`，然后 `python -c "import torch; print([torch.xpu.device_count() for _ in range(3)])"` 应为 `[1,1,1]`（见 6.10） |
| CUTE 已绑定但某些工作流没变快 | `attention.py` 的 torch minor 白名单没跟上（本版已补 `(2,15)`）；上游只到 `(2,14)` | 确认插件是 20261130 版；自查 `_torch_supports_versioned_routes()` 应为 `True`（见 6.5） |

### 0xc0000139 报错：找不到指定的入口点

> 🎯 **一句话**：这是 **oneAPI runtime 三包比组件旧**，不是显卡驱动、不是显卡本身、也不是 wheel 坏了。本版双线的 kernel 与 aimdo 全部用 **oneAPI 2026.2** 编译，用户端必须配 **2026.2.0** 的 runtime 三包（装法见 1.1）。

**典型形态**（不同 ComfyUI / Python 版本措辞略有差异，认关键字就行）：

```text
OSError: [WinError 126] 找不到指定的模块。 Error loading "...\omni_xpu_kernel\_C.cp313-win_amd64.pyd"
```

```text
ImportError: DLL load failed while importing _C: 找不到指定的程序。
```

```text
[ERROR] 无法定位程序输入点 ... 于动态链接库 ...\sycl9.dll 上。
```

`0xc0000139` 的官方名是 `ERROR_ENTRYPOINT_NOT_FOUND`：**DLL 在，但它没有你要的那个导出函数** —— 典型的"版本太旧"，而不是"文件缺失"。

**为什么它特别容易误判**

- 报错点永远落在 `_C.cp313-win_amd64.pyd` 或 `torch_xpu.dll` 上，第一反应往往是"内核 wheel 坏了 / 驱动太旧"，于是重装 wheel、更新驱动、甚至装完整 oneAPI —— **都不解决**。
- 只升 `intel-sycl-rt` + `intel-cmplr-lib-ur` 时，`dumpbin` 看静态导入 **87/87 全部满足**，看起来完全正常；真正缺的是 `intel-cmplr-lib-rt` 里的 `ur_adapter_level_zero_v2.dll`，它**不在静态导入表里，要到 UR 初始化时才加载**。所以"符号检查通过"不能当结论。
- 与 6.11 的 `ur_loader.dll` 别名**不是一回事**：那个是 aimdo hook 静默降级，不报错、只是变慢；这个直接硬崩。

**三步定位**

**第 1 步：查三包版本**（唯一决定性证据）

```text
"<ComfyUI根>\python\python.exe" -m pip list | findstr /I "intel-sycl-rt intel-cmplr"
```

应输出三行，版本均为 `2026.2.0`。**只要其中一行是 `2026.1.2`，根因就定了**，后面两步只是确认。

**第 2 步：看报的是"模块"还是"入口点"**

| 报错关键字 | 含义 | 结论 |
|---|---|---|
| `WinError 126` / `找不到指定的模块` | 文件不存在 | 三包没装，或 torch 不是 XPU 版 |
| `0xc0000139` / `找不到指定的入口点` / `无法定位程序输入点` | 文件在、导出对不上 | **三包版本旧** |

两者处理是同一件事：把三包对齐到 2026.2.0。

**第 3 步：排除"装错架构线"**

```text
"<ComfyUI根>\python\python.exe" -c "import torch; print(torch.__version__)"
:: 必须输出 2.15.0+xpu
```

架构错装（B 系列装了 `dg2` 包，或 A770 装了 `bmg` 包）**不会**报 `0xc0000139`，报的是 target 或 torch 版本不符 —— 别混为一谈（见 2.1）。

**修复**

```text
"<ComfyUI根>\python\python.exe" -m pip install --no-deps intel-sycl-rt==2026.2.0
"<ComfyUI根>\python\python.exe" -m pip install --no-deps intel-cmplr-lib-ur==2026.2.0
"<ComfyUI根>\python\python.exe" -m pip install --no-deps intel-cmplr-lib-rt==2026.2.0
```

三条之间**不要启动 ComfyUI、不要 `import torch`**。装完立刻验证（必须连调三次，第一次必然"成功"）：

```text
"<ComfyUI根>\python\python.exe" -c "import torch; print([torch.xpu.device_count() for _ in range(3)])"
:: 应输出: [1, 1, 1]
```

**两个会让修复白做的操作**

| 操作 | 后果 |
|---|---|
| `pip install -U torch` "顺手升一下" | torch 的 XPU 依赖把 `intel-sycl-rt==2026.1.2` 写死了，`-U` 会**静默把三包拉回 2026.1.2**，等于白做 |
| 看到 `pip check` 报冲突就降版本 | 冲突是**预期**的（torch 声明 2026.1.2，你装了 2026.2.0），降回去就是把自己送回 `0xc0000139` |

**和其它"起不来"的区分**（一张表认全，都能导致启动失败，但根因完全不同）

| 现象 | 根因 | 去哪 |
|---|---|---|
| `0xc0000139` / 找不到指定的入口点 | runtime 三包旧 | 本节 |
| `WinError 126` / 找不到指定的模块 | 缺 `sycl9.dll`，或 torch 不是 XPU 版 | 1.1 |
| `device_count()` 第二次调用崩 → `Torch not compiled with CUDA enabled` | 装了多余的 `pyzes` | 卸载，见 6.10 |
| `_C` 报 target 不符 / `PyTorch 'x' does not match provider 'y'` | 装错架构线，或 torch 版本不匹配 | 见 2.1 / 6.2 |
| `runtime provider rejected: comfy_aimdo.xpu` | provider 锚与官方包不配对（不崩，只是退回官方包） | 见 6.7 |
| 启动正常但日志无 `DynamicVRAM support detected and enabled` | aimdo 没接管（不崩，只是没有显存换页） | 见 6.9 / 6.11 |

### ComfyUI 内核升级后的标准动作（重要）

每次升级 ComfyUI 内核后，按顺序执行：

1. **检查 kitchen**：启动日志里 `comfy_kitchen backend xpu` 是否 `available: True` → B 系列没有就对齐版本三角并重装 provider wheel（第 5 节）；A770 看 graft 日志 `Kitchen XPU backend grafted …` 是否在（3.1）
2. **检查 aimdo**：`pip show comfy-aimdo` **两线都须仍为 `0.6.0`**（ComfyUI 0.46.3 的 pin，都别动）—— 它是纯上游基线包，本身不含任何 XPU 代码；真正要查的是 `pip show comfy-aimdo-xpu-runtime` 有输出、且是对应架构那份（B 系列 `0.6.0`、A770 `0.6.1+xpu.2.g9bdb4fd`）。6.13 的崩溃守卫写在 provider 的 `_vendor/comfy_aimdo/model_vbar.py` 里，**装 provider 即生效，不需要升官方包**（**A770 见 6.7**）
3. **检查 torch**：版本变了 → 内核 wheel 需要重新编译（联系包提供者）
4. **检查节点**：`[OmniXPU]` 日志的 adapter 是否 still applied
5. **检查稀疏注意力**（B 系列）：**Model Sparse Attention** 节点是否存在 + `sparse_attention_adapter` 是否 applied


---

## 第五部分：实测数据与 FAQ

### 实测数据（Arc B580 / Windows）

| 工作流 | 优化前 | 优化后 | 提升 |
|---|---:|---:|---:|
| Krea2 GGUF Q4_0（8 步） | 4.00 s/it | 2.50 s/it | **+37.5%** |
| Lumina2 GGUF 混合量化 | — | 1.21 s/it | 正常水平 |
| Flux2 Klein FP8 | — | 3.16 s/it | fp8_gemm 生效 |

> 📌 **最近一次实测（B580 / torch 2.14 栈 / 20260928 版，升级上游 #732 后复测）**：ZIT_REDzimageTurbo2.0 INT8-ConvRot（8 步）——**整任务 75.29 s（~1.17 it/s）**，DiT 加载 **6850.19 MB**（= 20260921 基线 6850 MB，**显存占用无回归**）。
>
> ⚠️ **本版（20261130）没有重跑上面这张表**——那些数字来自 20260928 版基线，仍是目前最新的一组可比数据。本版 kernel 相对上一版**只多了一条算子**（#796 的 FP32 D72 vision attention），它作用在 **Qwen3-VL / Qwen3.5 系 vision encoder** 上：**MiniMax H3 图像编辑**（TE = Qwen3-VL-32B）与 **Qwen-Image 2.1 图像编辑**（TE = Qwen3-VL-8B）共用同一个 `Qwen35VisionAttention` 类，两者都会命中。**但它不碰 DiT 主链**——Qwen-Image 2.1 的 DiT（`model_type FLUX`）以及 Krea2 / Flux2 / Lumina 都不受影响，所以上表可以继续参照。
>
> ✅ **本版唯一带实测数值的结论**：FP32 D72 那条新算子在 B580 上对 FP64 参考的误差是官方 FP32 SDPA 的 **0.25×－0.69×**，`Inf` / `NaN` / `FLT_MAX` 与 ±2¹²³ 级极值行为全部与参考一致——**先保证数值不劣于官方路径**。速度收益取决于 **vision 序列长度**（图像分辨率越高越长；上游在 B70 上实测 8 MP 时该调用 0.635 s → 0.297 s），本指南不给具体倍数。
>
> 📌 **新增的 `comfy-mono-decode-xpu` 本指南未做端到端实测**：它只影响 Qwen3.5-9B 的 decode，与上面几个工作流无关。上游在 B70 上给出显著提升，但明确写了 **B580 只做过功能验证、未做性能验证**——所以本指南**不给 B580 的性能承诺**，只保证「装了能跑、关掉能退」。
>
> 该次的实测证据：**kitchen xpu 后端在服务 INT8 路径**（`Native ops: int8_tensorwise`），**omni_xpu_kernel 在服务 norm 与 CUTE attention**（`[OmniXPU] norm first use` / `attention CUTE #1..#3`）。两条**不同加速链**同时出现在一段日志里是正常的（见 FAQ Q3）。
>
> ✅ **20260921 版曾标注的最大风险点已排除**：内核 INT8 路径传入 `input_act='rms_norm'` 曾被认为会硬崩；实测 xpu 后端有**独立前置分支**走原生 `kitchen.rms_norm_*_int8` 并置 `input_act=None` 后再入 `_INT8_LINEAR_INPUT_ACTS`（该枚举本就不含 `rms_norm`），**不会崩**。
>
> ⏱️ 相对 20260921 基线的 71.79 s，75.29 s 属**正常波动区间**（同一工作流、同一模型、8 步；差异主要来自加载与首次运行开销），**不是性能回归**。

### FAQ


**Q1：A 系列（A770）和 B 系列（B580/B70）区别？**
A：架构不同（DG2 vs BMG），内核 wheel 不通用，**注意力引擎也不同**——A770 走 **ESIMD/DPAS 侧车**，B 系列走 **CUTE / sol_attn**（对照见 6.9）。**两线分包**：B 系列文件在 `B系列(bmg)/`，A 系列文件在 `A770(dg2)/`，各自的 kernel wheel 与插件 zip **不要交叉装**。
两线的"第三件"也不一样：

- **kitchen**：B 系列要单独装 `B系列(bmg)/` 的 `comfy_kitchen_xpu_runtime-0.2.41`（manifest `xpu_targets` 含 `bmg`+`dg2`，但请按线使用）；**A770 不需要**——插件自带 `vendor/kitchen`，import 时把 XPU 后端 graft 进官方 `comfy-kitchen`。
- **aimdo**：两线各一份，**版本号与锚不同**——B 系列 `0.6.0+torch215.bmg.oneapi262`（锚只有 `["0.6.0"]`）、A770 `0.6.1+xpu.2.g9bdb4fd`（锚五值，含 `0.6.0`）。**装错架构默认不会报错**（`xpu_targets` 只在设了 `OMNI_IMAGE_XPU_TARGET` 时才校验，见 6.2），请按 `pip show` 的 Version 认线（见 6.7 / 6.9）。


**Q2：需要安装 oneAPI 吗？**
A：**不需要**。oneAPI 只是编译内核时的工具；runtime 的 DLL 依赖（sycl9 等）由 torch 2.15 环境自带。前提是 torch 必须是 2.15.0+xpu（与内核 wheel、aimdo provider 配对）。


**Q3：kitchen 和 OmniXPU 是重复的吗？**
A：不是。OmniXPU 负责"接进 ComfyUI"（patch 模型层），kitchen 负责"算子分发"（路由到内核）。两者配合才完整；GGUF 加速主要靠 kitchen。


**Q4：aimdo 为什么单独一个 provider 包？**
A：官方 `comfy-aimdo` 只做 CUDA/ROCm 等后端，Intel XPU 的实现由社区 fork 维护，且必须与官方包**精确配对**（provider 内部写死了可接受的官方版本）。打包成独立 provider 后：官方包由 pip 正常管理、XPU provider 常驻 site-packages，**升级 ComfyUI 不再互相覆盖**。不匹配时是"响亮失败"（明确拒绝 + 退回纯官方路径），不会半残运行。


**Q5：稀疏注意力（Model Sparse Attention）是什么？支持哪些工作流？**
A：训练无关的**稀疏注意力**（底层源自 Sol-Attn，arXiv 2607.24027，NVlabs Sana 团队）——只计算部分 token 对，加速**长序列**自注意力。**本版起由 ComfyUI 0.35.0+ 内置节点提供**（旧 `ComfyUI-SolAttn_xpu` 与 **Patch Sol-Attn** 工作流入口均已弃用）。**不限于 H3/Wan**：D128 长序列工作流（Flux / Qwen-Image / Sana / 高分辨率 DiT）都可试；不匹配的注意力形状自动回退 dense（安全无副作用）。内置节点提供 **SOL / SLA / VSA** 三种方法，各有完整配方（见第三部分 4.2）。


**Q6：Sol-Attn 只有 B 系列能用？A770 行吗？**
A：**仅限 B 系列（BMG）**。内核 `cute.sol_attn` 是 BMG 专属（编译目标 bmg-g31），**A770（DG2）不支持**——CUTE 注意力全家（d128/H3 VAE/Wan cross/sol_attn）在 A 系列上都没有。**实读证据**：dg2 kernel wheel 的 102 个条目里**没有 `cute/cute_fmha_torch*.pyd`**（插件里那些 CUTE 路由代码因此永远加载不到原生算子），只有 ESIMD 侧车 `lgrf_uni/lgrf_sdp*.pyd`；插件侧 `_VALIDATED_ROUTED_TORCH_BY_TARGET` 也没有 `dg2` 条目。A770 请用社区 A 系列内核（Blackwood416 fork，DPAS 融合算子路线）。


**Q7：CUTE 不是只支持 Linux 吗？Windows 怎么也有了？**
A：原本是——PR#659 之前 Windows 编译直接拒编 CUTE（setup.py raise）。**PR#659（2026-09-01 合并）起 Windows 正式支持 CUTE + Sol-Attn**（b2 内核），但仅验证 BMG 目标。Windows 上默认仍走 torch SDPA，须设 `OMNI_ATTN_BACKEND=cute` 才启用 CUTE 路由。


**Q8：`OMNI_ATTN_BACKEND=cute` 和 `=torch` 什么关系？**
A：`cute` = **CUTE 优先 + 形状不匹配自动回退 torch SDPA**（安全）；`torch` = 强制纯 SDPA（完全不 patch）。cute 用 fp32 累加（大激活如 Qwen-Image 不溢出，优于 ESIMD 的 fp16 累加）。故障排查/A-B 对比时手动切回 `torch` 即可。


**Q9：加了 Model Sparse Attention 节点但感觉没效果？**
A：先确认**是否命中**：把节点的 `verbose` 打开，去 `BlockSparseAttention` 日志里看究竟是「稀疏执行」还是「为何仍是 dense」。注意**短于 `min_tokens`、被排除的 block、以及稀疏窗口外的步仍走 dense——这是预期行为**，不是没生效。也可能注意力在总耗时占比小（短序列/少步数）导致收益不明显。


**Q10：启用稀疏注意力需要什么？**
A：本版三层门槛：① 内核 **b2+**（含 `cute.sol_attn`，`supports_sol_attn()` 为 True）② `OMNI_ATTN_BACKEND=cute`（CUTE 优先、形状不匹配自动回退 torch SDPA）③ 工作流加内置 **Model Sparse Attention** 节点并选 method + 显式设参数。前提注意力形状匹配（BF16 BTHD D128）。**不再需要** `SOL_ATTN_XPU_EXPERIMENTAL=1`、独立 Sol 节点或 Triton；另需把旧 `ComfyUI-SolAttn*` / `ComfyUI-SolAttn_triton` 移出 `custom_nodes`（会抢注册同名 attention 函数）。


**Q11：Qwen-Image 能用稀疏注意力吗？**
A：可以试——bf16 + D128 + 长序列（实测 seq=4224）匹配，cross-attention（图像↔文本）部分预期 dense（不稀疏）。命中与否以节点 `verbose` 日志为准；不匹配自动回退，不会崩。

**Q12：`comfy-mono-decode-xpu` 到底是插件还是 whl？我该按哪套流程装？**
A：**插件**（ComfyUI 自定义节点），不是 provider whl。判据：`pyproject.toml` 里有 `[tool.comfy]` 段（Registry 自定义节点元数据）、根 `__init__.py` 是节点入口且 `NODE_CLASS_MAPPINGS = {}`（**不注册任何节点**）、**没有** `provider.json` 和 `compatible_versions` 锚、产物是原地编出来的 `_C.cp313-win_amd64.pyd`。所以：**解压 zip 到 `custom_nodes`，不要 `pip install`**，也不要用"查 wheel 版本"那套方法核对它——它 `version = "0.1.0"` 永远不变，只能按 commit 认。详见第 8 节。


**Q13：B 系列 aimdo provider 是 0.6.0、A770 是 0.6.1+xpu.2.g9bdb4fd——官方包要跟着升吗？**

A：**provider 版本号不同是设计，但官方包两线都用 `0.6.0`，谁都不要动。**

- B 系列那份 provider 的锚**只写 `["0.6.0"]`**，严格对齐 ComfyUI `requirements.txt` 的 `comfy-aimdo==0.6.0`；换成别的版本会被**明确拒绝**。
- A770 那份是社区 fork 自己的版本线（`+xpu.2.g9bdb4fd` 是 fork 里的真版本号），锚接受 **`0.5.5` / `0.5.6` / `0.6.0` / `0.6.1` / `0.6.1+xpu.2.g9bdb4fd`** 五档——`0.6.0` 命中，**所以官方包保持不动即可**。
- **版本配对的判据只有这一条**：「provider 锚 ∋ 已装官方包版本」——它**只管版本**；能否真正激活还要 torch 精确等于 `2.15.0+xpu`、平台在清单支持列表内（见 6.2）。

**顺带纠正一个旧说法**：以前本指南写「A770 要升官方包到 `0.6.1`，因为 6.13 的崩溃修复在官方包里」——**这是错的**。官方 `comfy-aimdo` 是纯上游 CUDA/ROCm 包，`0.6.0` 与 `0.6.1` 的 `model_vbar.py` **逐字节相同（6,881 B）**、**完全不含 XPU 代码**；6.13 的守卫在 **provider 的 `_vendor/comfy_aimdo/model_vbar.py`（35,756 B）** 里，插件加载 provider 时把它**前置**到 `comfy_aimdo.__path__`（`runtime_bootstrap.py:485`），运行时命中的就是它。**装 provider 就等于修复生效**，升官方包既无必要、还会让对齐脚本报 pin 不一致。详见 6.13。


---

## 第六部分：内核升级后的组件检查与恢复

> 升级 ComfyUI 内核后（如 0.34.x → 0.35.x），按本部分检查 XPU 加速组件是否受影响、如何恢复。
> 本部分为通用方法，不依赖具体版本号；恢复时以**本包内提供的文件**为准（版本以本包为准）。

### 6.1 总览

| 组件 | 升级会被覆盖吗 | 恢复方式 | 需要重新编译吗 |
|---|---|---|---|
| omni_xpu_kernel | ❌ 不会（requirements 无声明） | 通常无需操作 | 仅当 torch 升级时 |
| comfy-kitchen | ❌ **不会**（provider 架构，与官方解耦） | 版本三角变化时重装本包 provider wheel | 否（纯 python） |
| ComfyUI-OmniXPU | ❌ 不会（custom_nodes 不被动） | 一般无需 | 否 |
| 稀疏注意力（B 系列） | ❌ 不会（ComfyUI **内置**节点，随 ComfyUI 一起升级） | 确认 `sparse_attention_adapter` applied；旧 `ComfyUI-SolAttn*` 请移出 `custom_nodes` | 否（纯 python） |
| comfy-aimdo | ❌ **不会**（20260912 起为 provider 架构，与官方解耦） | 版本三角变化时重装本包 aimdo provider wheel | 否（wheel 含编译好的 dll） |

> **A770 补充**：**A770 不需要 kitchen provider**——插件自带 `vendor/kitchen`，import 时把 XPU 后端 graft 进官方 `comfy-kitchen`（装了 provider 则自动让位）；**aimdo provider 分线**（B 系列 `0.6.0+torch215.bmg.oneapi262`、A770 `0.6.1+xpu.2.g9bdb4fd`，**两线锚不同**：B 系列只有 `["0.6.0"]`、A770 收 `["0.5.5","0.5.6","0.6.0","0.6.1","0.6.1+xpu.2.g9bdb4fd"]`，装错架构会被拒，见 6.7）。A770 的**内核走 `dg2` 线、由社区独立发版**，不跟随官方版本号（本版恰好都到了 `0.2.0b3`，属巧合，不代表以后同步）。A770 的恢复与升级见本包 `A770(dg2)/` 或社区 release 页，详见 6.9。

### 6.2 provider 的「双锚」：ComfyUI 一抬依赖，provider 就可能失效

> 本小节解释一个高频现象：**升级 ComfyUI 后 XPU 加速"还在、但变慢了"**。结论是 provider 被"响亮地拒绝"了，不是装坏了。

**provider 不是"装一次就永久有效"**——每次启动都会做一遍校验，**两个版本锚**任一不满足即被拒（另有平台与清单结构校验）：

| 锚 | 校验内容 | 当前值 |
|---|---|---|
| ① 官方包版本 | provider 清单里写死 `compatible_versions`，必须**命中**已装官方版本。**单值 = 精确匹配；多值 = 允许其中任一个**（本版 A770 的 aimdo 就是五值） | kitchen `["0.2.41"]`；aimdo B 系列 `["0.6.0"]`、A770 `["0.5.5", "0.5.6", "0.6.0", "0.6.1", "0.6.1+xpu.2.g9bdb4fd"]` |
| ② PyTorch 版本 | 必须**精确等于** provider 清单里的 `torch_version` | `2.15.0+xpu` |

> 📌 **还有一条“条件触发”的架构校验**：插件只在环境变量 `OMNI_IMAGE_XPU_TARGET` 被**显式设置**时才比对 `xpu_targets`（`runtime_bootstrap.py:236-239`）。本指南与插件都**不会**替你设它，所以**默认状态下装错架构不会被拦**——provider 照样激活，只是跑的是另一条线的实现（A770 装成 B 系列那份，就连 6.13 的守卫一起丢了）。想把它当硬门禁，启动前设 `set OMNI_IMAGE_XPU_TARGET=dg2`（A770）或 `bmg`（B 系列）。

**为什么要有锚**：provider 的 `_vendor/` 目录里装的是"某个官方版本对应的 XPU 实现"，而官方包提供的是 API 契约。官方换版本意味着契约可能变——这时**明确拒绝**比"看起来能跑"更安全。

**关键：官方包版本由 ComfyUI 自己决定，而且变得很勤**

```text
ComfyUI\requirements.txt 固定了官方版本：
    comfy-kitchen==0.2.41
    comfy-aimdo==0.6.0
```

**0.45.2 那一跳 pin 动了半格**：`comfy-kitchen` `0.2.40` → **`0.2.41`**，`comfy-aimdo` 保持 `0.6.0`。而 **本版（对齐 ComfyUI 0.46.3）pin 一个都没动**。下表把历次抬升摊开：

| 包 | 变化前（20261026 版） | 中间态（20261031 起） | 本版及之后（0.45.2 起） | 说明 |
|---|---|---|---|---|
| comfy-kitchen | 0.2.39 | 0.2.40 | **0.2.41** | 0.43.x 那一跳抬到 0.2.40；**0.45.x 这一跳抬到 0.2.41** |
| comfy-aimdo | 0.5.6 | 0.6.0 | **0.6.0（未变）** | 只在 0.43.x 抬过一次，0.45.x 与 0.46.x 都没有动它 |

> ✅ **0.46.x 这一跳：pin 一个都没动**（仍是 `comfy-kitchen==0.2.41` / `comfy-aimdo==0.6.0`）→ **kitchen provider 与 B 系列 aimdo provider 都不用换**。这是本指南历史上第一次「ComfyUI 升版本、provider 不用重打」。⚠️ 但 0.46.x 有一处**行为**变化：`dynamic_vram_supported()` 只认 NVIDIA / AMD，**Intel 卡必须显式带 `--enable-dynamic-vram`**（见 6.12）。

> ✅ **这次又被验证一遍**：0.43.x 那一跳抬的是 `comfy-kitchen==0.2.40` + `comfy-aimdo==0.6.0`；到了 **0.45.x，`comfy-kitchen` 再抬到 `0.2.41`，kitchen provider 就得跟着重打一份**（本包这份就是，见第三部分第 5 节 / 6.4）。而 `comfy-aimdo` 仍然停在 `0.6.0`，**aimdo provider 一行没动、也无需重装**。这再次说明：**ComfyUI 每次抬依赖，provider 都要跟着重打**，不存在「装一次管很久」。

> ⚠️ **别只看版本号**：这些是**独立于 ComfyUI 版本号**的提交（如 `Update comfy-kitchen version to 0.2.33`）。也就是说，**不必等到"升级到新版本号"**——一次普通的 `git pull` 就可能撞上。

**一旦失配长什么样（响亮失败，不崩）**——下面是上游 pin 抬升过程中**两次真实失配的原始日志**（**历史示例**，取自 2026-09 期间；本版已全部对齐，正常不会出现）：

```text
[WARNING] [OmniXPU] runtime provider rejected:
    comfy_kitchen.xpu: official comfy-kitchen 0.2.35 is incompatible; provider accepts ['0.2.37']
    comfy_aimdo.xpu: official comfy-aimdo 0.5.5 is incompatible; provider accepts ['0.5.3']
```

→ 该 provider 被**跳过**，ComfyUI **照常启动**，相关加速回落 PyTorch 慢路径——**不崩，但明显变慢**。

**升级 ComfyUI 之后，建议跑一次自检**

```python
python -c "import importlib.metadata as m; print('kitchen 官方', m.version('comfy-kitchen'), '| provider', m.version('comfy-kitchen-xpu-runtime')); print('aimdo   官方', m.version('comfy-aimdo'), '| provider', m.version('comfy-aimdo-xpu-runtime')); print('torch', m.version('torch'))"
```

再对照 ComfyUI 里的实际要求（Windows）：

```text
findstr /b "comfy-kitchen comfy-aimdo" ComfyUI\requirements.txt
```

判读规则：

| 现象 | 含义 | 处理 |
|---|---|---|
| requirements pin = 官方实装 = provider 锚 | 对齐 | 无需操作 |
| requirements pin 变了、官方包也跟着变了 | **① 号锚过期** | 换装锚定新版本的新 provider wheel |
| 官方包没变，但 torch 变了 | **② 号锚过期** | 换装按新 torch 重打的 provider wheel |

> 💡 **懒人版：本包提供了一个自检脚本** `check_provider_alignment.py`（在包根目录）。用 ComfyUI 自带的 python 跑一次，上面这些结论会自动成表输出，并直接给出建议动作：

```text
<你的ComfyUI>\python\python.exe check_provider_alignment.py --comfy-root <你的ComfyUI>
```

- 退出码 `0` = 全部对齐；`1` = 有需处理项（会自动列出问题与建议操作）
- 加 `--quiet` 只输出结论行，便于配合批处理 / 自动化调用
- 也可不传参数：脚本会自动探测 ComfyUI 根目录（也认环境变量 `COMFY_ROOT`）
- 它还会顺带检查：vendor 文件哈希是否完整、OmniXPU 插件是否在位、**是否两个 SolAttn 插件抢注册**、aimdo 旧版残留

**三类组件"怕的东西"各不相同**

| 组件 | 绑定对象 | ComfyUI 抬依赖 pin 后 |
|---|---|---|
| omni_xpu_kernel | PyTorch（ABI） | ✅ 不受影响（不在 requirements 里） |
| comfy-kitchen / comfy-aimdo provider | 官方包版本 + PyTorch | ❌ 需重打（**响亮失败**） |
| ComfyUI-OmniXPU | ComfyUI 内部 API | ⚠️ 不会被覆盖，但 adapter 可能**静默失效** |

> ⚠️ **最需要警惕的反而是最后一行**：provider 失效会打 warning，而 OmniXPU 的 adapter 找不到 patch 目标时，只体现为日志里一行从 `xxx_adapter: applied` 变成 `xxx_adapter: skipped`——**功能没了却不报错**。升级后请主动核对启动日志里的 adapter 列表（见第四部分「验证③」）。

### 6.3 omni_xpu_kernel：通常不用管

- **为什么安全**：`ComfyUI\requirements.txt` 里没有 kernel 条目 → 升级脚本不会重装
- **检查**（可选）：

```python
F:\ComfyUI-aki-v3\python\python.exe -c "import torch; torch.xpu.init(); import omni_xpu_kernel; print(omni_xpu_kernel.__version__, omni_xpu_kernel.is_available())"
```

- 期望：当前版本号 + `True`
- ⚠️ **唯一例外**：torch 版本变了（kernel 按特定 torch ABI 编译）：

```python
F:\ComfyUI-aki-v3\python\python.exe -c "import torch; print(torch.__version__)"
```

- torch 未变 → 不用管；torch 变了 → kernel 加载失败，需**按新 torch 重新编译**（参考内核编译说明）

### 6.4 comfy-kitchen：provider 架构下不再被覆盖

- **旧版问题**（≤20260901 的 0.2.31.post1 整包）：`requirements.txt` 固定官方 kitchen → 升级时被官方纯版覆盖（xpu 后端丢失）
- **新版机制**（provider 架构）：官方 comfy-kitchen 由 pip 管理、XPU provider（`comfy_kitchen_xpu_runtime`）常驻 site-packages，二者解耦
- **⚠️ 但版本三角要跟着走**：ComfyUI 抬高官方 pin（本版就是 0.2.40 → 0.2.41，ComfyUI 0.45.x 那一跳）时，provider 的 `compatible_versions` 锚会对不上 → provider 被明确拒绝、路由回落慢路径。**这是"响亮失败"，不崩**
- **检查**：

```text
python -m pip show comfy-kitchen-xpu-runtime   :: 有输出 = provider 已装
python -c "import importlib.metadata as m; print(m.version('comfy-kitchen'))"   :: 官方包版本
```

- **验证 xpu 路由**：重启 ComfyUI 看启动日志 `comfy_kitchen backend xpu: {... 'available': True ...}`；或先模拟 prestartup 激活 provider 再独立验证：

```python
F:\ComfyUI-aki-v3\python\python.exe -c "import sys; sys.path.insert(0,'ComfyUI/custom_nodes/ComfyUI-OmniXPU'); import runtime_bootstrap as rb; rb.bootstrap(); import comfy_kitchen as ck; x=ck.list_backends().get('xpu',{}); print(x.get('available'), len(x.get('capabilities') or []))"
```

- 期望：`True` + capabilities 数量 > 0
- **恢复**：provider 与官方包版本不再配对 → 换装锚定新版本的本包 provider wheel（`pip install --force-reinstall --no-deps`），再重启 ComfyUI

### 6.5 ComfyUI-OmniXPU：目录安全，看启动日志

- custom_nodes 目录由用户手工管理，升级脚本不碰
- **检查**：`custom_nodes\ComfyUI-OmniXPU\adapters` 目录完整——⚠️ **两条线的 adapter 集完全不同，不要拿对方的名单去核对**：

| 类别 | B 系列（官方，bmg） | A770（社区 fork，dg2） |
|---|---|---|
| 本版新增 | `adapters/aimdo_memory_compiler.py`（+4 行：完成态同步屏障）、`compiler_compat.py`（+1 行：`synchronize` 签名白名单）——**#769 只改这 2 个代码文件，不新增文件（另 `README.md` +3/−1）** | **A770 那份本版共 35 个 Component**：含 `host_kv_cache.py`、`minimax_compat.py`、`moss_image_compat.py`、`qwen21_cache_compat.py`、`qwen3vl_compat.py`、`cast_buffer_lifetime.py`、`writable_weights.py`、`xpu_ram_staging.py`、`int4_gemm.py`、`int8_direct_cast.py`、`seedvr_cat_pad.py`、`kitchen_compat.py`、`rms_rope.py`、`nodes/sdp_cache.py`；**另新增 `vendor/kitchen/`（14 个 py 的厨房后端快照）+ `patches/kitchen_backend.py`（graft 逻辑）**，以及 `tests/`（7 个自测脚本）、`UPSTREAM_README.md` |
| 注意力 | `attention.py`（CUTE 路由）、`h3_rms_modulation.py` | `attention.py`（ESIMD/DPAS 路由）、`rms_rope.py`、`sdp_cache_lifecycle.py` |
| 量化 | `fp8_gemm.py`、`int8_ffn.py` | `fp8_gemm.py`、`int8_ffn.py`、`int4_gemm.py`、`int8_direct_cast.py`、`int8_native_gate.py` |
| 兼容桥 | — | `kitchen_compat.py`（A770 专属）+ **`patches/kitchen_backend.py`**（把 `vendor/kitchen` 的 XPU 后端 graft 进官方包，B 系列没有这个文件） |
| 内存 / 种子 | `seedvr_capacity.py`、`seedvr_cat_pad.py` | `dynamic_vram.py`、`lora_memory.py`、`seedvr_capacity.py`、`seedvr_cat_pad.py`、`large_video_preprocess.py` |
| `fixes/` | `legacy_interpolate.py`、`legacy_median.py`、`seedvr_ada.py` | 同上 + **`seedvr_vae_decode.py`**（A770 独家） |
| `nodes/` | — | 含 `sdp_cache.py` |

- **验证**：启动日志应见 `[OmniXPU] xxx_adapter: applied`（A770 另有 `a770_*` 前缀的专属桥）；若缺失或报 patch 目标找不到 → 内核 API 变了，需等插件更新
- **恢复 / 升级**：重新解压本包对应的 zip 到 `custom_nodes\`——B 系列用 `B系列(bmg)\ComfyUI-OmniXPU.bmg-20261130.zip`，A770 用 `A770(dg2)\ComfyUI-OmniXPU.dg2-20261130.zip`（**A770 的 zip 里 `vendor/kitchen` 必须完整**，否则厨房加速会退化为纯 eager）
    - 🔴 **升级前先把旧目录整个删掉，再解压**：`custom_nodes\ComfyUI-OmniXPU` 直接覆盖解压**不会删除**旧版本里已废弃的文件。**尤其是之前把 bmg 版和 A770(dg2) 版混装在同一目录过的人**——会残留 5 个 bmg 专属文件和旧的 `__init__.py` / `qwen3vl_compat.py`，症状是启动时报一堆找不到的 patch 目标、或 adapter 走错分支。正确做法：先 `rmdir /s /q custom_nodes\ComfyUI-OmniXPU` → 再解压 → 重启。
    - 🆕 **`dg2-20261130` 还修了一个视觉塔崩溃**：`Qwen35VisionModel.rot_pos_emb` 里 `freq_table[pos_ids]` 会触发 `UR_RESULT_ERROR_DEVICE_LOST (20)`（上游 `ComfyUI-OmniXPU#15`）。本版 A770 插件的 `adapters/qwen3vl_compat.py` 里加了 `safe_rot_pos_emb` 补丁；**B 系列那份插件没有这个文件**（官方线未受影响）。

### 6.6 稀疏注意力（ComfyUI 原生节点）：升级后的验证与恢复（仅 B 系列）

- **本版起不再随包提供 `ComfyUI-SolAttn` 插件**——ComfyUI 0.35.0+ **内置** **Model Sparse Attention** 节点，上游已把旧的 **Patch Sol-Attn** 入口标记为 deprecated。装过旧插件的，按第三部分 4.3 迁移后**把它移出 `custom_nodes`**。
- **ComfyUI 升级影响**：内置节点随 ComfyUI 一起走，**不需要重装任何东西**；但**稀疏资格的判定契约可能变**——ComfyUI-OmniXPU 的 `sparse_attention_adapter` 会随之失效（静默 skipped）。
- **验证（ComfyUI 升级后）**：
    1. 节点存在：节点搜索里能找到 **Model Sparse Attention**，无 import 报错
    2. adapter 生效：**OmniXPU Status** 节点报 `sparse_attention_adapter: applied`
    3. 底层能力在位：kitchen xpu backend 的 capabilities 里有 `sol_attn`（见第四部分验证③）
    4. **实跑**：把稀疏节点 `verbose` 打开，日志里能看到稀疏执行；**整段输出画面连贯、尺寸 / 时长 / 音频可用**
    5. 启动 bat 里**没有**遗留的 `SOL_ATTN` / `SOL_ATTN_XPU_EXPERIMENTAL`（旧设置应删掉）
- **恢复**：
    - adapter 被 skipped → 等 ComfyUI-OmniXPU 更新（上游改资格契约时必须跟）
    - 节点缺失 → 确认 ComfyUI ≥ 0.35.0（本版基准 0.46.x）
    - 万不得已回退旧插件路线：把备份的插件放回 `custom_nodes` 并恢复 `SOL_ATTN_XPU_EXPERIMENTAL=1`（**不推荐**，上游已弃用）

### 6.7 comfy-aimdo：provider 架构（两线各一份）

- **旧版问题**（`deploy.bat` 覆盖 `site-packages\comfy_aimdo`）：官方包一旦更新，覆盖内容即失效，需重新 deploy
- **新版机制**：官方 `comfy-aimdo` 由 pip 管理（ComfyUI 0.46.x 对应 **0.6.0**），XPU provider（`comfy-aimdo-xpu-runtime`）独立常驻 → 二者解耦，升级互不影响
- ⚠️ **本版两线各一份**，按显卡装对应那份：

| 线 | 文件 | provider 版本 | `xpu_targets` | `torch_version` | 锚定官方版本 | 与 0.46.x 的 pin（0.6.0） |
|---|---|---|---|---|---|---|
| B 系列（bmg） | `B系列(bmg)/comfy_aimdo_xpu_runtime-0.6.0+torch215.bmg.oneapi262-cp39-abi3-win_amd64.whl`（rev `6472c2dd`） | 0.6.0 | `["bmg"]` | `2.15.0+xpu` | `["0.6.0"]` | ✅ 精确一致 |
| A770（dg2） | `A770(dg2)/comfy_aimdo_xpu_runtime-0.6.1+xpu.2.g9bdb4fd-cp39-abi3-win_amd64.whl`（rev `9bdb4fd0`） | 0.6.1+xpu.2.g9bdb4fd | `["dg2"]` | `2.15.0+xpu` | `["0.5.5", "0.5.6", "0.6.0", "0.6.1", "0.6.1+xpu.2.g9bdb4fd"]` | ✅ 命中 `0.6.0`（**官方包保持不动**） |

- ✅ **两线都能激活**：ComfyUI 0.46.x 把官方包 pin 到 `0.6.0`；B 系列锚严格等于 `["0.6.0"]`，A770 锚是五值集合、**同样含 `0.6.0`**；两份的 `torch_version` 都精确等于 `2.15.0+xpu`。
- ✅ **A770 不需要额外配平**：那份 provider 虽按 `0.6.1` 版本线构建，但 XPU 实现与 6.13 的 VBAR 守卫**全在 provider 自己的 `_vendor/comfy_aimdo/`（`model_vbar.py` 35,756 B）里**，插件加载 provider 时整体接管官方模块。官方包保持 `0.6.0` 即可，**不要升 `0.6.1`**（详见 6.13）。
    - 本版 B 系列 wheel 的 `provider.json` **实读核实**：`provider_distribution.version 0.6.0` / `compatible_versions ["0.6.0"]` / `source.revision 6472c2dd…` / `xpu_targets ["bmg"]` / `platforms ["linux","win32"]` / `native_artifacts` 1 个（`aimdo_xpu.dll` **253,440 B**，sha256 `A4D7FDB6…`，**89 个导出**，含 writable VBAR 三件）/ vendored 11 个文件 / 包内 19 条目。
    - A770 那份同样实读：`provider_distribution.version 0.6.1+xpu.2.g9bdb4fd` / `compatible_versions` 五值 / `source.revision 9bdb4fd0…` / `xpu_targets ["dg2"]` / `aimdo_xpu.dll` **265,216 B**，sha256 `7C2D09E8…`，**93 个导出**（同样有 writable VBAR 三件）/ vendored 11 个文件 / 包内 19 条目。⚠️ 它的 `source.repository` 仍是 `xiangyuT/comfy-aimdo-xpu`（fork 保留上游 URL），而 A770 插件的 provider 契约校验的正是这个字符串——**两者一致，不会报 `source repository is not the registered contract`**。

    唯一要小心的是**别装错架构**：`xpu_targets` 不同（B 系列 `["bmg"]`、A770 `["dg2"]`），而**这一条默认不是门禁**（插件只在设了 `OMNI_IMAGE_XPU_TARGET` 时比对，见 6.2），装错不会报错。实际后果更值得留意：B 系列那份的 `_vendor/comfy_aimdo/model_vbar.py` 只有 **30,252 B、不含 6.13 的批处理命令列表守卫**（那是 A770 那份 35,756 B 版本才有），装到 A770 上等于主动放弃 `0xC0000005` 修复。

    ⚠️ **不要靠改版本号 / 改 manifest 字段 / 降级官方包来"凑"通过**——锚的作用正是拦住"官方契约 ≠ 实现"，`xpu_targets` 则标明"这份实现属于哪条线"（默认不拦，需显式开 `OMNI_IMAGE_XPU_TARGET` 才校验，见 6.2）。
- **检查**：

```text
python -m pip show comfy-aimdo-xpu-runtime   :: 有输出 = provider 已装
::   看 Version 判断装的是哪条线：0.6.0 = B 系列；0.6.1+xpu.2.g9bdb4fd = A770
python -c "import importlib.metadata as m; print(m.version('comfy-aimdo'))"
::   B 系列应为 0.6.0（ComfyUI 0.46.x 自带的那份，别动）
::   A770 也应为 0.6.0（保持 ComfyUI 的 pin，别动；升 0.6.1 只会让对齐脚本报警，与 6.13 的守卫无关）
```

- **验证**：启动日志出现两条 XPU 独占行 + `DynamicVRAM support detected and enabled`；启动 bat 里有 `--enable-dynamic-vram`
- **恢复**：provider 与官方包版本不再配对 → 换装锚定新版本的本包 provider wheel 再重启（**两线都建议加 `--force-reinstall --no-deps`**；A770 换装 `+xpu.3` / `+xpu.4` 时同版本号覆盖不加会被 pip 跳过）
- **注意**：内核升级后需**实测工作流**（aimdo 与 ComfyUI 接口联动，验证无回归）

**本版新增：AIMDO XPU memory compiler 诊断（默认关闭，普通用户无需理会）**

> 📌 **仅 B 系列**：这套诊断在 A770 那份插件里**不存在**（`aimdo_memory_compiler.py` / `compiler_compat.py` / `aimdo_release_compat.py` 三个文件都没有），A770 用户可跳过本小节。

20261026 版 OmniXPU 新增 3 个文件，为 AIMDO 的 **memory compiler**（记录/回放显存分配图）提供诊断适配；20261026 版又给这套诊断补了 1 处**完成态同步屏障**（`aimdo_memory_compiler.py` +4 行：非 recording 分支在 `checked close` 释放 backing 前先 `mm.synchronize()`），并在 `compiler_compat.py` 的签名白名单里补了 `"synchronize": ()`：

| 项 | 说明 |
|---|---|
| 开关 | **默认关闭**。需显式设 `AIMDO_XPU_NATIVE_OWNER_DIAGNOSTIC=1` 才启用；`=0` 或不设即关闭 |
| 涉及的 3 个新文件 | `adapters/aimdo_memory_compiler.py`、`compiler_compat.py`、`aimdo_release_compat.py` |
| 启动日志字段 | 关闭时 `bootstrap()` 输出 `"memory_compiler": {"status": "disabled"}`（本版实测默认态） |
| 何时需要 | **只在**你想给上游反馈 AIMDO 在 XPU 上的分配图问题、且愿意自行构建 sidecar 时。**日常使用请保持默认关闭** |

> ⚠️ **上游明确的三条限制**：
> ① **XPU 的 memory compilation 本身尚不支持**——只是**诊断接口**在；DynamicVRAM 的模型权重卸载**照常可用**，不受影响。
> ② **该诊断做的是"接口契约"校验，不是 AST/源码哈希白名单**。上游还记录了一个**已知升级限制**：它依赖 prompt worker 用 `PromptQueue.get_flags(reset=True)` 消费标志位；若将来 worker 改成 `get_flags(reset=consume)` 且 `consume` 为假，预检会**通过但静默跳过**部分缓存清理。→ **升级 ComfyUI 到改动过该语义的版本时，先设 `AIMDO_XPU_NATIVE_OWNER_DIAGNOSTIC=0`**。
> ③ 该诊断一旦接管后若发现 runtime 接口变化会**停止启动**（native allocator 无法原地卸载），需关掉诊断重启。

### 6.8 升级后标准动作

0. **先跑一次 provider 对齐自检**（见 6.2）→ 一屏看清两个 provider 的锚是否还成立，再决定要不要动别的地方
1. **查 torch 版本** → 决定 kernel 是否需要重编译
2. **检查 kitchen 后端**（必做）→ B 系列：`pip show comfy-kitchen-xpu-runtime` + 官方包版本是否与锚一致（0.2.41）+ OmniXPU provider active；A770：看启动日志有没有 `Kitchen XPU backend grafted onto comfy-kitchen 0.2.41 …` + `Kitchen backend priority: ['xpu', …]`
3. **看 OmniXPU 启动日志** → adapter applied 是否完整
4. **查稀疏注意力**（B 系列）→ 内置 **Model Sparse Attention** 节点存在 + `sparse_attention_adapter` applied + 实跑输出可用；确认 `custom_nodes` 里没有旧 `ComfyUI-SolAttn*` 残留
5. **检查 aimdo** → `pip show comfy-aimdo`：**两线都须为 `0.6.0`**（ComfyUI 的 pin，都别动）+ `pip show comfy-aimdo-xpu-runtime` 有输出且是对应架构那份（B 系列 `0.6.0`、A770 `0.6.1+xpu.2.g9bdb4fd`）+ bat 有 `--enable-dynamic-vram` + 实测工作流
6. **A770 加查** → 内核仍是社区 fork 的独立发版（本版 `0.2.0b3+torch215.dg2`，**不会自动跟随官方**）+ bat 里有 `UR_L0_USE_IMMEDIATE_COMMANDLISTS=1` + ESIMD 开关是否仍符合 3.1 判据 + 新插件是否还在（升级 ComfyUI 后 `vendor/kitchen` 的 graft 是否仍打得上）


---

### 6.9 A770（DG2）专项说明

> A770 与 B 系列在**内核、注意力引擎、adapter 集、第三件（kitchen/aimdo）**上都是两条独立路线。本节集中 A770 的差异点与开关。
>
> ✅ **本版（20261130）两线都发**：A 系列四件在 `A770(dg2)/`，与 B 系列同一套 **torch 2.15 / ComfyUI 0.46.x** 底座（详见 2.1 / 3.1 / 第 8 节）。下面所有数字均为**包内实读**；运行情况由**社区作者在 A770 实机验证**，本指南维护者未做第三方复测。
>
> 📌 **本版 A770 侧的变化**：内核 `dg2.1` **与上一版逐字节相同**（同一 sha256，未重编）——所以它那套在 0.44.x 上的验证结论**继续有效**；真正新的是**插件**（20261130 版）与 **aimdo provider 0.6.1+xpu.2**。这两件**社区作者已在 A770 + ComfyUI 0.46.3 + oneAPI 2026.2 + torch 2.15.0+xpu 上跑完全套 8 工作流回归**，本指南未做第三方复测（口径与 6.13 一致）。

**① 两线差异速查**

| 维度 | A770 / DG2（社区 fork） | B 系列 / BMG（官方） |
|---|---|---|
| 内核 wheel | `0.2.0b3+torch215.dg2`（27,260,501 B / 112 条目 / **16 项**能力位 / 无 build tag / 本版未重编） | `0.2.0b3+torch215.bmg-20261130.g6e05bcfa.oneapi262`（28,652,979 B / 109 条目 / **17 项**） |
| 编译目标 | `dg2`（别名 `a770` / `arc-a770`） | `bmg` |
| 注意力引擎 | **ESIMD / DPAS 侧车**（`lgrf_uni\lgrf_sdp*.pyd` 1,158,656 B）+ 6 个 DG2 DPAS 内核头 | **CUTE FMHA**（`cute_fmha_torch*.pyd`）+ `sol_attn` |
| 稀疏注意力 | ❌ 不支持（**无 CUTE 二进制**，`sparse_attention_adapter` 会 `skipped`） | ✅ 支持（ComfyUI 内置 Model Sparse Attention） |
| 注意力开关 | `OMNI_ATTN_BACKEND=esimd`（opt-in，**默认 torch**） | `OMNI_ATTN_BACKEND=cute` |
| 插件规模 | **35 个 Component / 74 个文件**（184,141 B） | **22 个 Component / 39 个文件**（105,907 B） |
| 专属 adapter | `a770_rms_rope_bridge`、`a770_kitchen_compat`、`a770_int8_native_gate`、`int4_gemm`、`sdp_cache_lifecycle`、`host_kv_cache`、`cast_buffer_lifetime`、`minimax_compat`、`moss_image_compat`、`qwen21_cache_compat`、`qwen3vl_compat` | `sparse_attention`、`h3_rms_modulation`、`qwen_image21_cache`、AIMDO memory compiler 诊断三件 |
| kitchen 后端 | **插件自带 `vendor/kitchen` graft**（钉 `xiangyuT/comfy-kitchen-xpu@3a5728c`），**不需要** provider | `B系列(bmg)/` 的 `comfy_kitchen_xpu_runtime-0.2.41`（provider 架构） |
| aimdo provider | `A770(dg2)/…0.6.1+xpu.2.g9bdb4fd…`（锚**五值**，含 `0.6.0` ✅ 对齐 0.46.x） | `B系列(bmg)/…0.6.0+torch215.bmg.oneapi262…`（锚 `["0.6.0"]` ✅ 严格对齐） |
| 已知缺口 | `supports_group_norm_stats3d` 为 False（16 vs 17）→ kitchen 0.2.41 的 3D group-norm VAE 提速项会回落 eager（由能力门控推断，**未在 A770 实机复测**） | — |

**② A770 专属开关**（默认值已逐条核对本版插件源码 `config.py` / `prestartup_script.py`）

| 变量 | 默认 | 作用 |
|---|---|---|
| `UR_L0_USE_IMMEDIATE_COMMANDLISTS` | — | **H3 必设 `=1`**，否则 DEVICE_LOST（见 3.1） |
| `OMNI_ATTN_BACKEND` | `torch`（Win） | 注意力后端；A770 可选 `esimd`（判据见 3.1） |
| `OMNIXPU_KITCHEN_GRAFT` | 开 | 插件把 `vendor/kitchen` 的 XPU 后端 graft 进官方 `comfy-kitchen`，并置顶 registry 优先级；`=0` 关闭（见 3.1） |
| `OMNIXPU_RMS_ROPE` | 开 | RMS-RoPE 融合桥；实测 Kitchen eager 路径比融合 kernel **慢 4–11×** |
| `OMNIXPU_KITCHEN_COMPAT` | 开 | 注册 convrot 反量化 + 内核 kitchen 算子；已有 Kitchen 后端时把 `int8_linear` 让给后端 |
| `OMNIXPU_INT8_NATIVE` | 开 | INT8 原生路径门控 |
| `OMNIXPU_INT4_GEMM` | 开 | INT4 GEMM（A770 独有模块） |
| `OMNIXPU_XPU_RAM_STAGING` | 开 | 给**独显** XPU 打开 ComfyUI 的 host RAM 权重暂存（pinned memory）预算 |
| `OMNIXPU_CAST_BUFFER_LIFETIME` | 开 | 依赖 aimdo；未启用 DynamicVRAM 时 `skipped (AIMDO not enabled)` |
| `OMNIXPU_HOST_KV_CACHE` | 开 | host KV cache 守卫（若 host 内存可注册则保留上游实现） |
| `OMNIXPU_ALLOW_HOST_PIN` | **关** | prestartup 层打开 host-pin（cudart 注册的空实现桥）；预算可用 `OMNIXPU_PIN_BUDGET_MB` 覆盖，`OMNIXPU_HOST_PIN_TRACE=1` 打日志。**默认关是有意的**：只在确认 pinned 预算真能帮到你的工作流时再开 |
| `OMNIXPU_H3_RMS_MODULATION` | **关（opt-in）** | 融合 H3 norm+modulation。作者 A770 实测端到端只有 **~0.5%**（135.6 s vs 136.3 s，6 步 ref2va），且走不同数值路径 → **默认保持关闭** |
| `OMNIXPU_INT8_DIRECT_CAST` | **关** | 实验：卸载的 TensorWise INT8 留在量化路径，省掉 bf16 物化 |
| `OMNIXPU_INT8_PATCH_CACHE` | **关** | 实验：缓存 patched bf16 权重；**显存紧张时会退化**，仅 A/B 时开 |
| `OMNIXPU_SDP_CACHE_AUTOCLEAR` | 开 | SDP 缓存生命周期；**注意是"非 0/off/keep 即开"**，写 `keep` 也可关闭 |
| `OMNIXPU_XPU_MEMORY_FRACTION` | 0.99（Win） | 分配器占比（prestartup 阶段应用）；**非法值会直接 SystemExit** |
| `OMNIXPU_PROVIDER_BOOTSTRAP` | `auto` | `off` / `auto` / `required`：provider 激活策略（与 B 系列一致） |

> 🗑️ **本版已移除两个旧开关**（源码里已不存在，写了不生效）：`OMNIXPU_DG2_CONVROT_FUSED`（ConvRot 融合改为按内核能力自动启用，不再需要 env）、`OMNIXPU_INT8_FAST_FORWARD_COPY_MIN_ELEMS`（该实验路径已删除）。

> 另 `OMNIXPU_VALIDATE_ATTENTION_OUTPUT=1`：开启后每次注意力调用都全量扫描输出（增加与形状成正比的临时分配），默认关闭，仅诊断用。**A770 的 ESIMD FP16 路由不受这个开关控制——它始终保留自己的溢出扫描。**

**③ DG2 上的计算优化亮点**

| 项 | 结果 |
|---|---|
| dtype-aware ConvRot 反量化（build 3 新增） | 低显存 LoRA 场景不再先物化整块 FP32 再转 BF16；group 64/256 + rowwise scale 走融合 DG2 ESIMD kernel，其他形状回退 FP32+cast；带配套 `torch.compile` meta function |
| H3 SwiGLU 精确契约（build 3 新增） | activation `(16473,28672)` / weight `(5376,14336)`；**3.33ms vs 5.43ms**（对比 eager SiLU + 原地乘）；输出 **bit-exact** |
| ConvRot 融合量化 | `int8_convrot_quant_esimd`（register butterfly）为生产路径：`20685×14336` **4.3ms vs 7.3ms**；压力测试无 DEVICE_LOST |
| RMS-RoPE 桥 | `rotary.rms_kitchen_rope_split_half_`，供 MiniMax H3 的 Q/K 使用 |

**④ SeedVR2 在 A770 上**

- `seedvr_ada_reshape`：消除一处 **>4GiB 的 `repeat_interleave`**（A770 上会让 K 采样 OOM）
- `seedvr_vae_decode`：单次 XPU 分配会超过 **~4GiB 上限**时，把 tiled decode 结果 CPU staging；设 `UR_L0_ENABLE_RELAXED_ALLOCATION_LIMITS=1` 时自动关闭
- `seedvr_cat_pad`：本版 dg2 插件**也有**这条（源码里明确要求 BMG 或 DG2 才生效），窗口化 causal-prefix 拼接不再物化整块
- **DG2 D128 注意力路由**：`q_len ∈ [1024,2048)` 与 `(2048,4096)` 走 torch SDPA（ESIMD 实测慢 1.1–1.6×）；`q_len == 2048` 与 `q_len ≥ 4096` 走 ESIMD
- **端到端实测**（`seedvr2_3b_int8_upscale_video.json`，作者 A770）：**681 s → 607 s**
- **已知负面结论**（不必再试）：spatial tile 1024 会 OOM；temporal chunk 125 无收益

**⑤ A770 的升级节奏与 B 系列不同步**

社区 fork 是**独立发版**的：**它不会自动跟随官方内核的版本号**，也不跟官方的 build tag。本版 A770 内核是 **`+torch215.dg2`（无 build tag、无 `_build_info.py`）**——因为社区 fork 用自己的重建计数（历史上出现过 `dg2` → `dg2.1` → `dg2.2`）。所以升级 ComfyUI / torch 后，A770 用户要看的是"社区 fork 有没有新版"，而不是"官方出没出 `bN`"；**两条线不要互相套用**（本版两者恰好都是 `0.2.0b3`，纯属巧合）。

- 内核更新：https://github.com/Blackwood416/omni-xpu-kernel/releases
- 插件更新：https://github.com/Blackwood416/ComfyUI-OmniXPU
- ⚠️ **插件与 kitchen 后端的版本关系是"内嵌"的**：本版插件把 `xiangyuT/comfy-kitchen-xpu@3a5728c` 钉在 `vendor/kitchen/`，**与 B 系列 provider 0.2.41（`bf4392731fd6`）不是同一份源码快照**。所以"B 系列升了 kitchen provider"并不意味着 A770 的厨房后端也升了——A770 要等插件更新；反过来，若强行给 A770 装 provider，graft 会自动让位、改用 provider 那份（此时就跟 B 系列同步了）。

### 6.10 `pyzes`：一个会让 ComfyUI 直接起不来的多余包

> 这是 20261111 版**排查出的最大坑**，与 torch / kernel / provider 都无关，但后果比它们任何一个都严重。

**症状**

```text
AttributeError: function 'zesInit' not found
```

- `torch.xpu.device_count()` **第一次正常、第二次起崩**（连 `is_available()` 也崩——它内部就是 `device_count() > 0`）
- ComfyUI 的 `comfy/model_management.py` 用裸 `except` 接住 → `xpu_available = False`
- 紧接着**模块级**的 `get_torch_device()` 落到 `torch.cuda.current_device()` → **`AssertionError: Torch not compiled with CUDA enabled`**
- 结果：**ComfyUI 在 import 阶段就崩，连 CPU 都跑不起来**

**根因链（逐环实测）**

1. `torch/xpu/__init__.py` 在 XPU 尚未初始化时，会把 `device_count()` 交给可选的 `pyzes`（Level Zero Sysman 绑定）去数设备
2. `pyzes` 0.1.2 的 Windows 候选路径表已经过时，**4 个候选全部落空**：

| pyzes 的候选 | 本机实际 | 结果 |
|---|---|---|
| `ze_loader64.dll` | 不存在（只有 `ze_loader.dll`） | 落空 |
| `iigd_dch.inf_amd64_*\ze_intel_gpu64.dll` | 目录名是 `iigd_dch_d.inf_amd64_*`（多一个 `_d`） | 落空 |
| `igdlh64.inf_amd64_*\ze_intel_gpu64.dll` | 不存在 | 落空 |
| 裸名 `ze_intel_gpu64.dll` | 首次调用时尚未载入 | 落空 |

3. 于是第 1 次 `device_count()` 走 torch 的 C++ 原生计数，**正常返回 1** —— 但副作用是**把 ICD `ze_intel_gpu64.dll` 载入了进程**
4. 第 2 次调用时，pyzes 的第 4 个候选（裸名）命中了这个**已载入**的模块 → pyzes「导入成功」
5. 但 `ze_intel_gpu64.dll` 是 **ICD 驱动实现**，它导出 24 个 `zes*`（全是 `zesGet*ProcAddrTable`），**唯独没有 `zesInit`**
6. torch 的 `try` 只包住 `import pyzes`，没包执行调用 → `AttributeError` 直接冲出去

**关键判据：这不是 torch 2.15 的 bug**

- 2.14 与 2.15 的 `torch/xpu/__init__.py` **逐行相同**，`device_count()` 实现一字不差
- 实测对照：`D:/ComfyUI_windows_portable`（**torch 2.14，无 pyzes**）连测 4 次全部正常
- 真正的触发条件是**装没装 pyzes**，与 torch 版本无关
- torch 官方在 **Windows 上根本没声明这个依赖**：`Requires-Dist: pyzes==0.1.3; platform_system == "Linux" and platform_machine == "x86_64"`

**处置：卸载它，没有副作用**

```text
python -m pip uninstall -y pyzes
```

卸载后实测（B70 / torch 2.15.0+xpu）：

| 检查 | 结果 |
|---|---|
| `device_count()` 连测 6 次 | `[1,1,1,1,1,1]` |
| `is_available()` | `True` |
| `get_device_capability()` | 完整（EU 256 / subslice 32 / 33.5 GB / driver 1.17.39894+4） |
| 矩阵乘 / `linalg.qr` | 正常 |
| `_device_count_zes()` | 稳定返回 `-1`（torch 自己的失败信号，不抛异常） |

> 💡 **谁装的它？** 没有任何包依赖它（`pip show pyzes` 的 `Required-by` 为空）。常见来源是早期为调 Level Zero Sysman 手动装过。装了 `ComfyUI-XPUSYS-Monitor` 这类监控插件的用户**不一定**有它——那个插件是直接用 `ctypes.WinDLL("ze_loader.dll")` 调 Sysman 的，**不经过 pyzes**。
>
> ⚠️ **如果你的机器本来就没有 pyzes，就什么都不用做**——这条路径压根不会被走到。

**验证命令（注意必须连调多次）**

```text
python -c "import torch; print([torch.xpu.device_count() for _ in range(3)])"
:: 应输出: [1, 1, 1]
:: 若抛 AttributeError: function 'zesInit' not found → 执行上面的 uninstall
```

> ⚠️ **只调一次测不出来**：这个 bug 的特点是**第一次必然成功**。本指南的维护者最初就是因为「每次检查都是新进程、第一次调用就结束」而漏判了一整天。


---

### 6.11 oneAPI 2026.2 的 `ur_loader.dll` 别名（20261111 版起自带）

**这是本版最容易漏、也最"安静"的一个坑**：升级 oneAPI 2026.2 之后，torch 一切正常、`device_count` 也正常，但 **aimdo 的 provider 装不上**，`DynamicVRAM` 悄悄退化成普通分配。

**症状**：启动日志里找不到 `DynamicVRAM support detected and enabled`，或者只看到 `native Torch XPU allocator retained` 却没有前面的 `aimdo_xpu_ur_hook_install: arbitrating Unified Runtime USM allocations`。

**根因是一条链**：

```text
oneAPI 2026.2 把 ur_loader.dll 改名为 ur_loader_shared.dll
  → ur_win_proxy_loader.dll 里硬编码按名字 "ur_loader.dll" 解析
  → 名字找不到 → getPreloadedURLib() 返回 NULL
  → aimdo 的 resolve_ur_loader() 拿不到 loader 句柄
  → USM hook 装不上 → DynamicVRAM 不启用
```

**为什么这个坑特别难发现**：`sycl9.dll` 自带内建 loader，走的是另一条路径，所以 **torch 完全感觉不到异常**。实测把 alias 删掉再跑 `torch.xpu.device_count()`，依然返回 `[1, 1, 1]`、`is_available` 依然 True、两个 loader 句柄都是 NULL —— 全程不报错。**"torch 能跑"不能证明这一层是好的。**

**插件的处理**：`prestartup_script.py` 在 `apply_runtime_providers()` 之前检查 `python\Library\bin\`，若只有 `ur_loader_shared.dll` 而没有 `ur_loader.dll`，就复制一份同名的过去。**幂等**，不会覆盖已有的。

**判据（B 系列 20261130 版：每次启动都会有一行）**：

```text
[OmniXPU] ur_loader.dll alias ready
```

> 📌 **A770 用户请注意**：`A770(dg2)/` 那份插件的 `prestartup_script.py` 是**独立变体**，它**同样含这个自愈逻辑**（已经核对过，`_ensure_windows_ur_loader_alias` 在里面），但**没有这行"ready"状态输出**——只在真正创建时打一行 `Created …`。所以 A770 看不到 ready **属正常**，判断 aimdo 是否装上看后面那几行即可。

首次创建时前面会多一行：

```text
[OmniXPU] Created ur_loader.dll alias for oneAPI 2026.2 compatibility
```

如果看到的是这一行，说明出问题了：

```text
[OmniXPU] ur_loader.dll alias missing under ...; the AIMDO provider may fall back to a degraded allocator
```

**手动兜底**（插件没生效、或你想确认文件状态时）：

```text
copy "<ComfyUI根>\python\Library\bin\ur_loader_shared.dll" "<ComfyUI根>\python\Library\bin\ur_loader.dll"
```

复制完**不要**指望马上生效，重启 ComfyUI 后才会加载。

**两个容易搞错的点**：

- 这不是"多此一举的兼容补丁"：`ur_loader_shared.dll` 的 685 个导出里确实带着 `urUSMDeviceAlloc` / `urUSMFree` / `urUSMHostAlloc` / `urUSMSharedAlloc`，复制出来的副本是**功能完整**的，不是空壳。
- **oneAPI 2026.1 及更早不受影响**：那时 `ur_loader.dll` 本来就在，判断直接短路，脚本什么都不做。所以这段补丁可以一直留着，不需要按版本分支。

### 6.12 AIMDO UR hook：从「自动降级」改成「显式 opt-in + 实测」

20261111 版的插件里有一段**启发式**：探测 `sycl9.dll` 是不是静态链接了 UR loader，一旦命中就**自动**把 AIMDO 的 UR hook 关掉、退回 Level Zero 事后回收路径。它是为当时一次真实的 `_activate_aimdo` 失败加的，但**判据本身不可靠**——`sycl9.dll` 现在确实静态链接 loader，而 AIMDO 早已改成在 Level Zero 的 adapter DDI 表（`urGetUSMProcAddrTable` / `urGetPhysicalMemProcAddrTable`）上装仲裁，**那条路径照样能用**。也就是说：旧逻辑会在**本来正常的机器**上把 hook 关掉。

**现在（20261130 版）的行为**：

- **默认什么都不做**，hook 该装就装。
- 只有你显式设 `OMNIXPU_AIMDO_UR_FALLBACK=1`（也接受 `true` / `yes` / `on` / `force`）才关；也可以直接用 `AIMDO_XPU_DISABLE_UR_HOOK=1` 交给 AIMDO 自己处理。
- 启动时用一次 **64 MB 分配**实测 hook 到底有没有被调用，并**同时读两个计数**（`tracked_alloc_calls` 与 `alloc_calls`），从而把「hook 没挂上」和「挂上了但没记账」区分开。

**正常长这样**（B 系列 + `--enable-dynamic-vram`，本版实机原文）：

```text
[OmniXPU] AIMDO UR hook served 1 allocation call(s) during the probe (tracked_alloc_calls 1 -> 2, alloc_calls 1 -> 2)
```

**两条 WARNING 的含义**（不致命，但要看）：

```text
[OmniXPU] AIMDO UR hook is attached but was never called (tracked_alloc_calls N -> N, ...)
```

→ 分配仲裁**没在工作**。这是 provider 层面的问题（老 aimdo 没有 adapter DDI 那条路径），**升级 comfy-aimdo XPU provider** 才是解，改环境变量只是绕过。

```text
[OmniXPU] AIMDO provider exposes no UR hook statistics; allocation-time arbitration cannot be verified
```

→ 你的 aimdo provider 太老，连计数接口都没有。**功能可能正常，但没法验证**。升级 provider 即可。

**如果你确实要走降级路径**（例如某个模型在 hook 下出显存错）：

```text
set OMNIXPU_AIMDO_UR_FALLBACK=1
```

日志会明确告诉你切换了：

```text
[OmniXPU] OMNIXPU_AIMDO_UR_FALLBACK=1 requested the Level Zero post-allocation reclaim path; disabling the AIMDO UR allocation hook ...
[OmniXPU] AIMDO selected global instead of native_hook because the UR allocation hook is disabled ...
```

> ⚠️ **这是「换一条路」，不是「修好」**。DynamicVRAM 的权重卸载不受影响，但分配仲裁粒度变粗。只当排障手段用。

> ⚠️ **最容易误判的一点（0.46.x 专属）**：`dynamic_vram_supported()` 只认 NVIDIA / AMD，**Intel 卡必须显式带 `--enable-dynamic-vram`**。不带的话 `aimdo_enabled` 恒为 False，上面这些日志**一条都不会出现**（探针按设计静默跳过），你会误以为补丁没生效。

### 6.13 A770 专属：`0xC0000005` VBAR 崩溃与 `UR_L0_USE_IMMEDIATE_COMMANDLISTS`

> 🎯 **一句话**：A770（DG2）在 **Windows + oneAPI 2026.2 + DynamicVRAM 换页正忙**的时候，进程可能直接**访问冲突硬崩**（不是抛异常给你 catch，是整个进程被带走）。这是 Level Zero **批处理命令列表**与 `torch.xpu.empty_cache()` 撞车。**守卫写在 A770 那份 provider 里**（`_vendor/comfy_aimdo/model_vbar.py`，35,756 B），**装 provider 就生效**——官方 `comfy-aimdo` 保持 ComfyUI 自带的 `0.6.0` 即可，**不用升**（见第三部分第 6 节「A770 必读」）。

**症状长什么样**

WinError 级提示是 `0xC0000005`（access violation），调用栈特征（出现任一条就基本能定）：

```text
ze_intel_gpu64.dll+0x386975
zeCommandQueueExecuteCommandLists
hostbuf_file_reader_read / hostbuf_read_file_slice
ModelVBAR.fault
```

**它不是"显存不够"**：显存不够是 `OutOfMemory`、能优雅报错；这个是驱动里的野指针，直接带走进程，日志往往在崩前一句就断了。

**触发条件（要同时成立）**

| # | 条件 | 说明 |
|---|---|---|
| 1 | Windows + Intel Arc | Linux 不走这条路径 |
| 2 | oneAPI 2026.2（`sycl9.dll`） | 本版 A770 线的基线；报告只在这个组合上出现 |
| 3 | Level Zero **v1 批处理**命令列表生效 | 即 `UR_L0_USE_IMMEDIATE_COMMANDLISTS` **未设或为 `0`**——**ComfyUI Desktop 的默认情形** |
| 4 | DynamicVRAM 正在换页 | 权重 **VBAR 流式传输中**，此时有人调 `torch.xpu.empty_cache()`（`sycl::free` / `zeMemFree`） |

**怎么修的**（改动落在 **provider 的** `_vendor/comfy_aimdo/model_vbar.py` 的 `_release_native_cache()`；官方 `0.6.0` / `0.6.1` 两版包里都没有这段代码）

1. **检测到 Windows L0 v1 批处理**时，**跳过**流式传输中的 `empty_cache()`，并打一条一次性提示建议你设 `UR_L0_USE_IMMEDIATE_COMMANDLISTS=1`；
2. 如果已经是 **immediate command lists**（`UR_L0_USE_IMMEDIATE_COMMANDLISTS=1`）或用了 **Level Zero v2**（`SYCL_UR_USE_LEVEL_ZERO_V2=1`）→ native cache 修剪**照常做**，不牺牲回收；
3. 显式的 `AIMDO_XPU_NATIVE_CACHE_TRIM=0` / `1` **永远优先**，不会被上面两条覆盖。

此外新增了 6 个参数化单测（`tests/test_windows_copy_cache.py`），覆盖三种路径 × 两个覆盖开关。

**三个环境变量，各管一件事**

| 变量 | 作用 | 建议 |
|---|---|---|
| `UR_L0_USE_IMMEDIATE_COMMANDLISTS=1` | 让 UR 走 **immediate**（即时）命令列表，从源头绕开批处理路径 | **A770 保持 1**（本包 A770 插件已自动置 1，见下） |
| `SYCL_UR_USE_LEVEL_ZERO_V2=1` | 换成 Level Zero **v2** 适配器，等效绕开 | 二选一即可，一般不单独设 |
| `AIMDO_XPU_NATIVE_CACHE_TRIM=0` / `1` | 显式关/开 native cache 修剪；**设了就一定尊重** | 排障用，别常态设置 |

**本包的实际状态（这条最关键，别重复劳动）**

- **A770 插件已经帮你设了**：`ComfyUI-OmniXPU.dg2-20261130.zip` 的 `prestartup_script.py` 里有 `_ensure_windows_immediate_commandlists()`——在 **import torch 之前**执行，条件是「Windows 平台 + 总开关未关 + 你没显式设过 `UR_L0_USE_IMMEDIATE_COMMANDLISTS` + 没设 `SYCL_UR_USE_LEVEL_ZERO_V2=1`」，满足就自动置 `=1`，并打日志：

```text
[OmniXPU] Defaulted UR_L0_USE_IMMEDIATE_COMMANDLISTS=1 for Windows XPU stability (set explicitly to override)
```

- **B 系列那份插件没有这段**（`ComfyUI-OmniXPU.bmg-20261130.zip` 里搜不到这个变量），也不需要有：B 系列的 provider 锚在 `0.6.0` 线，不涉及这个组合。**不要**为了"统一"去手工给 B 系列设这个变量——immediate 命令列表在 BMG 上未经本版验证。
- **插件置 `=1` 是"换路径"，provider 里的守卫是"兜底"**：如果你因为某种原因被拉回批处理路径（例如手工设了 `=0`、或换了别的启动方式），provider 的 `_release_native_cache()` 守卫会拦住崩溃。**这两层都在插件 + provider 这一套里，与官方包版本无关**——不需要任何额外动作。

**验收**

- 启动日志出现 `Defaulted UR_L0_USE_IMMEDIATE_COMMANDLISTS=1 ...` → 生效；
- **这行不出现不等于失败**：你自己设过该变量、或设了 `SYCL_UR_USE_LEVEL_ZERO_V2=1`、或总开关 `OMNIXPU_*` 关掉了，都不会打印；
- 若看到 `0.6.1` 那条"建议设 `UR_L0_USE_IMMEDIATE_COMMANDLISTS=1`"的一次性提示 → 说明**守卫在工作**，而你仍在批处理路径上（插件没生效或被人为关掉），照着设一下即可。

**上游实测（A770 16 GB / Win11 / oneAPI 2026.2 / torch 2.15.0+xpu / ComfyUI 0.46.3）**

- `pytest tests/test_windows_copy_cache.py tests/test_linux_native_cache.py` → **29/29 passed**
- 显存超卖复现（`qwen3.5_9b_int8_convrot` + 参考图，`--reserve-vram 14`）：默认（自动置 1）**6/6 通过**；显式 `UR_L0_USE_IMMEDIATE_COMMANDLISTS=0`（守卫接管）**6/6 通过**
- 8 个工作流回归全通过（zimage / krea2 / krea2_lora / qwen21_t2i / qwen21_edit / h3 / h3_lora / h3_image_t2i_pe）

> ⚠️ 数据来自社区作者的 A770 实机，**本指南维护者未做第三方复测**（与 6.9 口径一致）。

**和 6.11 / 6.12 不是一回事**

| 小节 | 解决什么 | 失败时的表现 |
|---|---|---|
| 6.11 | oneAPI 2026.2 的 `ur_loader.dll` 入口点缺失 | `_C` 直接加载失败 |
| 6.12 | AIMDO UR hook 的**验证方式**（opt-in + 探针） | 不崩，只是变慢 / 探针无输出 |
| **6.13** | 驱动层 **VBAR 换页崩溃** | **进程硬崩**（`0xC0000005`） |

**参考**：https://github.com/Blackwood416/comfy-aimdo-xpu/releases/tag/v0.6.1%2Bxpu.2

---

## 附录：文件清单对照

```text
IntelGPU-ComfyUI-系统优化指南-20261130/     ← 本版含 B 系列（BMG）+ A 系列（DG2）两条线
│
├── 本指南.md                        ← 你现在看的（torch 2.15 栈 / oneAPI 2026.2 编译）
│
├─【包根目录 —— 自适应件 + 文档】
├── ComfyUI-GGUF-XPU-20260912.zip    ← GGUF 加速节点（本版无代码变化，沿用；选装）
│     └─ SHA256: 6E4B7198801E58DB83672FE683B64106ADFE27084243818B17E34C7E2A5655B3
└── check_provider_alignment.py      ← 对齐自检脚本（升级 ComfyUI / 换 torch 后跑一次；本版未改动）
        └─ SHA256: 4E68240C9950D2F8E333FF6A7FAE749ADD8A0EF3C576A42BACAF57A8923BF39B
│
├── B系列(bmg)/                      ← 【B 系列（BMG：B580 / B60 / B70）专用 + kitchen provider · 5 件】
│   ├── omni_xpu_kernel-0.2.0b3+torch215.bmg-20261130.g6e05bcfa.oneapi262-cp313-cp313-win_amd64.whl
│   │     └─ SHA256: 70978300E829371033555FCB3C1A73DFC60D6EF65731ED5B107A426DBA3343F3
│   │        （28,652,979 B / 109 条目；oneAPI 2026.2 全量重编，含 Windows CUTE + BMG AOT；
│   │          本版新增 #796 FP32 D72 vision attention（cute.supports_fp32_d72_bhld / sdp_bhld_fp32_d72）；
│   │          内置 dnnl.dll 77,463,616 B（oneDNN 2026.1 = 3.13.2）；
│   │          kitchen supports_* 17 项全 True；build tag 三段：日期.commit.oneapi262）
│   ├── comfy_kitchen_xpu_runtime-0.2.41-20261111.oneapi262-py3-none-any.whl
│   │     └─ SHA256: 4A6D13E24DDD6041854483802A46D11A78A2D96EC0CD90C1B1662BBF6C92C0D6
│   │        206,628 B / 71 条目；锚 ["0.2.41"]；fork rev bf4392731fd6；torch_version = 2.15.0+xpu
│   │        xpu_targets = ["bmg","dg2"]（架构无关的纯 Python 包，A770 也可取用同一份）
│   │        ⚠️ 包内 0 个 .pyd/.dll —— oneapi262 只是批次标记，不要求 2026.2 runtime
│   │        📌 文件名仍是 20261111：0.2.41 自那版起没变、本版未重打（ComfyUI 0.46.x 的 pin 也未变）
│   ├── ComfyUI-OmniXPU.bmg-20261130.zip
│   │     └─ SHA256: BE5D64230C23665AF893D9ABB3680821F35B936FD8687DA70939A743F4B7AA12
│   │        105,907 B / 39 个文件 / 22 个 Component
│   │        新增 adapters/vision_attention.py（FP32 D72）、adapters/h3_text_encoder.py（INT8 ConvRot，默认关）、
│   │             adapters/qwen35_gdn.py（GDN prefill FP32 归一化，默认开）
│   │        ⚠️ 含 1 处本地补丁：attention.py 的 bmg/ptl-h 白名单补 (2,15)
│   ├── comfy_aimdo_xpu_runtime-0.6.0+torch215.bmg.oneapi262-cp39-abi3-win_amd64.whl
│   │     └─ SHA256: 78B5BC2B1FF2A913DDB29077E125E5FCE136B26E43BE10698D5BC8DAA6FF04E0
│   │        ← aimdo XPU provider（锚 ["0.6.0"]；rev 6472c2dd；torch_version 2.15.0+xpu）
│   │           aimdo_xpu.dll 253,440 B / 89 个导出；vendored 11；本版未变（对齐 0.46.x 的 0.6.0 pin）
│   └── comfy-mono-decode-xpu-0.1.0+torch215.bmg.1-win-cp313.zip
│         └─ SHA256: A98279DCD7525170579DF272CF8EF7518E9BAF950828743BB1E3F12DBEEE3A23
│            9,861,538 B / 71 个文件（含 csrc 源码 / docs / tests / licenses）
│            ← 自定义节点插件（**不是 provider whl**，无 provider.json、无版本锚）
│               _C.cp313-win_amd64.pyd 34,080,768 B，AOT 目标 bmg，Python 3.13 + torch 2.15
│               装法：解压到 custom_nodes；**不要 pip install**（详见正文第 8 节）
│
└── A770(dg2)/                       ← 【A 系列（DG2：Arc A770）专用；不含 kitchen provider · 4 件】
    ├── omni_xpu_kernel-0.2.0b3+torch215.dg2.1-cp313-cp313-win_amd64.whl
    │     └─ SHA256: 8665F1DB1E9A5A82C1E2C6FF950FF8CA2A40C960592642F97EEA866E2EEFC2CD
    │        （27,260,501 B / 112 条目；社区 fork 独立源码树；**与上一版逐字节相同，本版未重编**；
    │          dg2 专用 convrot / s8u4 GEMM 源文件 + 6 个 DG2 DPAS 内核头；
    │          ESIMD 侧车 lgrf_sdp 1,158,656 B；内置 dnnl.dll 77,463,616 B；
    │          kitchen supports_* 16 项 —— 仍缺 group_norm_stats3d；无 _build_info.py）
    ├── comfy-mono-decode-xpu-0.1.0+torch215.dg2.3-win-cp313.zip
    │     └─ SHA256: AF6924A09F6653EBB595E29E2CE85724961E7E2204108DFD1B67FEE661625CF8
    │        11,730,850 B / 71 个文件；_C.cp313-win_amd64.pyd 41,974,272 B（dg2 目标）
    │        自带 build_dg2_win.bat（dg2 专用编译入口）
    ├── ComfyUI-OmniXPU.dg2-20261130.zip
    │     └─ SHA256: 4B7947116356BB1FC5E66F9A426BE9E2F66D65061235217EC0E8704BD978778F
    │        184,141 B / 74 个文件 / 35 个 Component / 33 个 adapter
    │        自带 vendor/kitchen（钉 xiangyuT/comfy-kitchen-xpu）→ 无需 kitchen provider
    │        含 host-pin（opt-in）、cast_buffer_lifetime、host_kv_cache、qwen3vl/minimax/moss 兼容层
    └── comfy_aimdo_xpu_runtime-0.6.1+xpu.2.g9bdb4fd-cp39-abi3-win_amd64.whl
          └─ SHA256: E5221B4BDFE3534DE62D9966005C1E310ACDF1A3D7CD12503077527F9448517B
             ← aimdo XPU provider（rev 9bdb4fd0；torch_version 2.15.0+xpu；xpu_targets ["dg2"]）
               152,723 B / 19 条目 / aimdo_xpu.dll 265,216 B / 93 个导出 / vendored 11
               锚 ["0.5.5","0.5.6","0.6.0","0.6.1","0.6.1+xpu.2.g9bdb4fd"] → 命中 0.46.x 的 0.6.0
```

> 📌 **A 系列（A770 / DG2）四件都在 `A770(dg2)/`**：内核 `0.2.0b3+torch215.dg2.1`（未变）+ mono-decode `0.1.0+torch215.dg2.3` + 插件 `ComfyUI-OmniXPU.dg2-20261130.zip` + aimdo `0.6.1+xpu.2.g9bdb4fd`。**A770 不装 kitchen provider**（插件自带 graft）。四件的运行情况由社区作者在 A770 实机验证，本指南维护者未复测。A770 的安装与排错见正文 2.1 / 3.1 / 6.9 / 第 8 节。

注：
- **本版的目录约定**：**两线各一个子目录** —— `B系列(bmg)/`（**5 件**，含 kitchen provider 与 mono-decode）与 `A770(dg2)/`（**4 件**，不含 kitchen provider，含各自那份 mono-decode）；**包根目录只放自适应文件与文档**（GGUF 节点 + 自检脚本 + 本文档）。
- **⭐ 本版的实质变化，只有三条**：
    1. **B 系列内核多了一条算子**（#796 FP32 D72 vision attention），配合插件的 `adapters/vision_attention.py` 生效。
    2. **插件换了 3 个 adapter，并撤销了 UR hook 的自动降级**（改成显式 opt-in + 实测探针，见 6.12）。
    3. **新增第五件组件 `comfy-mono-decode-xpu`**（双线各一份，见第 8 节）。
- **本版没有变的东西更重要**：ComfyUI 的 pin（`comfy-kitchen==0.2.41` / `comfy-aimdo==0.6.0`）没动，所以 **kitchen provider、B 系列 aimdo provider、A770 内核三样都不用重装**。别被「新版本」三个字带着全套重来。
- **两个 `oneapi262` 含义不同**：kernel 的是**硬依赖**（真用 2026.2 编译、runtime 必须有 2026.2.0 三包）；kitchen 的是**批次标记**（纯 Python，不链接任何 oneAPI 库）。不要由 kitchen 的标记反推「必须升 2026.2」。
- **不要与 20261031 及更早版本混装**：那些版本整套是 oneAPI 2026.1 编译。**2026.2 组件 + 2026.1.2 runtime = `0xc0000139`**；反过来 2026.1 组件 + 2026.2 runtime 则正常。**两线之间也不要交叉装内核 / 插件 / mono-decode 包。**
- **A770 不含稀疏注意力能力** —— DG2 内核里没有 CUTE 二进制，也就没有 `cute.sol_attn`；B 系列也不再需要第三方 SolAttn 插件（改用 ComfyUI 内置节点，见第三部分第 4 节）。
- 一键安装 bat 由维护者单独发布，**本版未随包提供**。



---

## 感谢

本指南涉及的所有项目与作者，感谢你们的付出：

### 特别感谢

| 作者 | 项目 | 贡献 |
|---|---|---|
| **Blackwood** | [Blackwood416/omni-xpu-kernel](https://github.com/Blackwood416/omni-xpu-kernel) | **A770 等 A 系列（DG2）内核**——官方原版不支持 A 系列，是 Blackwood 手搓的 dg2 内核让 A 系列也能享受加速 |
| **xiangyuT** | [intel/llm-scaler omni](https://github.com/intel/llm-scaler/tree/main/omni) | **官方 omni 项目负责人**——omni_xpu_kernel、ComfyUI-OmniXPU 官方套件的核心作者，同时维护 XPU fork（kitchen/aimdo） |

### Intel GPU & ComfyUI 折腾群

> **QQ 群号：220819365** —— 欢迎加入交流 Intel GPU 上的 ComfyUI 折腾经验。

### 全部项目地址汇总

| 项目 | 地址 | 用途 |
|---|---|---|
| **Intel llm-scaler（官方 omni）** | https://github.com/intel/llm-scaler/tree/main/omni | 官方内核 + OmniXPU 节点 |
| **Blackwood416/omni-xpu-kernel** | https://github.com/Blackwood416/omni-xpu-kernel | A 系列（DG2）内核 |
| **Blackwood416/ComfyUI-OmniXPU** | https://github.com/Blackwood416/ComfyUI-OmniXPU | A 系列专用节点 |
| **xiangyuT/comfy-kitchen-xpu** | https://github.com/xiangyuT/comfy-kitchen-xpu | kitchen XPU fork（算子分发） |
| **xiangyuT/comfy-aimdo-xpu** | https://github.com/xiangyuT/comfy-aimdo-xpu/ | aimdo XPU（DynamicVRAM） |
| **xiangyuT/ComfyUI-SolAttn_xpu** | https://github.com/xiangyuT/ComfyUI-SolAttn_xpu | Sol-Attn 稀疏注意力节点（B 系列）——**已被 ComfyUI 内置的 Model Sparse Attention 取代，本包不再分发** |
| **kijai/ComfyUI-SolAttn_triton（上游）** | https://github.com/kijai/ComfyUI-SolAttn_triton | Sol-Attn 官方实现（CUDA/ROCm）——**不要与 XPU 版同装** |
| **xiangyuT/ComfyUI-GGUF-XPU** | https://github.com/xiangyuT/ComfyUI-GGUF-XPU | GGUF 加速节点 |
| **Comfy-Org/comfy-kitchen（官方上游）** | https://github.com/Comfy-Org/comfy-kitchen | kitchen 官方源 |

*感谢所有为 Intel GPU 生态贡献代码的开发者们 🙏*

---

*本指南由 Intel Arc 生态维护整理，随组件版本更新。如有问题，请携带上述验证输出反馈。*
