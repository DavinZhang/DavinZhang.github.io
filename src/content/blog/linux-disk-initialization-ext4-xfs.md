---
title: "Linux 新磁盘初始化指南：ext4 与 XFS 两种方案"
description: "从识别磁盘、创建 GPT 分区，到格式化为 ext4 或 XFS、使用 UUID 挂载并配置开机自动挂载的完整操作指南。"
date: "2026-08-13"
draft: false
sticky: false
heroImage: ''
showHeroImage: false
tags:
  - Linux
  - ext4
  - XFS
  - 磁盘管理
categories:
  - Linux 运维
series: []
comments: true
sidebar:
  enable: true
  toc: true
  relatedPosts: true
---

# Linux 新磁盘初始化指南：ext4 与 XFS 两种方案

本文介绍如何在 Linux 中初始化一块新磁盘，并分别给出 **ext4** 和 **XFS** 两种文件系统的完整操作步骤。内容覆盖磁盘识别、GPT 分区、格式化、临时挂载、通过 UUID 配置开机自动挂载，以及最终验证。

> **危险操作提示：** 分区和格式化会破坏目标磁盘上的原有数据。执行每条命令前，都要再次确认设备名。本文以新磁盘 `/dev/sdb`、新分区 `/dev/sdb1` 和挂载目录 `/data` 为例；请根据实际环境替换，切勿直接复制设备名执行。

## 1. ext4 和 XFS 应该选哪个

| 对比项 | ext4 | XFS |
| --- | --- | --- |
| 适合场景 | 系统盘、普通服务器、中小文件和通用负载 | 大容量数据盘、大文件、日志和高并发 I/O |
| 在线扩容 | 支持 | 支持 |
| 缩容 | 支持离线缩容 | 通常不支持缩容 |
| 常用检查与修复工具 | `e2fsck`、`fsck.ext4` | `xfs_repair` |
| 使用特点 | 通用、成熟、管理灵活 | 擅长并行 I/O 和大文件，不适合有缩容需求的场景 |

没有特殊需求时选择 ext4 通常最省心；大容量、高并发的数据盘可以优先考虑 XFS。已经格式化的分区不能通过修改挂载参数在两者之间切换，更换文件系统通常需要先备份数据，再重新格式化和恢复。

## 2. 操作前确认环境

### 2.1 查看磁盘、分区和文件系统

先查看块设备的名称、容量、型号、文件系统和挂载点：

```bash
lsblk -o NAME,PATH,SIZE,MODEL,SERIAL,TYPE,FSTYPE,MOUNTPOINTS
```

再查看更完整的分区表：

```bash
sudo fdisk -l
```

查看当前已经挂载的文件系统：

```bash
df -Th
```

假设输出中有一块容量符合预期、没有分区且没有挂载点的新磁盘：

```text
NAME PATH      SIZE MODEL       TYPE FSTYPE MOUNTPOINTS
sda  /dev/sda  100G SystemDisk disk
├─sda1          1G              part vfat   /boot/efi
└─sda2         99G              part ext4   /
sdb  /dev/sdb  500G DataDisk   disk
```

这里 `/dev/sda` 是正在使用的系统盘，`/dev/sdb` 才是准备初始化的新数据盘。

> 云服务器重启或调整磁盘后，`/dev/sdb` 这样的名称有可能变化。识别磁盘时应同时核对容量、型号和序列号，而不是只看设备名。

### 2.2 确认目标磁盘没有被使用

以下命令应当没有输出；如果有输出，说明磁盘或其分区正在挂载，不能继续格式化：

```bash
findmnt -S /dev/sdb
findmnt -S /dev/sdb1
```

还可以检查它是否被 LVM、RAID 或交换分区占用：

```bash
lsblk -o NAME,TYPE,FSTYPE,MOUNTPOINTS /dev/sdb
sudo pvs
cat /proc/mdstat
swapon --show
```

