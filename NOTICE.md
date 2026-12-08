# 第三方组件与许可证

本仓库只分发两样东西：`driver/AMDRadeonRDNA4.kext`（及其内部自带的许可证文本）和本仓库的文档。
下面按"随仓库分发 / 仅在本机使用未分发"分开列。

## 随本仓库分发

| 组件 | 许可证 | 版权 / 来源 | 许可证文本位置 |
|---|---|---|---|
| AMDRadeonRDNA4 0.6.0 | BSD 3-Clause | © 2026 Sunneva N. Mariu，上游 <https://github.com/RX4Darwin/AMDRadeonRDNA4.kext> | 仓库根目录 `LICENSE` |
| Lilu 的 `plugin_start.cpp`（编译进 kext） | BSD 3-Clause | © 2016-2018 vit9696，<https://github.com/acidanthera/Lilu> | `driver/AMDRadeonRDNA4.kext/Contents/Resources/LICENSE.Lilu` |
| MacKernelSDK 的 `libkmod`、`libkmodc++`（链接进 kext） | Apple Public Source License 2.0 | Apple，<https://github.com/acidanthera/MacKernelSDK> | `.../Resources/LICENSE.MacKernelSDK` |
| Linux amdgpu 的寄存器表与初始化序列 | MIT | © 2012 Advanced Micro Devices，Linux 内核 `drivers/gpu/drm/amd` | `.../Resources/LICENSE.amdgpu-code` |
| AMD GPU 固件（PSP/SMU/SDMA/GC 等，嵌入 kext） | AMD 固件许可（允许随二进制再分发） | © 2024 Advanced Micro Devices | `.../Resources/LICENSE.amdgpu` |

## 本机使用但不再分发

| 组件 | 许可证 | 说明 |
|---|---|---|
| OpenCore | BSD 3-Clause | acidanthera/OpenCorePkg，引导器，用户自备 |
| AirportWCN7850 0.0.2 | GPL-2.0-or-later | © QwzMac (razvanccr)，基于 AirportItlwm（OpenIntelWireless、laobamac）与 SimpleMtkWlan（pengubow）。GPL 要求随二进制提供对应源码，本仓库不具备其源码，因此**不再分发**，只记录版本 |
| BluetoothWCN7850 1.1.0 | 未在 kext 内声明；按同作者 Wi-Fi 驱动的 GPL-2.0-or-later 对待 | 同上，不再分发 |
| RTL812xLucy 1.1.302 | 未在 kext 内声明 | © 2026 Laura Müller，不再分发 |
| VirtualSMC、NVMeFix、RestrictEvents、BlueToolFixup、IntelBTPatcher、AppleMCEReporterDisabler、USBToolBox、UTBMap、AMDRyzenCPUPowerManagement、SMCAMDProcessor | 各自项目许可证 | 均不在本仓库内，请从各自项目页获取 |

## 本仓库自己的内容

- 文档（`README.md`、`docs/`、本文件）：CC BY 4.0
- 补丁（`patches/`）：随上游，BSD 3-Clause

## 说明

- 本仓库与 Apple、AMD、Qualcomm、OpenIntelWireless 及上述任何作者均无隶属关系
- 不包含任何 Apple 代码或 macOS 系统文件
- 驱动为个人非官方构建，上游作者未对本构建做任何背书
