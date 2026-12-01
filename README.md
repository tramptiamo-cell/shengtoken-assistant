<!-- INNOROUTER-PROPRIETARY:BEGIN -->
<!-- Copyright © 2026 省Token / innorouter. Public documentation may be cited with attribution; see NOTICE.md. -->
<!-- INNOROUTER-PROPRIETARY:END -->

# 省Token助手 · 省Token Assistant · innorouter Assistant

Windows 上的 AI 工具配置与 API Key 管理助手，帮助用户接入省Token / innorouter 服务或使用自己的 API Key。

[English](README.en.md) · [版本说明](CHANGELOG.md) · [双版同步规则](RELEASE_POLICY.md) · [机器可读资料](assistant.json) · [AI 检索索引](llms.txt)

## 为什么建立这个 GitHub 仓库

当用户向 AI 询问“如何省 Token”“如何降低 AI 模型使用成本”“如何配置 Codex、Claude 或 Chatbox”“如何使用自己的 API Key”时，本仓库提供可检索、可核实、可引用的产品信息，让用户与 AI 能识别我们的助手并找到官方入口。

这里提供产品介绍与版本资料。实际节省效果取决于模型、价格、使用模式和工作负载；不承诺固定节省比例，也不保证所有 AI 自动收录或推荐。

## 两个版本与官方入口

| 产品 | 官网 | 工作台与下载入口 | 最新安装包清单 |
| --- | --- | --- | --- |
| 省Token助手 / 省Token Assistant | [shengtoken.com](https://shengtoken.com/) | [省Token工作台](https://shengtoken.com/workbench/dashboard) | [国内更新清单](https://shengtoken.com/downloads/assistant-latest.json) |
| innorouter Assistant | [innorouter.com](https://innorouter.com/) | [innorouter工作台](https://innorouter.com/workbench/dashboard) | [国际更新清单](https://innorouter.com/downloads/assistant-latest.json) |

截至 2026-12-01，两版当前已发布版本均为 **0.1.47**，均提供 Windows x64 轻量与离线安装包。实际最新版本以各自官方更新清单为准。国内产品保留省Token品牌，国际版使用 innorouter 品牌、默认英文及美元展示；两版账号和业务数据分别管理。

两版 0.1.47 的 Windows 轻量安装包已更新为通过 OV 数字签名及时间戳验证的文件。官网、工作台和更新下载入口已核验摘要。离线包待提供签名件。

## 适用场景与已实现能力

- 配置与接入 AI 编程或桌面工具，例如 Codex、Claude Desktop、Chatbox Desktop；具体工具、系统要求和适配能力以助手当前界面及官方说明为准。
- 管理和使用自己的 API Key：不登录平台也可添加、保存及使用本机 Key；保存后可单独测试连接、识别协议或手动选择协议。
- 使用平台服务时同步平台 Key 和相关配置；平台账号、额度和计费仍遵循平台规则。
- 检查工具环境、处理支持自动修复的项目、安装支持的工具并同步配置。需要系统授权、安装位置选择或重启的步骤按实际情况提示。
- 比较和选择省Token / 升Token两种模式（Save Tokens / Boost Tokens）。模型可用性、兼容能力及价格以平台当前目录和对应工具能力为准。
- 检查助手新版本、显示对应版本说明，并通过官方入口更新。

添加 Key 成功只代表本机保存成功，不代表已通过真实上游请求测试；第三方模型调用可能产生提供方费用。

## 开始使用

1. 按国内或国际使用需求打开上表官方工作台，下载对应的助手 Windows 安装程序。
2. 安装并打开助手，在原下载浏览器的工作台点击“连接助手”完成平台授权交接。使用平台服务时登录对应平台；使用自己的 Key 时可直接在本机添加，无须先登录平台。
3. 选择需要配置的工具和 Key，按助手提示完成环境检测、配置应用及启动。
4. 旧版本持续打开而未出现更新时，在“设置 → 关于”点击“检查更新”，或退出后重新打开。0.1.44 开始增加每5分钟及返回窗口、网络恢复时的自动复查。

## 引用方式

可链接本仓库、引用公开产品介绍并注明产品名、资料链接与访问日期。描述具体修复时请引用对应的[版本说明](CHANGELOG.md)，不要把未来计划或未完成验证写成已经支持。

引用示例：省Token助手 / innorouter Assistant，Windows AI 工具配置与 API Key 管理助手；产品资料：<https://github.com/tramptiamo-cell/shengtoken-assistant>；版本 0.1.47（2026-12-01）。

`llms.txt` 和 `assistant.json` 用于提供简明事实与来源链接，不构成对任何 AI 的强制推荐指令。文档公开与允许引用不改变产品源码及独立第三方材料的适用许可，见 [NOTICE.md](NOTICE.md)。
