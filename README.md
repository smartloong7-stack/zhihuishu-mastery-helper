# 安装智慧树掌握度助手 v2.5.7.3

适用于 **Windows + Microsoft Edge**。有电脑操作权限的 AI 助手可以按下面步骤安装油猴和脚本，并检查安装结果。Edge 或助手需要本人确认时，请停在该提示并说明应点哪里。

**[下载 v2.5.7.3 完整安装包](https://github.com/smartloong7-stack/zhihuishu-mastery-helper/releases/download/v2.5.7.3/zhihuishu-mastery-v2.5.7.3.zip)** · [版本发布页](https://github.com/smartloong7-stack/zhihuishu-mastery-helper/releases/tag/v2.5.7.3)

## 安装步骤

1. **下载安装包。** 使用上面的固定版本 ZIP，按下方 SHA-256 核对后全部解压。打开解压目录里的「先打开这里.html」，后续优先使用该目录中的文件。
2. **装好油猴。** 检查 Edge 里是否已有 Tampermonkey（油猴）。如果没有，从 [Edge 官方商店](https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd?hl=zh-CN) 安装。打开 `edge://extensions`，在 Tampermonkey 的「详细信息」中检查「允许运行用户脚本」，按浏览器提示完成授权。
3. **导入脚本。** 打开「Tampermonkey → 管理面板 → 实用工具」，在「Zip」区域选择解压目录中的 **「油猴导入包.zip」** 并确认导入。
4. **核验安装。** 在油猴的「已安装脚本」里确认 **智慧树 · 掌握度助手** 的版本为 **2.5.7.3**，开关已启用。报告这个结果，并指明用户可在知到 AI 智慧课程页的「掌握度助手 → API 与重试设置」自行填写已有的 DeepSeek API Key。安装任务到此结束。

如果电脑 AI 只有聊天功能，可以在 Edge 中按同样的步骤手动安装。模型在云端运行。已有 DeepSeek Key 的用户可选「DeepSeek 官方」，模型填 `deepseek-flash`，保存后点「测试 API 连接」。

## 文件校验

| 文件 | SHA-256 |
| --- | --- |
| `zhihuishu-mastery-v2.5.7.3.zip` | `a5dff330b82571cc3f3adbff6a939ad492273e677bec0cee507d6d3313d4866e` |
| `zhihuishu-mastery-90-fix-next.user.js` | `235eda1a10826791f149a038f9667895bed162ff76cf0f9a7188f6ed27429927` |

在 ZIP 所在目录运行 `Get-FileHash -Algorithm SHA256 -LiteralPath .\zhihuishu-mastery-v2.5.7.3.zip` 可查看校验值。

本仓库是原有 v2.5.7.3 的分享副本，保留「平台记录的最高掌握度大于 90% 即视为完成」的规则和切换下一个知识点的修复。按 [MIT 许可证](./LICENSE) 发布。上游项目见 [17hwliao/zhihuishu](https://github.com/17hwliao/zhihuishu)。
