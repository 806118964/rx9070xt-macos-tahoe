# 上游项目与本构建的改动

## 上游

| 项目 | 值 |
|---|---|
| 仓库 | <https://github.com/RX4Darwin/AMDRadeonRDNA4.kext> |
| 基点提交 | `1ce04c1` — "next is 0.6.0" |
| 版本 | 0.6.0 |
| 许可证 | BSD 3-Clause，© 2026 Sunneva N. Mariu |
| Bundle ID | `com.hackintosh.AMDRadeonRDNA4` |

上游说明：macOS 的 AMD 支持止于 RDNA 2，RDNA 3/4 没有驱动；这个项目自己驱动 Navi 48 / Navi 44，
包括 DCN 4.01 显示管线、Metal 驱动、GFX12 计算队列，是一个 Lilu 插件，由 OpenCore 注入。

## 本构建

| 项目 | 值 |
|---|---|
| 构建日期 | 2026-12-08 |
| 构建环境 | macOS 26.7.3，Xcode Command Line Tools 的 clang，无 KDK（链接时 `check-undefined: SKIPPED`） |
| 产物 | `driver/AMDRadeonRDNA4.kext` |
| SHA256（`Contents/MacOS/AMDRadeonRDNA4`） | `424a719e1ba86eb5252860cfeb4891a46b53dbaeb85c9e711a66be01c651132f` |

### 改动一：关闭日志（`patches/0001-retire-logging.patch`）

- `src/klog.cpp`：`rdna4Log()` 变成空实现，不再格式化、不写 `IOLog`、不写环形缓冲
- `append()` 标 `__attribute__((unused))`，消除编译告警
- 配套在系统里移除 `rdna4-logd` 助手与 `org.rdna4.logd` LaunchDaemon，删除 `/var/log/rdna4`

除日志外，这段改动不影响任何驱动路径。

### 改动二：N48N 会话与 VMID 池化（`patches/0002-n48n-vmid-pooling.patch`）

本地开发中的特性，来自 `src/compute.*` 与 `src/n48n*`：

- `kN48nSessions` 从 3 提到 6：桌面侧 8 个地址空间里留几个给 WindowServer，其余给并发的解码/计算客户端
- 新增 `rdna4-n48n-pooled=1` 启动参数：会话只在有任务时借用一个 VMID，空闲即归还，
  常驻的 VT XPC 进程不再长期占住一个地址空间
- 会话记录 `lastUse`，全部地址空间借出时挑最闲的回收；`flush` 对未绑定的会话直接返回

这个特性默认关闭（不加 `rdna4-n48n-pooled=1` 时行为与上游一致），只有"6 个会话"是常开的。

## 复现

```bash
git clone https://github.com/RX4Darwin/AMDRadeonRDNA4.kext.git
cd AMDRadeonRDNA4.kext && git checkout 1ce04c1
git apply /path/to/patches/0001-retire-logging.patch
git apply /path/to/patches/0002-n48n-vmid-pooling.patch   # 可选
make kext
```

## 边界

- 这是个人非官方构建，上游作者没有参与、也没有背书
- 本仓库没有附带 Wi-Fi/蓝牙驱动（GPL，未取得源码，不再分发），详见 [NOTICE.md](../NOTICE.md)
- 关机闪屏问题没有解决，相关内核改动已全部回滚，不在本构建里；经过见
  [session-log.md](session-log.md)
