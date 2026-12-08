# AstrBot 自定义帮助图片插件

`astrbot_plugin_help_image` 会在机器人收到 `help` 指令时，发送插件内置的一张自定义帮助图片。它不需要额外配置，也没有第三方 Python 依赖。

## 功能与工作方式

- 指令处理器由 `@filter.command("help")` 注册；在 AstrBot 使用默认命令前缀时，发送 `/help` 即可触发。
- 插件运行时会以 `main.py` 所在目录为基准，而不是依赖 AstrBot 的安装位置，因此移动或部署到其他环境后仍能正确定位图片。
- 图片查找顺序固定：先读取 `images/custom_help.png`；若文件不存在，再读取 `images/custom_help.jpg`。
- 找到图片后，插件用 AstrBot 的 `Comp.Image.fromFileSystem(...)` 构造图片消息并发送。
- 两个文件都不存在时，插件会记录错误日志，并在聊天中返回实际尝试读取的路径，便于排查。

当前项目自带的是 `images/custom_help.png`，所以现状下 `/help` 会发送这张 PNG 图片。

## 环境要求

- AstrBot `>=4.17.0`
- 已在 AstrBot 中接入以下任一平台适配器：`aiocqhttp`、`misskey` 或 `telegram`

`metadata.yaml` 已声明上述最低版本和平台范围；版本不满足时，AstrBot 会提示插件不兼容并阻止加载。

## 部署

### 方式一：从 AstrBot WebUI 安装

1. 下载本项目的 ZIP 包，或在发布后从插件仓库获取安装包。
2. 在 AstrBot WebUI 打开“插件”页面，选择安装本地插件/上传插件包。
3. 选择 ZIP 包并完成安装。
4. 在插件列表中确认插件已加载；如刚更新过文件，点击插件卡片的“重载插件”。

### 方式二：手动放入插件目录

1. 找到 AstrBot 的插件目录：`AstrBot/data/plugins/`。
2. 将整个 `astrbot_plugin_help_image` 文件夹复制到该目录中。最终结构应如下：

   ```text
   AstrBot/
   └─ data/
      └─ plugins/
         └─ astrbot_plugin_help_image/
            ├─ main.py
            ├─ metadata.yaml
            └─ images/
               └─ custom_help.png
   ```

3. 重启 AstrBot，或在 WebUI 的“插件”页面对该插件执行“重载插件”。
4. 使用已接入的平台向机器人发送 `/help` 测试。

> 如果你在 AstrBot 设置中修改了命令前缀，请使用“当前命令前缀 + `help`”。例如前缀设为 `!` 时，使用 `!help`。

## 注意事项

首次加载本插件时，AstrBot 会提示**有两对指令冲突**：本插件注册的 `help` 与 AstrBot 内置的 `help` 指令重名。

**正确处理方式是先不处理这个冲突**：暂时忽略该提示，直接到聊天中发送 `/help`，确认自定义帮助图片能够正常返回，确认之后再决定如何处理。如果一看到提示就去处理冲突，一旦图片帮助没有正常生效，就很难判断问题出在插件本身还是出在处理冲突的操作上。

图片发送正常之后，冲突有两种处理方式：

1. **关闭官方 `/help` 指令**：在 AstrBot WebUI 的指令（命令）管理页面找到内置的 `help` 指令并停用。此后用户发送 `/help` 只会收到本插件返回的帮助图片。
2. **不处理冲突**：保留两个 `help` 指令并存。此后用户发送 `/help` 时，系统的文字帮助和本插件的图片帮助都会返回。

> 建议顺序：先忽略冲突提示 → 验证 `/help` 能正常返回图片 → 再按上面任一种方式处理冲突。

## 替换帮助图片

不需要修改 `main.py`。只需替换 `images` 文件夹内的图片，并保持指定文件名。

### 使用 JPG

1. 准备新的 JPG 图片。
2. 将它命名为 `custom_help.jpg`。
3. 覆盖插件目录中的 `images/custom_help.jpg`。
4. 在 AstrBot WebUI 重载插件，然后发送 `/help` 验证。

### 使用 PNG

1. 准备新的 PNG 图片。
2. 将它命名为 `custom_help.png`，放进插件目录的 `images/` 文件夹。
3. 重载插件并发送 `/help` 验证。

PNG 的优先级高于 JPG：若 `custom_help.png` 与 `custom_help.jpg` 同时存在，插件只会发送 PNG。若想继续使用 JPG，请删除或改名 `custom_help.png`。

建议使用适合聊天窗口阅读的清晰图片，并在替换后确认文件扩展名真实匹配图片格式。请不要改动 `images` 文件夹名称，也不要改动 `custom_help.png`、`custom_help.jpg` 以外的文件名规则。

## 使用

插件加载成功后，在已接入的聊天平台中发送：

```text
/help
```

机器人将直接回复自定义帮助图片。该指令不需要参数。

## 常见问题

### 加载插件时提示 `help` 指令冲突

这是预期现象，说明本插件的 `help` 与 AstrBot 内置的 `help` 重名。请先不处理冲突，发送 `/help` 确认图片能正常返回，再参考上文「注意事项」决定关闭官方指令还是保留并存。

### 发送 `/help` 没有图片

先确认插件已在 AstrBot 的插件页加载成功，并使用了 AstrBot 当前配置的命令前缀。随后在插件页执行一次“重载插件”。

### 提示“找不到图片文件”

确认下列路径中至少有一个文件存在：

```text
astrbot_plugin_help_image/images/custom_help.png
astrbot_plugin_help_image/images/custom_help.jpg
```

文件名需完全一致。插件日志会显示实际读取的完整路径，可据此确认文件是否被放到了正确的插件目录。

### 修改图片后仍显示旧图

确认新文件已覆盖到正在运行的 AstrBot 实例的插件目录，然后在 WebUI 重载插件；必要时重启 AstrBot。若同时存在 PNG 和 JPG，请注意 PNG 会优先被发送。

## 元数据

插件元数据在 `metadata.yaml` 中维护，当前声明：

- 支持平台：`aiocqhttp`、`misskey`、`telegram`
- AstrBot 版本：`>=4.17.0`
- 仓库：<https://github.com/LiYH2008/astrbot_plugin_help_image>

这些字段使用 AstrBot 官方插件开发文档定义的 `support_platforms` 与 `astrbot_version` 字段。

## 许可证

本项目采用 [GNU Affero General Public License v3.0 or later](LICENSE)（AGPL-3.0-or-later）许可证，完整条款见 [LICENSE](LICENSE)。
