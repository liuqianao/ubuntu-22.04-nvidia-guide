# Ubuntu 22.04 排障记录｜NVIDIA 驱动安装报错与内核升级后断网

在 Ubuntu 22.04 上运行 NVIDIA 的 `.run` 安装器时，遇到了这条报错。

```text
ERROR: Unable to find the kernel source tree for the currently running kernel.
```

安装器找不到**当前内核的构建目录**。如果网络正常，先[检查内核头文件](#headers)，通常不需要为这条报错升级内核。如果升级后 Wi-Fi、蓝牙和手机 USB 网络共享都异常，先[从旧内核恢复联网](#network)。

本次案例使用 Ubuntu 22.04 官方 HWE 内核 `6.8.0-138-generic`。处理顺序是先补齐内核模块和固件，确认三种连接都恢复后，再处理 NVIDIA 驱动。其他机器请用自己的完整内核版本号。

## 1. 需要升级时，怎么选内核

先查看系统版本和正在使用的内核，记住能正常联网的版本，保留它以便回退。

```bash
lsb_release -ds
uname -r
apt-cache policy linux-generic linux-generic-hwe-22.04
```

Ubuntu 22.04 LTS 普通桌面使用 `generic` 内核时，优先沿用[官方维护的内核系列](https://ubuntu.com/kernel/lifecycle)，不要为了追新跨大版本。5.15 与 6.8 是两条维护线，中间的版本不能随意挑选。

| 当前情况 | 建议 |
| --- | --- |
| 正在用 5.15 GA，硬件工作正常 | 继续用 `linux-generic`，随系统接收 5.15 系列更新 |
| 已在用 6.8 HWE，或新硬件确实需要 HWE 支持 | 选 `linux-generic-hwe-22.04`，由 Ubuntu 提供配套更新 |

本例选择 **6.8 HWE**。只有需要安装或更新这一系列时，才在联网状态下执行下面的命令。使用 OEM 或定制内核的机器应先核对厂商支持，别直接切换。

```bash
sudo apt update
sudo apt install --install-recommends linux-generic-hwe-22.04
```

安装成功后重启，用 `uname -r` 确认实际启动的版本。无需升级 Ubuntu 发行版，也不用为了追新安装其他发行版的内核或 Mainline 测试包。

<a name="network"></a>

## 2. 新内核下 Wi-Fi、蓝牙和 USB 共享都异常

**先记下故障内核的完整版本号。** 在出问题的系统里执行 `uname -r`，例如 `6.8.0-138-generic`，包括末尾的 `-generic`。

如果有线网络可用，可以留在新内核里直接补包。完全断网时，按下面的步骤恢复联网。

1. 重启进入 GRUB 菜单。菜单隐藏时，UEFI 机器可在开机时连按 Esc，传统 BIOS 机器可尝试按住 Shift。
2. 进入 **Advanced options for Ubuntu**，选择之前能联网的旧内核，选不带 `recovery mode` 的普通启动项。进入桌面后确认可以联网。

> 在同一套 Ubuntu 系统里，旧内核也能给新内核补包。**这时 `uname -r` 显示的是旧内核，不能拿它当修复目标。**

列出本机安装的内核，输入刚才记下的故障版本号。只输入版本号，不带 `/boot/vmlinuz-`。

```bash
ls -1 /boot/vmlinuz-*
read -r -p '请输入故障内核版本号，例如 6.8.0-138-generic  ' K
```

在同一终端检查目标文件和软件包。若找不到对应的 `vmlinuz` 文件，先核对输入。如果缺少的包没有候选版本，检查 22.04 软件源，或按第 1 节更新同一官方系列，别混用不同版本的包。

```bash
ls -l "/boot/vmlinuz-$K"
sudo apt update
apt-cache policy "linux-modules-$K" "linux-modules-extra-$K" "linux-headers-$K" linux-firmware
```

确认版本正确后，执行下面的命令。若 APT 提示要删除现有内核或重要驱动，先取消并检查依赖。

```bash
sudo apt install "linux-modules-$K" "linux-modules-extra-$K" \
  "linux-headers-$K" linux-firmware
```

| 软件包 | 在这次排查中的作用 |
| --- | --- |
| `linux-modules` 和 `linux-modules-extra` | 为指定内核提供驱动模块，部分无线网卡、蓝牙或 USB 网卡会用到 |
| `linux-firmware` | 提供多种设备需要的固件，使用 22.04 软件源提供的版本，包名不拼内核号 |
| `linux-headers` | 为指定内核编译 NVIDIA 等外部模块提供头文件，单装它不能补回网卡驱动 |

<details>
<summary>如果只能临时联网，怎么先下载、再离线安装？</summary>

在同一台机器、同一套 Ubuntu 系统上，可以用下面两步替代上面的直接安装。先在能联网的旧内核里设置好 `K`，更新软件包索引后下载目标包和缺少的依赖。

```bash
sudo apt-get --download-only install "linux-modules-$K" "linux-modules-extra-$K" \
  "linux-headers-$K" linux-firmware
```

下载成功后保留 APT 缓存。断网后可以直接安装。如果中途重启或换了终端，先重新输入目标版本号设置 `K`。

```bash
sudo apt-get --no-download install "linux-modules-$K" "linux-modules-extra-$K" \
  "linux-headers-$K" linux-firmware
```

这样只安装指定的软件包和依赖，无需批量安装缓存里的所有 `.deb`。两个选项的用法见 [Ubuntu 22.04 的 apt-get 手册](https://manpages.ubuntu.com/manpages/jammy/en/man8/apt-get.8.html)。

**旧内核也无法联网时**，用另一台电脑下载，再用 U 盘带回。

1. 在故障机上用 `dpkg --print-architecture` 查看架构。从 [Ubuntu 22.04 软件包站](https://packages.ubuntu.com/jammy-updates/) 下载与该架构、目标内核匹配的包和依赖。
2. 留意公共头文件。本例的 [`linux-headers-6.8.0-138-generic`](https://packages.ubuntu.com/jammy-updates/linux-headers-6.8.0-138-generic) 还依赖 `linux-hwe-6.8-headers-6.8.0-138`。
3. 在故障机上新建一个空目录，只放本次所需的 `.deb`，在该目录内执行 `sudo apt install ./*.deb`。若仍缺依赖，先补齐再重试。

</details>

安装成功后，重启选回修复的内核。先用 `uname -r` 确认版本，再分别测试。

| 测试项 | 怎么判断恢复了 | 仍异常时先看什么 |
| --- | --- | --- |
| Wi-Fi | 能搜到热点、连接并打开网页 | `rfkill list` 检查无线开关，`nmcli device` 查看网卡状态 |
| 蓝牙 | 能扫描并连接耳机等设备 | `bluetoothctl list` 查看控制器，`systemctl status bluetooth` 查看服务 |
| 手机 USB 网络共享 | 电脑断开其他网络后，仍能通过手机上网 | 用数据线连接并打开手机的 USB 网络共享，对比插拔前后的 `lsusb` 和 `ip -br link` |

如果手机能被 `lsusb` 识别，却没有新增网络接口，先查 USB 网络驱动。如果接口已出现，继续查手机共享设置和网络连接。可用下面的命令查看本次启动的相关报错。

```bash
sudo journalctl -k -b --no-pager | grep -Ei 'firmware|wifi|wlan|bluetooth|btusb|rndis|cdc_|usbnet'
```

<a name="headers"></a>

## 3. 回到 NVIDIA 安装报错

这一步要在**准备长期使用的内核**里做。按 [NVIDIA 的 Ubuntu 安装说明](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/latest/ubuntu.html)，先补齐和当前内核完全匹配的头文件，再检查构建目录。

```bash
uname -r
sudo apt update
sudo apt install build-essential "linux-headers-$(uname -r)"
ls -l "/lib/modules/$(uname -r)/build/Makefile"
```

如果最后一条仍提示文件不存在，先检查头文件是否安装完整。若文件存在但 `.run` 仍然报错，查看 `/var/log/nvidia-installer.log` 中的首个错误。不要把 `--kernel-source-path` 指向其他版本的目录。

普通 Ubuntu 桌面建议使用[系统推荐的 NVIDIA 驱动](https://ubuntu.com/server/docs/how-to/graphics/install-nvidia-drivers/)。如果以前已经用 `.run` 成功装过驱动，切换安装方式前先按原安装器的说明卸载，避免两套驱动混装。仅出现开头的错误时，不要直接清空所有显卡包。

```bash
ubuntu-drivers devices
sudo ubuntu-drivers install
```

安装成功后重启。如果安装过程中提示登记 MOK 密钥，按屏幕提示完成登记。进入桌面后执行以下命令。

```bash
uname -r
nvidia-smi
```

能看到预期的内核版本、显卡型号和驱动版本，并且三种连接仍然正常，才算完成。若 `nvidia-smi` 失败，可查看 `sudo journalctl -k -b | grep -i nvidia`。使用 DKMS 编译驱动时再看 `dkms status`，预编译驱动不一定有 DKMS 记录。
