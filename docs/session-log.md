# 调试记录（2026-12-05 至 12-08）

按时间顺序，只写做过的事和得到的结果，包括没做成的部分。

## 12-05 · 起步

- 机器装好 macOS 26.7.3（25G342），SMBIOS `MacPro7,1`
- 显卡 RX 9070 XT 由 AMDRadeonRDNA4 驱动接管：显示、Metal 正常，3840×2160 @170 Hz
- 记录下 OpenCore 控制台只有 1920×1080（固件 GOP 到不了 4K），为后面的关机问题埋下线索

## 12-06 · 显示与日常可用性

- 模式切换、热插拔、显示睡眠逐项试用
- 显卡驱动版本固定在 0.6.0（上游提交 `1ce04c1`）

## 12-07 · Wi-Fi、蓝牙、隔空投送、通用剪贴板

- 无线模块是 Qualcomm WCN7850（QCNCM865），macOS 原生没有驱动
- 装上 `AirportWCN7850.kext`（0.0.2）与 `BluetoothWCN7850.kext`（1.1.0）
- 在 boot-args 里追加 AWDL 原生实现开关：

  ```
  -qwzawdlnative -itlawdlnativeup -itlawdlcoexdata -itlawdlmitx -itlawdlelicit -qcaadv
  ```

- `awdl0` 创建成功，隔空投送实测收发可用（约 230 kB/s），通用剪贴板双向可用
- 记录一条使用约束：每次升级 macOS 前，先用不带 `-qcaadv` 的配置启动一次，再按驱动文档操作

## 12-08 · OpenCore 启动耗时

起点是 OpenCore 段 23.756 秒，日志里两个大块：

- 选择器等待 10.5 秒（`Timeout=10`）
- `boot.efi` 之前 10.6 秒的静默空洞（FileVault 解锁）

做了四件事：

| 改动 | 结果 |
|---|---|
| `Misc → Boot → Timeout` 10 → 2 | 选择器段 10.5 s → 2.0 s |
| `Misc → Debug → Target` 67 → 0，`AppleDebug` 关，`DisplayLevel` 0 | 不再写调试日志 |
| boot-args 去掉 `debug=0x100`、`keepsyms=1` | 减少内核日志开销 |
| 关闭 FileVault（用户授权，`sudo fdesetup disable`） | `boot.efi` 前的空洞消失 |

优化后 OpenCore 段 **4.109 秒**：

```
驱动 0.43 s + 选择器 2.00 s + boot.efi 0.17 s + 内核集合装载补丁 0.65 s + 交给内核 0.24 s
```

macOS 内核到 loginwindow 0.9 秒。但整机从按电源到密码界面仍是 **41–42 秒**，倒推固件 POST 约
**36 秒**——这一段在 BIOS 里，OpenCore 和 macOS 都没有入口，优化到此为止。

## 12-08 晚 · 关机闪屏（未解决，已回滚）

现象：点关机后屏幕黑一下，又显示原来的桌面（壁纸、窗口、Dock、鼠标），然后才断电；
`sudo shutdown -h now` 同样复现，说明与图形登出流程无关。

推断：桌面是 3840×2160，固件 GOP 只有 1920×1080；关机时显示管线收尾，显示器重新锁了一次信号，
把还留在显存里的最后一帧又扫了出来。

尝试过的三版内核钩子（路由 `IOService::systemWillShutdown`，在关机开始时把屏幕变黑）：

1. 第一版：内核符号名长度写错（17 应为 18），路由失败，钩子没生效
2. 第二版：符号修正为 `__ZN9IOService18systemWillShutdownEj`，钩子生效；但在关机上下文里
   映射显存并清零，`IODeviceMemory::map()` 等 IOKit 完成等不到，关机卡死
3. 第三版：删掉显存映射，改用 OPP 图案发生器输出纯黑。结果分别是"底部白条 + 卡死"和
   "一半黑一半壁纸 + 卡死"——图案发生器只盖住了一部分扫描区域
4. 第四版：改为关机时只清 DisplayPort 的视频流使能位，一次读一次写。仍然卡死

结论：这条路在本机没有走通，四次尝试都以强制断电收场。已把驱动恢复到原始 0.6.0，
源码里的钩子、`shutdownBlank`、模式切换拦截全部撤销，ESP 与源码均已回滚。

## 12-08 深夜 · 稳定版打包

- 以回滚后的 0.6.0 为基准，只把 `rdna4Log()` 置空，其余逻辑不动
- 卸载 `rdna4-logd` 助手与 LaunchDaemon，删除 `/var/log/rdna4`
- 编译产物 SHA256 `424a719e1ba86eb5252860cfeb4891a46b53dbaeb85c9e711a66be01c651132f`
- 备份清理：ESP 内 7 个旧 kext 备份目录、本地 kext 副本全部删除

## 已知问题

- **关机闪屏**：未解决，改动已回滚，不再尝试
- **Wi-Fi 当前未加载**：2026-12-08 23:00 前后这次引导里 `AirportWCN7850` 没有起来，
  `networksetup` 只有以太网口，蓝牙正常；12-07 是实测可用的，待下一次引导复查
- **睡眠/唤醒**：没有做系统验证
- **开机 36 秒固件 POST**：BIOS 侧，未处理
