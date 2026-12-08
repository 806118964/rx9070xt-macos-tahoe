# 构建与安装

## 构建这个稳定版

上游仓库：<https://github.com/RX4Darwin/AMDRadeonRDNA4.kext>，基点提交 `1ce04c1`（"next is 0.6.0"）。

```bash
git clone https://github.com/RX4Darwin/AMDRadeonRDNA4.kext.git
cd AMDRadeonRDNA4.kext
git checkout 1ce04c1

# 本仓库的两个补丁（可选，第二个是本地实验特性）
git apply /path/to/patches/0001-retire-logging.patch
git apply /path/to/patches/0002-n48n-vmid-pooling.patch

make kext
```

产物：`Build/AMDRadeonRDNA4-0.6.0-RELEASE/AMDRadeonRDNA4.kext`。

依赖：

- macOS + Xcode Command Line Tools（clang、make）
- MacKernelSDK（仓库按 `lib/MacKernelSDK` 的相对路径引用）
- 没有 KDK 时链接阶段会打印 `check-undefined: SKIPPED (no KDK)`，本机即如此，产物可正常加载

## 安装到 ESP

1. 挂载 EFI 分区（本机为 `disk0s1`）：

   ```bash
   sudo mkdir -p /tmp/efi && sudo mount -t msdos /dev/disk0s1 /tmp/efi
   ```

2. 替换 `EFI/OC/Kexts/AMDRadeonRDNA4.kext`

3. 在 `EFI/OC/config.plist` 的 `Kernel → Add` 中加入：

   | 键 | 值 |
   |---|---|
   | `BundlePath` | `AMDRadeonRDNA4.kext` |
   | `ExecutablePath` | `Contents/MacOS/AMDRadeonRDNA4` |
   | `PlistPath` | `Contents/Info.plist` |
   | `Enabled` | `true` |

4. `sync`、卸载、重启

## 关于日志

上游驱动会把日志写进 `/var/log/rdna4/`，由 `/Library/GPUBundles/.../Helpers/rdna4-logd`
配合 `/Library/LaunchDaemons/org.rdna4.logd.plist` 落盘。本仓库的稳定版把 `rdna4Log()` 置空，
不再产生任何日志。

如果机器上装过带日志的版本，可以这样清掉残留：

```bash
sudo launchctl bootout system/org.rdna4.logd 2>/dev/null
sudo rm -f /Library/LaunchDaemons/org.rdna4.logd.plist
sudo rm -f /Library/GPUBundles/AMDRadeonRDNA4MTLDriver.bundle/Contents/Helpers/rdna4-logd
sudo rm -rf /var/log/rdna4
```

## 不在本仓库里的东西

- Wi-Fi 与蓝牙驱动（`AirportWCN7850`、`BluetoothWCN7850`）是 GPL-2.0-or-later，仓库不再分发它们的二进制，
  只记录版本与用法，见 [NOTICE.md](../NOTICE.md)
- OpenCore 本体、Lilu、VirtualSMC 等通用组件，请从各自项目页获取
- 本机的 `config.plist`（含 SMBIOS 信息）不公开

## 验证

- 安装后 `kmutil showloaded | grep AMDRadeonRDNA4` 应显示 0.6.0
- 显示器应跑在 3840×2160 @170 Hz，`system_profiler SPDisplaysDataType` 里 Metal 为 Metal 3
- `/var/log/rdna4` 不再生成