如果目标磁盘已有数据、属于 LVM/RAID，或者无法确认用途，应停止操作，先完成备份和环境核实。

### 2.3 安装所需工具

Ubuntu/Debian：

```bash
sudo apt-get update
sudo apt-get install -y parted e2fsprogs xfsprogs
```

RHEL、Rocky Linux、AlmaLinux：

```bash
sudo dnf install -y parted e2fsprogs xfsprogs
```

## 3. 创建 GPT 分区

本文让新分区使用整块磁盘。先再次确认目标：

```bash
lsblk -o NAME,PATH,SIZE,MODEL,SERIAL,TYPE,FSTYPE,MOUNTPOINTS /dev/sdb
```

确认无误后，创建 GPT 分区表和一个占满磁盘的分区：

```bash
sudo parted -s /dev/sdb mklabel gpt
sudo parted -s -a optimal /dev/sdb mkpart primary 0% 100%
sudo partprobe /dev/sdb
sudo udevadm settle
```

> `mklabel gpt` 会替换原有分区表。只有确认 `/dev/sdb` 是允许清空的新磁盘时，才能执行。

检查结果：

```bash
lsblk -o NAME,PATH,SIZE,TYPE,FSTYPE,MOUNTPOINTS /dev/sdb
sudo parted /dev/sdb print
```

普通 SATA/SCSI 磁盘的第一个分区通常是 `/dev/sdb1`。NVMe 磁盘则通常类似 `/dev/nvme1n1p1`，不要机械地在设备名后追加 `1`。

接下来只选择下面一种方案执行。**不要在同一个分区上先后执行 ext4 和 XFS 的格式化命令。**

## 4. 方案一：初始化为 ext4

### 4.1 创建 ext4 文件系统

将 `/dev/sdb1` 格式化为 ext4，并设置卷标 `data`：

```bash
sudo mkfs.ext4 -L data /dev/sdb1
```

检查文件系统信息：

```bash
sudo blkid /dev/sdb1
sudo file -s /dev/sdb1
```

### 4.2 创建目录并挂载

```bash
sudo mkdir -p /data
sudo mount /dev/sdb1 /data
```

验证挂载结果：

```bash
findmnt /data
df -Th /data
```

预期可以看到 `/data` 的文件系统类型为 `ext4`。

### 4.3 使用 UUID 配置自动挂载

获取 UUID：

```bash
sudo blkid -s UUID -o value /dev/sdb1
```

先备份 `/etc/fstab`：

```bash
sudo cp -a /etc/fstab /etc/fstab.backup
```

编辑 `/etc/fstab`：

```bash
sudoedit /etc/fstab
```

添加一行，并将 `<UUID>` 替换为上一条命令的实际输出：

```text
UUID=<UUID>  /data  ext4  defaults,nofail  0  2
```

说明：

- 使用 UUID 比写 `/dev/sdb1` 更可靠，因为设备名可能在重启后发生变化。
- `nofail` 表示数据盘缺失时不阻塞系统启动；如果业务要求磁盘缺失时必须阻止服务启动，可以不使用该参数，并通过 systemd 明确设置服务依赖。
- 最后一列 `2` 表示启动时在根文件系统之后检查该 ext4 文件系统。

## 5. 方案二：初始化为 XFS

如果已经执行了 ext4 方案，就不要继续在同一个 `/dev/sdb1` 上执行本节。以下步骤适用于决定使用 XFS 的新分区。

### 5.1 创建 XFS 文件系统

将 `/dev/sdb1` 格式化为 XFS，并设置卷标 `data`：

```bash
sudo mkfs.xfs -L data /dev/sdb1
```

检查文件系统信息：

```bash
sudo blkid /dev/sdb1
sudo xfs_info /dev/sdb1
```

如果工具提示设备中已经存在文件系统签名，应先停下来确认磁盘是否选错。只有明确要覆盖已有文件系统时才考虑 `mkfs.xfs -f`；不要把 `-f` 当成默认参数使用。

