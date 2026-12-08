# RX 9070 XT 黑苹果 · macOS 26.7.3 驱动与装机记录

一台 AMD AM5 平台黑苹果的公开记录：Ryzen 7 9850X3D + Radeon RX 9070 XT，运行 macOS Tahoe 26.7.3。
仓库里有这台机器的硬件参数、OpenCore 配置要点、本次调试的完整记录，以及一份关闭日志的
AMDRadeonRDNA4 稳定版构建。

> An AMD AM5 Hackintosh running macOS 26.7.3: hardware inventory, OpenCore notes, a build log,
> and an unofficial no-logging build of the AMDRadeonRDNA4 kext (BSD-3-Clause).
> Not affiliated with Apple. No Apple code or macOS system files are distributed here.

## 当前状态

| 项目 | 状态 | 说明 |
|---|---|---|
| 显示 / Metal | ✅ | 3840×2160 @170 Hz，UI 1920×1080，Metal 3 |
| 蓝牙 | ✅ | WCN7850，USB `0489:e10a` |
| Wi-Fi | ⚠️ | 2026-12-07 实测可用；2026-12-08 晚本次引导未加载，排查中（见记录） |
| 隔空投送 / 通用剪贴板 | ✅ | 2026-12-07 实测收发与双向剪贴板 |
| 睡眠 / 唤醒 | ⚠️ | 未做系统验证 |
| 关机 | ❌ | 关机瞬间屏幕闪一下再断电，未解决，相关改动已全部回滚 |
| 开机耗时 | ⚠️ | 按电源到登录界面约 41–42 秒；OpenCore 段仅 4.1 秒，其余为固件 POST |

## 硬件

| 部件 | 型号 |
|---|---|
| CPU | AMD Ryzen 7 9850X3D，8 核 16 线程，Zen 5，3D V-Cache |
| 主板 | MSI AM5（SMBIOS 子系统 ID `1462:7e61`） |
| 内存 | 32 GB DDR5-6000 |
| 显卡 | AMD Radeon RX 9070 XT 16 GB，Navi 48（gfx1201），`1002:7550` rev `0xC0`，PCIe x16 |
| 系统盘 | Fanxiang S500PRO 2 TB NVMe |
| 副盘 | Fanxiang S790M 1 TB NVMe |
| 无线 | Qualcomm FastConnect 7800 / WCN7850（PCI `17cb:1107`，M.2） |
| 蓝牙 | 同模块，USB `0489:e10a` |
| 有线 | Realtek RTL8125（`10ec:8126`），en0 |
| 显示器 | P275MV MAX，27 英寸 4K，DisplayPort，3840×2160 @170 Hz（DSC） |
| 系统 | macOS 26.7.3（25G342），Darwin 25.6.0 |
| 引导 | OpenCore，SMBIOS `MacPro7,1` |

完整说明见 [docs/hardware.md](docs/hardware.md)。

## 仓库内容

- `driver/` — 稳定版 `AMDRadeonRDNA4.kext`（0.6.0，关闭日志）与 SHA256
- `patches/` — 相对上游的两个补丁：关闭日志、N48N 会话/VMID 池化
- `docs/hardware.md` — 硬件、BIOS 与 OpenCore 配置
- `docs/install.md` — 构建与安装步骤
- `docs/session-log.md` — 2026-12-05 至 12-08 的调试记录（含失败结论）
- `docs/upstream.md` — 上游项目、版本与改动说明
- [NOTICE.md](NOTICE.md) — 第三方开源项目与许可证清单

## 稳定版驱动

`driver/AMDRadeonRDNA4.kext` 由上游提交 `1ce04c1`（"next is 0.6.0"）加上本仓库的两个补丁构建，
2026-12-08 在本机验证可用，唯一的功能性改动是关闭驱动日志。

SHA256（`Contents/MacOS/AMDRadeonRDNA4`）：

```
424a719e1ba86eb5252860cfeb4891a46b53dbaeb85c9e711a66be01c651132f
```

这是非官方构建，与上游作者无关；上游项目地址与许可证见 [docs/upstream.md](docs/upstream.md)。

## 安装（简述）

1. 挂载 EFI 分区，把 `AMDRadeonRDNA4.kext` 放进 `EFI/OC/Kexts/`
2. 在 `config.plist` 的 `Kernel → Add` 中登记：`BundlePath` = `AMDRadeonRDNA4.kext`，
   `ExecutablePath` = `Contents/MacOS/AMDRadeonRDNA4`，`PlistPath` = `Contents/Info.plist`，`Enabled` = true
3. 重启

详细步骤、boot-args 与 OpenCore 关键设置见 [docs/install.md](docs/install.md)。

## 许可证

- 驱动与其补丁：BSD 3-Clause，版权归上游作者 Sunneva N. Mariu，全文见 [LICENSE](LICENSE)
- 本仓库的文档：CC BY 4.0
- 随驱动编译进去的第三方代码（Lilu、MacKernelSDK、Linux amdgpu 表、AMD 固件）各自许可证见 [NOTICE.md](NOTICE.md)

## 免责声明

本项目与 Apple 无关，不包含、不分发任何 Apple 代码或 macOS 系统文件。黑苹果违反 Apple 的许可协议，
仅供学习与研究；请在有正版 macOS 硬件的前提下使用。因使用本仓库内容造成的任何损失，作者不承担责任。
