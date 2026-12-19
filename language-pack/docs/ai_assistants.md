---
title: AI 助手
---
# AI 助手

pokeldn 可以让你电脑上的 AI 助手（Claude、ChatGPT、Gemini、Cursor、LM Studio……）代为使用应用：主持或加入交换、将神秘礼物加入队列、生成宝可梦、开始和停止会话、读取日志、更改设置以及打开固件安装。它使用模型上下文协议（MCP），大多数助手都支持。该功能默认关闭。

## 开启

1. 打开 **设置 > AI 助手**，开启 **允许 AI 助手使用 pokeldn**。
2. 点击 **添加到 Claude Desktop**，然后退出并重新打开 Claude Desktop。对于其他应用，请点击 **其他应用……**，并粘贴它为相应应用显示的那一行。
3. 向你的助手提问，例如：“主持一场《朱／紫》的交换，交换一只异色皮卡丘”、“在《剑》中可以获得哪些神秘礼物？”或“我上一次会话为什么失败了？”

如果助手需要使用应用时它已关闭，命令会打开它。使用期间请保持 pokeldn 开启。

浏览器中的 ChatGPT 和 Gemini 无法访问你电脑上的应用。它们的桌面应用和命令行应用可以，前提是支持 MCP 服务器。

## 它能做什么

### 工具

| 工具 | 作用 |
| --- | --- |
| `app_status` | 开发板、密钥、射频、正在运行的会话以及任何更新 |
| `list_tools`, `describe_tool` | 游戏及其工具、每个工具的选项和主机上的操作步骤 |
| `set_tool_options` | 更改工具的选项，与“选项”面板中的操作相同 |
| `list_mystery_gifts`, `queue_mystery_gift` | 搜索 PKHeX 的活动数据库（标题、种类、形态、卡片 ID、初训家、训练家 ID）并将一份新副本加入队列 |
| `pokemon_options`, `build_pokemon`, `import_showdown`, `inspect_pokemon` | 查看合法的生成选项、生成一只自定义的合法宝可梦（性格、特性、精灵球、携带道具、招式、个体值／努力值、太晶、头目、极巨化、形态、遭遇……），导入 Showdown 粘贴文本或队伍，或检查文件是否合法 |
| `list_bank`, `bank_destinations`, `import_to_bank`, `remove_from_bank`, `queue_bank_pokemon`, `queue_pokemon_file`, `clear_offers` | 管理宝可梦银行，并填充或清空交换队列（外部文件会自动转换） |
| `start_session`, `stop_session`, `session_status` | 点击“开始”或“停止”，跟踪会话及其日志 |
| `list_received` | 从主机收到的宝可梦文件 |
| `get_settings`, `update_settings` | 训练家、交换和日志设置。密钥路径、插件和射频仍由你掌控 |
| `get_trainers`, `set_game_trainer` | 查看或更新各游戏的训练家，并采用从主机运行中检测到的训练家 |
| `list_raid_events` | 浏览已下载的《朱／紫》太晶团体战活动和《剑／盾》旷野地带新闻 |
| `list_saves`, `inspect_save` | 列出《火红／叶绿》的存档，并检查训练家、队伍和 PC 盒子 |
| `gts_status` | 只读的 GTS 中继状态、你的挂单／提供内容，以及公开挂单 |
| `list_macros` | 列出已保存的 Switch 控制器宏 |
| `list_boards`, `install_firmware` | 查看开发板并打开固件安装，后者需你在应用中确认 |
| `open_page` | 显示应用中的某个页面 |

### 资源与提示词

支持 MCP 资源的助手可以读取 `pokeldn://status`、`pokeldn://session/log`、`pokeldn://catalog`、`pokeldn://settings`、`pokeldn://bank`，以及 `pokeldn://docs/{name}` 下的任意文档页面（例如 `pokeldn://docs/gui` 或 `pokeldn://docs/sv`）。内置提示词（`host_trade`、`send_mystery_gift`、`import_showdown_team`、`diagnose_session`）为常见任务提供引导式工作流程。

开始会话会经过与点击“开始”相同的检查。在主机旁的人仍需按主机上的操作步骤执行，助手会为你读出这些步骤。

## 安全

- **默认关闭。** 在你开启之前，不会监听任何内容。关闭该功能会立即停止服务器。
- **仅限此电脑。** 服务器监听 `127.0.0.1`，需要只有此电脑上的设置才持有的令牌，并拒绝来自网页的请求。设置中的 **新令牌** 可随时替换令牌。
- **由你批准操作。** 助手在更改任何内容或开始会话之前，应用会询问：**拒绝**、**允许**，或 **在 pokeldn 关闭前允许**。并行请求会一次排队显示一个对话框，超时的对话框会自动关闭。读取操作从不询问。**再次询问** 会在选择“在 pokeldn 关闭前允许”后重新启用提示，而 **在助手更改任何内容前询问** 会关闭该询问。
- **固件** 绝不会在未经你在应用自身的“安装”对话框中按下按钮的情况下写入。

## 工作原理

服务器位于 `pokeldn/app/mcp.py`。它只使用 Python 标准库，因此不会增加体积或启动时间。它在 `http://127.0.0.1:47615/mcp` 通过 MCP 的 Streamable HTTP 传输提供 JSON 回复；如果该端口已被占用，则使用另一个端口。它在运行时，数据文件夹中的 `mcp.json` 会写明它的 URL 和令牌。`pokeldn --mcp`（`pokeldn/app/mcp_bridge.py`）是 stdio 客户端启动的命令：它会把每一行转发给应用，如有需要会先打开应用。这些工具位于 `gui/assistant.py`。它们驱动的视图与按钮相同，因此窗口中会显示助手所做的所有操作。
