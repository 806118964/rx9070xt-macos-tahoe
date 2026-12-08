# 硬件与固件配置

## 整机

| 部件 | 型号 / 参数 |
|---|---|
| CPU | AMD Ryzen 7 9850X3D，8 核 16 线程，Zen 5，96 MB L3（3D V-Cache），105 W |
| 主板 | MSI AM5，SMBIOS 子系统 ID `1462:7e61` |
| 内存 | 32 GB DDR5-6000（2×16 GB） |
| 显卡 | AMD Radeon RX 9070 XT，16 GB GDDR6，Navi 48（gfx1201），PCI `1002:7550`，rev `0xC0`，PCIe 4.0 x16 |
| 系统盘 | Fanxiang S500PRO 2 TB NVMe（macOS 所在盘，ESP 在 `disk0s1`） |
| 副盘 | Fanxiang S790M 1 TB NVMe |
| 无线模块 | Qualcomm FastConnect 7800 / WCN7850（QCNCM865），M.2 2230，PCI `17cb:1107` |
| 蓝牙 | 同一模块，USB `0489:e10a` |
| 有线网卡 | Realtek RTL8125，PCI `10ec:8126`，BSD 名 `en0` |
| 显示器 | P275MV MAX，27 英寸 3840×2160，DisplayPort 1.4（DSC），170 Hz |
| 键鼠 | USB（USBToolBox + UTBMap 定制端口表） |

## 软件

| 项目 | 版本 |
|---|---|
| macOS | 26.7.3（25G342） |
| Darwin | 25.6.0 |
| SMBIOS | `MacPro7,1` |
| 引导 | OpenCore（本机 EFI，未在仓库内分发） |
| 显卡驱动 | AMDRadeonRDNA4 0.6.0（本仓库稳定版） |
| 插件加载器 | Lilu 1.7.2 |
| 虚拟 SMC | VirtualSMC 1.3.8 |
| CPU 电源管理 | AMDRyzenCPUPowerManagement / SMCAMDProcessor 3.34.0 |
| 有线网卡 | RTL812xLucy 1.1.302 |
| Wi-Fi | AirportWCN7850 0.0.2（GPL-2.0-or-later，未再分发） |
| 蓝牙 | BluetoothWCN7850 1.1.0（GPL-2.0-or-later，未再分发） |
| 其它 | NVMeFix、RestrictEvents、AppleMCEReporterDisabler、BlueToolFixup、IntelBTPatcher |

## 显示链路

- 桌面分辨率 3840×2160，UI 缩放后 1920×1080，刷新率 170 Hz，DisplayPort，DSC 开启
- OpenCore 控制台只能拿到固件 GOP 的 1920×1080：OC 日志里是
  `OCC: No compatible mode for 3840x2160@0 (max: 0)` 与 `OCAE: Set screen resolution to 1920x1080`
- 这个 1080p 的固件画面与 4K 的桌面模式之间的切换，是后面"关机闪屏"排查的起点，结论见
  [session-log.md](session-log.md)

## OpenCore 关键设置

| 位置 | 键 | 值 |
|---|---|---|
| `Misc → Boot` | `Timeout` | 2 |
| `Misc → Debug` | `Target` | 0 |
| `Misc → Debug` | `AppleDebug` | false |
| `Misc → Debug` | `DisplayLevel` | 0 |
| `Misc → Boot` | `Resolution` | `Max` |
| `Kernel → Quirks` | `ResizeAppleGpuBars` | 10 |
| `Security` | `SecureBootModel` | `Disabled` |
| `Security` | `DmgLoading` | `Any` |
| `Security` | `Vault` | `Optional` |
| `UEFI → Quirks` | `ScanPolicy` | 0 |
| `NVRAM` | `boot-args` | 见下 |

`boot-args`（2026-12-08 实际值，敏感项不在此列）：

```
amfi_get_out_of_my_way=0x1 revpatch=sbvmm itlwm_cc=CN -btlfxboardid -btlfxlemask
-amdcppcactive -qwzawdlnative -itlawdlnativeup -itlawdlcoexdata -itlawdlmitx
-itlawdlelicit -qcaadv
```

其中 `-qwzawdlnative` 与 `-itlawdl*` 是 WCN7850 驱动的 AWDL 原生实现开关，`-qcaadv` 打开该实现；
`-amdcppcactive` 与 CPU 电源管理有关。升级 macOS 前，按驱动文档要求先用不带 `-qcaadv` 的配置启动一次。

## BIOS

- Above 4G Decoding / Re-Size BAR：开启（对应 `ResizeAppleGpuBars=10`）
- Secure Boot：关闭
- 其余（PBO、CPPC、内存训练相关）未做逐项记录，不在此断言

## 隐私说明

本仓库不包含本机的序列号、硬件 UUID、主板/网卡 MAC 地址、Apple ID 或任何账号信息；
上文出现的 PCI/USB ID 均为芯片型号级别的公开标识。
