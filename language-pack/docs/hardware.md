---
title: 硬件与设置
nav_order: 9
has_children: true
---

# 硬件与设置

射频部分是一块通过 USB 串口连接、运行 `firmware/esp32` 的 ESP32 开发板；LDN、Pia 与游戏在主机端以 Python 运行，无需 root 权限，也无需 Wi-Fi 驱动。每款游戏都通过它进行交换。Linux 主机也可以改为直接驱动一块支持 AP 模式的 Wi-Fi 网卡；该方式属于旧式方案。
