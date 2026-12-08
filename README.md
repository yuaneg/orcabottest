# Release Notes Bot

| 字段 | 值 |
| --- | --- |
| 名称 | Release Notes Bot |
| 用途 | 将变更记录整理成面向用户的中文发布说明。 |
| 建议 Agent | Codex |
| 角色和输出规则 | [SOUL.md](SOUL.md) |
| 分享包配置示例 | [bot.json](dev.orca.bot-sharing/bot.json) |

`bot.json` 展示 Orca 分享包内的 Bot 元数据。原生链接导入会从 Orca 分享服务获取已发布的包。

## 在 Orca 中试用

[**在 Orca 中安装 Release Notes Bot**](https://share.orca.dev/bots/share/07317e564f7f447a90138ef918dca7d9)

也可以复制上面的 Orca 分享链接，在桌面端选择 **Bots → + → 新建 Bot → 从链接创建**，预览名称与 Soul，然后确认创建。GitHub Raw 的文件地址仅用于查看配置。

导入后，可以发送这条测试消息：

> 请整理发布说明：新增 CSV 导出，修复登录页在小屏幕上按钮被遮挡的问题。

## 发布安装链接

在 Orca 中打开配置好 Soul 的 Bot，选择 **Share bot**，核对预览里的 Soul 后发布。将生成的分享链接添加到本页。访问者打开链接、预览并确认创建后，Orca 会将 Soul 带入新 Bot。

## newCrm Agents 安装页

[查看静态 HTML 源文件](newcrm-agents.html)。下载后直接用浏览器打开，或把文件部署到静态站点。四个安装按钮通过对应的 Orca 分享地址直接打开桌面端。