### 5.2 创建目录并挂载

```bash
sudo mkdir -p /data
sudo mount /dev/sdb1 /data
```

验证挂载结果：

```bash
findmnt /data
df -Th /data
```

预期可以看到 `/data` 的文件系统类型为 `xfs`。

### 5.3 使用 UUID 配置自动挂载

获取 UUID：

```bash
sudo blkid -s UUID -o value /dev/sdb1
```

备份并编辑 `/etc/fstab`：

```bash
sudo cp -a /etc/fstab /etc/fstab.backup
sudoedit /etc/fstab
```

添加下面一行，并替换 `<UUID>`：

```text
UUID=<UUID>  /data  xfs  defaults,nofail  0  0
```

XFS 通常将最后一列设为 `0`，因为启动阶段不使用传统 `fsck` 流程检查它；需要修复时使用 `xfs_repair`，且通常要先卸载文件系统。

## 6. 验证 `/etc/fstab`

无论选择 ext4 还是 XFS，修改 `/etc/fstab` 后都不要直接重启。先让 systemd 重新读取配置，再检查挂载定义：

```bash
sudo systemctl daemon-reload
sudo findmnt --verify --verbose
```

然后卸载并按照 `/etc/fstab` 重新挂载，验证自动挂载配置确实可用：

```bash
cd /
sudo umount /data
sudo mount -a
findmnt /data
df -Th /data
```

创建一个测试文件，确认文件系统可写：

```bash
sudo touch /data/.write-test
ls -la /data/.write-test
sudo rm /data/.write-test
```

如果 `/data` 要交给某个业务用户使用，还需要根据实际用户和用户组调整所有权。例如：

```bash
sudo chown appuser:appuser /data
sudo chmod 0755 /data
```

不要直接照抄 `appuser`，应替换为真实的服务账户。也不建议为图省事把业务目录设置成 `777`。

## 7. 常见问题

### 7.1 `mount -a` 报错

先检查 `/etc/fstab` 中的 UUID、文件系统类型、挂载目录和空格分隔是否正确：

```bash
sudo blkid /dev/sdb1
sudo findmnt --verify --verbose
```

如果刚刚修改过 `/etc/fstab`，还应执行：

```bash
sudo systemctl daemon-reload
```

### 7.2 提示目标正在使用

查看哪个进程正在访问挂载点：

```bash
sudo fuser -vm /data
```

停止相关服务、将终端切换到其他目录后，再尝试卸载。不要在文件系统仍挂载时执行格式化或离线修复。

### 7.3 `/dev/sdb1` 没有出现

重新读取分区表并等待设备事件完成：

```bash
sudo partprobe /dev/sdb
sudo udevadm settle
lsblk /dev/sdb
```

若内核提示设备繁忙，应检查它是否已经被挂载或被 LVM、RAID、swap 使用，不要强行继续。

### 7.4 如何查看当前目录使用的文件系统

```bash
findmnt -no SOURCE,FSTYPE,OPTIONS /data
```

只查看根目录：

```bash
findmnt -no SOURCE,FSTYPE,OPTIONS /
```

## 8. 完整检查清单

初始化完成后，逐项确认：

- 已通过容量、型号和序列号确认目标磁盘，不是系统盘。
- 新分区已经创建，设备名与预期一致。
- 只选择了 ext4 或 XFS 中的一种格式化方案。
- `blkid` 显示的文件系统类型正确。
- `/data` 已成功挂载，并且能够正常读写。
- `/etc/fstab` 使用 UUID，而不是不稳定的设备名。
- `findmnt --verify` 和 `mount -a` 均未报错。
- 已根据业务服务账户设置目录所有权和权限。
- 重要数据另有备份；文件系统日志和 RAID 都不能代替备份。

至此，新磁盘就已经完成分区、文件系统初始化和持久化挂载配置。
