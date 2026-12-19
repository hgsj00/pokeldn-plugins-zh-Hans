---
title: 代码组织
---

# 代码组织

CLI 与桌面应用共用 [`pokeldn/app/catalog.py`](https://github.com/Decryptu/pokeldn/blob/main/pokeldn/app/catalog.py) 中的工具目录。`bin/` 中的启动器负责参数解析与会话编排。游戏包负责各自的通信格式与状态机。`pokeldn/ldn/` 中共享的 LDN 与 Pia 传输层与具体游戏无关。[`services/pkhex/`](https://github.com/Decryptu/pokeldn/tree/main/services/pkhex) 为这两个界面构建并校验宝可梦。

## 宝可梦准备

交换前，PKHeX 会检查最终提供的宝可梦。导入的宝可梦会保留其初训家，除非用户明确要求更改。参见[初训家](gui.md#original-trainer)与 [HOME 追踪码设置](gui.md#the-home-tracker-setting)。

在《火红》与《叶绿》中，未知图腾的字母取决于其 PID。PKHeX 的 Method H 生成器会忽略异色请求，其遭遇数据将 Viapois Chamber 的 1% 栏位列为 Z，而游戏将其列为 !（[wild_encounter.c](https://github.com/pret/pokefirered/blob/master/src/wild_encounter.c)）。构建器会自行抽取 Tanoby 的栏位。PKHeX 的合法性检查会接受这个 !。

### 选择遭遇

选择一次遭遇可以将搜索限定到一个地点、一种遭遇类型与一个游戏版本，或一张礼物卡。选择器会显示等级范围、相遇时的种类以及能否为异色。未作选择的构建会在可用遭遇中搜索合法的匹配项。

### Showdown 配置

粘贴一份 Showdown 配置以填入待提供的宝可梦。交换队列会按顺序接受多份配置。不受支持但可以跳过的选项会生成一条提示。无法读取的配置与不合法的请求会被拒绝。

### 送回交换

送回（`--trade-back`）会在队列中的每次交换之后紧跟一次回传交换。按提示再次交换，即可取回同一条记录，包括游戏主机应用的任何进化。此模式用于本地交换。

一台模拟运行的法文版《火红》用勇基拉进行交换，取回时它已成为一只合法的胡地。一台模拟运行的《盾》用熊徒弟换取大岩蛇，再用大岩蛇换回熊徒弟，随后按 B 离开。

### 主机显示的宝可梦

保存主机显示的宝可梦（`--save-shown FOLDER`）会在交换确认之前写入显示的记录。应用会将这些文件保存在 `Shown` 中，与已接收的交换及银行分开。

### 结束一次运行

主机端通常会在一次交换后游戏主机离开时停止。《火红／叶绿》的主机端在游戏主机于交换前离开时也会停止。加入端会跟随游戏主机的会话。《朱／紫》、《传说 阿尔宙斯》与《传说 Z-A》在某个位置未发生交换后可以恢复搜索。

使用 `--hold-after-trade N` 可在最后一次队列交换 N 秒后离开。

## 验证

[CI 工作流](https://github.com/Decryptu/pokeldn/blob/main/.github/workflows/check.yml)定义了构建与测试命令。
