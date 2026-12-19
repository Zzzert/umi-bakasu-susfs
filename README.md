# Xiaomi Mi 10 (umi) BakaSU + SUSFS

适用于小米 10 标准版（`umi`）的 BakaSU + SUSFS boot 镜像，基于 Linux 4.19.325。

下载：[最新 Release](https://github.com/Zzzert/umi-bakasu-susfs/releases/latest)

> 仅限小米 10 标准版 `umi`。不要刷到 Mi 10 Pro / Ultra 或其他代号，也不包含 dtbo 镜像。

## 版本

- 内核：`4.19.325-cip135-st19-perf`
- BakaSU 驱动：`v4.1.0-c4dd1906`，版本码 `35341`，UAPI `7`
- BakaSU Manager：`v4.2.0-rc3`（35337/7）
- SUSFS：`v2.3.0`
- 设备：Xiaomi Mi 10 `umi` / Android 13 / HyperOS OS1.0

## 文件

- `boot-bakasu-umi.img`：带 SUSFS 的主 boot
- `boot-bakasu-umi-nosusfs.img`：上一版无 SUSFS 的 BakaSU boot，可用于回退
- `BakaSU-Manager.apk`：BakaSU Manager
- `umi-BakaSU-SUSFS-v1.0.0.zip`：以上文件加说明、截图和校验和的打包

原厂 stock boot 没有放进仓库；完整恢复请使用自己的原厂 boot 备份或对应 HyperOS 固件。

## 刷入

需要解锁 bootloader。手机进入 bootloader 后：

```sh
fastboot flash boot boot-bakasu-umi.img
fastboot reboot
```

只刷 boot 分区。原厂 dtbo 保留，不需要刷 dtbo。

## 回退

回到无 SUSFS 的 BakaSU：

```sh
fastboot flash boot boot-bakasu-umi-nosusfs.img
fastboot reboot
```

完全回到原厂：使用自己的 stock boot 备份或完整 HyperOS 固件恢复。

## 已验证

本构建在 Mi 10 标准版上通过 OTG fastboot 刷入并启动，BakaSU Manager 显示：

- Built-in 工作中
- 内核 `4.19.325-cip135-st19-perf`
- 驱动 `v4.1.0-c4dd1906 (35341/7)`
- SuSFS 版本 `v2.3.0`


## SUSFS 配置

已启用：

- `SUS_PATH`
- `SUS_MOUNT`
- `SUS_KSTAT`
- `SPOOF_UNAME`
- `ENABLE_LOG`
- `HIDE_KSU_SUSFS_SYMBOLS`
- `SPOOF_CMDLINE_OR_BOOTCONFIG`
- `OPEN_REDIRECT`
- `SUS_MAP`

内核侧是 SUSFS v2.3.0。BakaSU 当前主线中更新的 UID 过滤类功能需要更新版内核侧 SUSFS，本构建没有包含。

## 构建来源

- 内核基线：[omertrans678/xiaomi-umi-sukisu-susfs](https://github.com/omertrans678/xiaomi-umi-sukisu-susfs)，分支 `main`
- BakaSU：[Baka-SU/BakaSU](https://github.com/Baka-SU/BakaSU)，提交 `c4dd19060856d132713a944f5d084e8b20144127`
- SUSFS：v2.3.0
- BakaSU Manager：v4.2.0-rc3

更多构建参数和修改说明见 [docs/BUILD.md](docs/BUILD.md)。

## 文件校验

发布页的 `SHA256SUMS.txt` 包含各发布资产的 SHA256：

- `boot-bakasu-umi.img`：`3c31860d371a1a1570045124bc3612e967e4d9bb3c8391ad7c20d4a14cfee065`
- `boot-bakasu-umi-nosusfs.img`：`a63969ba6bcc3c7a7dd5572e78bd9c897e04cafe596ca780c71544a6f3ffb580`
- `BakaSU-Manager.apk`：`c0691ae20e32fc8e33b0f00fd3258d3e77cb4e8260bf2678dad54a26d564de24`
