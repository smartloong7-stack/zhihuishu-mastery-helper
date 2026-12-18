# 智慧树掌握度助手 · v2.5.7.3

Windows Edge 用户的安装包。这个版本保留了「平台记录的最高掌握度大于 90% 即视为完成」的规则，并修复了切换到下一个知识点后卡住的问题。适用于知到的 AI 智慧课程知识点练习。

**[下载完整安装包](./zhihuishu-mastery-v2.5.7.3.zip?raw=true)**

解压后双击「先打开这里.html」。文件夹里有脚本、用于 Tampermonkey 的导入包和安装指南。模型在云端运行，使用自己已有的 DeepSeek API Key 即可。

## 复制给电脑上的 AI 助手

把下面整段发给能操作文件和浏览器的 AI 助手。

> 请在我的 Windows 电脑上，用 Microsoft Edge 安装 https://github.com/smartloong7-stack/zhihuishu-mastery-helper 的智慧树掌握度助手 v2.5.7.3。从仓库下载 `zhihuishu-mastery-v2.5.7.3.zip`，按照本页的 SHA-256 校验，再全部解压并打开「先打开这里.html」。从 Edge 官方商店安装 Tampermonkey，按需引导我授权运行用户脚本，然后导入「油猴导入包.zip」。遇到浏览器要求本人确认时，把页面停在确认位置并告诉我该点什么。安装后检查油猴中「智慧树 · 掌握度助手」的版本和启用状态，告诉我在哪里在本机填写自己的 DeepSeek API Key，最后停在安装验证。

## 手动安装

1. 在 [Edge 官方商店](https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd?hl=zh-CN) 安装 Tampermonkey。打开 `edge://extensions`，进入 Tampermonkey 的「详细信息」，按浏览器提示开启「允许运行用户脚本」。
2. 解压完整安装包。在 Tampermonkey 的「管理面板 → 实用工具 → Zip」选择「油猴导入包.zip」并确认导入。
3. 登录知到并打开一门 AI 智慧课程，在「掌握度助手 → API 与重试设置」选择「DeepSeek 官方」，填入自己的 Key。模型名为 `deepseek-flash`。保存后点「测试 API 连接」。

## 文件校验

| 文件 | SHA-256 |
| --- | --- |
| `zhihuishu-mastery-v2.5.7.3.zip` | `a5dff330b82571cc3f3adbff6a939ad492273e677bec0cee507d6d3313d4866e` |
| `zhihuishu-mastery-90-fix-next.user.js` | `235eda1a10826791f149a038f9667895bed162ff76cf0f9a7188f6ed27429927` |

Windows PowerShell 可用 `Get-FileHash -Algorithm SHA256 -LiteralPath .\zhihuishu-mastery-v2.5.7.3.zip` 查看校验值。

本仓库是原有 v2.5.7.3 的分享副本。按 [MIT 许可证](./LICENSE) 发布。原始项目和作者信息见 [17hwliao/zhihuishu](https://github.com/17hwliao/zhihuishu)。
