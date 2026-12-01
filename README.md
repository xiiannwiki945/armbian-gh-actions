# Armbian for Dell Wyse 5070 (uefi-x86)

使用 GitHub Actions 云端编译 Armbian 固件，目标机型为 Dell Wyse 5070（x86_64 / UEFI）。

## 编译参数

| 项 | 值 |
|---|---|
| 目标板型 | `uefi-x86`（通用 x86_64 UEFI） |
| 系统版本 | Debian Bookworm |
| 内核分支 | `current`（当前主线） |
| 版本类型 | Server（无桌面，`BUILD_DESKTOP=no`） |
| 内存/磁盘 | GitHub `ubuntu-22.04` runner，编译前自动清理磁盘 |

## 如何触发

- 自动：push 到 `main` 分支即触发；
- 手动：GitHub 仓库 → Actions → `Build Armbian (Wyse 5070 / uefi-x86 Bookworm Server)` → **Run workflow**。

编译预计耗时 2~4 小时（云端运行，不占本地资源）。

## 下载产物

编译成功后，在本次 Actions 运行的页面底部 **Artifacts** 区域下载：

- `armbian-uefi-x86-bookworm-server` —— 含 `.img.xz` 镜像（及 `.sha` 校验文件）

失败时会自动上传 `armbian-build-debug-logs`，便于排查。

## 烧写到 U 盘 / 硬盘

在 Linux 下（假设设备为 `/dev/sdX`，**请务必确认设备名，写错会清空磁盘**）：

```bash
# 1. 解压镜像
xz -dk Armbian_unofficial_*.img.xz

# 2. 写入设备（会清空整盘）
sudo dd if=Armbian_unofficial_*.img of=/dev/sdX bs=1M status=progress conv=fsync
sync
```

Windows 下可用 Rufus 选择解压后的 `.img` 写入。

## Wyse 5070 BIOS 注意事项

1. 开机按 **F2** 进入 BIOS Setup。
2. `General → Boot Sequence`：设置为 **UEFI**，关闭 Legacy/CSM。
3. `Secure Boot`：建议 **Disabled**（Armbian 未签名内核可能无法启动）。
4. `System Information`：确认已启用 `UEFI Boot`。
5. 从 U 盘启动：开机按 **F12** 选择 UEFI 启动项。

首次登录：用户 `root`，默认密码 `1234`（首次登录会强制修改）。
