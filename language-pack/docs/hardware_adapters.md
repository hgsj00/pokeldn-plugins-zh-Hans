---
title: 适配器
parent: Hardware and setup
nav_order: 3
---

# Wi-Fi 适配器

Linux 主机可以以 root 身份直接驱动一块支持 AP 的 Wi-Fi 网卡，取代 [ESP32 射频](hardware_esp32.md)。这条路径属于旧式方案。

| 症状 | 原因 |
|---|---|
| AP 启动时出现虚拟机管理程序式的 USB 断开 | USB 模式切换（见下文） |
| 主机静默无输出 | 未设置 `accept_decrypted_ccmp` |
| `dmesg` 中出现 `failed to get tx report from firmware` | 主机自身的拆除动作 |

## 通过 ldnd 使用 Windows USB Wi-Fi

Windows 可以通过 unlimitedcoder2 的 [ldnd 0.0.5](https://gist.github.com/unlimitedcoder2/af2f09694563c6a6cd3d3e9ec45750bd) 使用外置 USB Wi-Fi 适配器加入和主持。ldnd 在 Linux 内核库中运行适配器的 Linux 驱动，并通过命名管道 `\\.\pipe\ldnd` 将该内核的套接字借给 pokeldn，因此随附的 LDN 库会像在 Linux 网卡上那样通过它扫描、加入和主持。Switch 密钥仍来自 pokeldn 的设置。

在应用中打开 **插件**，然后在 **射频** 下选择 **USB Wi-Fi 适配器（Windows）**。它的卡片会引导你完成设置：

1. 下载 ldnd.exe、[Zadig](https://zadig.akeo.ie/) 和一个 [linux-firmware](https://gitlab.com/kernel-firmware/linux-firmware/-/tags) 发行版。把 ldnd.exe 放入 pokeldn 数据文件夹的 `ldnd` 文件夹（`%APPDATA%\pokeldn\ldnd`；点击 **打开 ldnd 文件夹** 即可打开），并在那里解压 linux-firmware。更新永远不会改动该文件夹。放在其他任何位置也可以：改为在卡片上选择 ldnd.exe 和固件文件夹。
2. 在 Zadig 中选择 **Options, List All Devices**，挑选适配器并用 WinUSB 执行 **Replace Driver**，然后重新插拔适配器。此后，在设备管理器中恢复其原始驱动之前，Windows 无法通过该适配器使用 Wi-Fi。
3. 在卡片上选择适配器。pokeldn 会列出位于 WinUSB 上的 USB 设备，以及仍使用 Windows 驱动的网络适配器（并会标明）；也可以手动输入其 USB ID（`VID:PID`，与 Zadig 显示的一致）。

开启 **会话需要时为我启动 ldnd.exe** 后，当管道尚未打开时，在会话上按开始会启动 `ldnd.exe --usb VID:PID --firmware DIR`，会话最多等待 30 秒，直到 ldnd 打开适配器。卡片上的 **启动 ldnd.exe** 会手动执行同样的操作，**显示其输出** 则显示 ldnd 打印的内容；该输出也会保存在 `logs\ldnd.log` 中，并写入正在运行的会话日志。ldnd.exe 会在会话之间保持运行，并随 pokeldn 一起结束。在 pokeldn 外部启动的 ldnd 会按原样使用。

在 PowerShell 中，自行启动 ldnd，并在运行任意游戏惯用的启动器之前选择它：

```powershell
ldnd.exe --usb 0BDA:B812 --firmware linux-firmware-20260810
$env:POKELDN_RADIO = 'ldnd:'
python bin/swsh_gift_host.py --keys C:\Switch\prod.keys --species 25 --level 25
```

空参数会选择 `\\.\pipe\ldnd`；冒号之后可以跟另一个管道名（ldnd 的 `--socket`）。`POKELDN_LDND_WAIT` 表示一次运行等待管道出现的秒数。

该工具会复用或替换先前一次 ldnd 运行遗留的接口。主持遵循与 Linux 驱动相同的[主机模式](#host-modes)。在关联之前，USB 驱动可能需要大约 30 秒进行设置。

离线测试通过 ldnd 的线上格式驱动一个脚本化的 ldnd。Windows 适配器搭配零售版主机的情况尚未在此后端上测试。

## 已测试网卡

| 型号 | 类型 | 驱动 | 在已测试主机上的结果 |
|---|---|---|---|
| TP-Link Archer T3U（`2357:012d`） | 外置 USB | `rtw88_8822bu` | 可靠；参考适配器 |
| ALFA AWUS036ACHM | 外置 USB | `mt76x0u` | 可靠 |
| Realtek RTL8821CE | 内置 PCIe | `rtw88_8821ce` | 可靠 |
| AMD RZ616 | 内置 M.2 | `mt7921e` | 速度约为一半，有时在退出前死锁 |
| MT7601U | 外置 USB | `mt7601u` | 原版驱动没有 AP 模式；需要固定版本的 `mt7601u-ap` DKMS 模块（[树莓派主机](hardware_raspberry_pi.md)） |
| Intel AX200 | 内置 M.2 | `iwlwifi` | 失败：无法分配 IP |
| Atheros AR9271 | 外置 USB | `ath9k_htc` | 失败：通常无法分配 IP |

## 主机模式

`--skip-encryption` 会跳过 LDN 的 Python CCMP 步骤，让 mac80211 或硬件只应用一次 CCMP；流量在空中仍保持加密。Archer T3U（`config/host.toml` 中的 `skip_encryption = true`）和 ALFA AWUS036ACHM 都需要它。

`--accept-decrypted-ccmp` 面向这样的监听模式驱动：它们在硬件解密后的明文周围保留 CCMP 头与 MIC，Archer T3U 的 `rtw88_8822bu` 便是如此；它会在把明文转发给 `ldn-tap` 之前剥掉 MIC。ALFA 请保持关闭，因为它交付的是标准帧。

| 适配器 | 主机配置 |
|---|---|
| TP-Link Archer T3U | 仓库跟踪的 `config/host.toml` 配置档；不加任何 Wi-Fi 标志 |
| ALFA AWUS036ACHM | `--phy phyN --skip-encryption --no-accept-decrypted-ccmp` |

`phy = "auto"` 只会解析单个 `rtw88_8822bu` USB `2357:012d` 设备，若没有或有多个则失败。显式的 `--phy phyN` 始终优先；请仅在一次性调试时使用，因为每次重新枚举后编号都会改变。启动时会打印检测到的配置档、发送与接收模式，以及标志与已验证配置档不一致时的警告。

## TP-Link Archer T3U

`rtw88_8822bu` 自内核 6.11 起进入主线，并列出该 USB id。确认内核已将其绑定：

```bash
modinfo rtw88_8822bu | grep -i 2357
lsusb | grep -i 2357
iw dev
```

### 让 NetworkManager 不要接管适配器本身

NetworkManager 会占用适配器热插拔产生的接口（`wlx...`）并启动一次后台扫描；信道切换会在接口出现后不久让射频停止工作（实测 11 秒）：

```text
rtw88_8822bu 3-1:1.0: write register 0x81c failed with -71
usb 3-1: USB disconnect, device number 2
```

将适配器与 LDN 接口排除在外：

```text
# /etc/NetworkManager/conf.d/zz-ldn-unmanaged.conf
[keyfile]
unmanaged-devices=interface-name:ldnclient;interface-name:ldn;interface-name:ldn-mon;interface-name:ldn-tap;interface-name:wlx*;interface-name:wlan*
```

该文件必须排在最后（`zz-`）：某些发行版会附带一个更靠后的文件，其中设置 `unmanaged-devices=none`。重新加载 NetworkManager；`nmcli device status` 必须把该适配器显示为 `unmanaged`，`NetworkManager --print-config | grep unmanaged` 则必须显示该列表。若其中没有 `ldnclient`，NetworkManager 会抢占加入操作创建的接口，把 wpa_supplicant 指向它，加入便以 `[Errno 114] Match already configured` 失败。

### 禁用驱动的 USB 3 模式切换

`rtw88_usb` 默认为 `switch_usb_mode=Y`，这会在驱动加载后把适配器重新枚举为 USB 3 模式。直通该设备的虚拟机管理程序会看到一次断开，LDN 接口随之消失，主机在主持初期就终止（实测约 1 秒），且之前没有任何驱动错误：

```text
RuntimeError: 802.11 beacon injector stopped: [Errno 100] Network is down
```

该参数自身的说明指出，USB 3 模式可能干扰 2.4 GHz，也就是 LDN 使用的频段。

```text
# /etc/modprobe.d/rtw88-ldn.conf
options rtw88_usb switch_usb_mode=N
options rtw88_core disable_lps_deep=Y
```

之后重新插拔适配器：在断电之前它会一直停留在 USB 3 模式。它随后只会枚举一次，且为高速模式（开关开启时会枚举两次，先高速、后 SuperSpeed）：

```bash
cat /sys/bus/usb/devices/*/speed     # 480, not 5000
cat /sys/bus/usb/devices/*/version   # 2.10, not 3.00
```

### 运行前先将适配器接口关闭

处于 up 状态的受管接口会占住射频的信道。`transport.free_radio()` 会将其关闭；直接运行 `tools/ldn/ldn_scan.py` 则不会：

```text
OSError: [Errno 16] Device or resource busy
```

```bash
sudo ip link set wlxXXXXXXXXXXXX down
```

若有终止脚本把基础接口重新启用，下一次启动就会以该错误失败。任何为了让内核 `iw scan` 而启用该接口的操作，都必须在交接前再次将其关闭。

### 验证

`./scripts/preflight_pi.sh` 可在任意 Linux 主机上运行。
