<!-- INNOROUTER-PROPRIETARY:BEGIN -->
<!-- Copyright © 2026 省Token / innorouter. Public documentation may be cited with attribution; see NOTICE.md. -->
<!-- INNOROUTER-PROPRIETARY:END -->

# 版本说明 / Release notes

## 0.1.47 OV 签名安装包更新 / OV-signed installer update — 2026-12-01

双版 Windows 轻量安装包已发布签名件，产品版本号为 0.1.47。
OV-signed lightweight Windows installers are published for both editions at product version 0.1.47.

| 产品 / Product | 北京时间 / Asia/Shanghai | SHA-256 |
| --- | --- | --- |
| 省Token助手 | 2026-12-01 19:16:52 | `02fcfceddb535eadea483d7729ef37d3161f0204f03f9e9daf2ae8284055653b` |
| innorouter Assistant | 2026-12-01 19:15:41 | `8da6307064606e647e383800c8841555071d0c8bb569943a1ad274e929f58c31` |

两份 Windows Authenticode 签名与时间戳验证通过，签名件的程序内容与此前发布的 0.1.47 一致。双域公开下载正文、工作台挂载包与更新清单摘要一致。国际版账号完整下载、分段预缓存、缓存授权与旧摘要失效验证通过。国内版账号授权下载待复验。
Both Windows Authenticode signatures and timestamps were verified. Executable contents match the previously released 0.1.47 installers. Public downloads on both domains, workbench-mounted files and update manifests have matching hashes. International authenticated downloads, range prefetch, cached authorization and stale-hash rejection passed. Domestic authenticated download verification remains pending.

两版离线包待提供签名件。本轮未收到 VirusTotal 或 MetaDefender 扫描报告。
Signed offline installers for both editions are pending. VirusTotal or MetaDefender scan reports were not supplied with this update.


## 0.1.47 — 2026-12-01

省Token助手与 innorouter Assistant 已同步发布 Windows x64 轻量及离线双包。
Both assistants have released lightweight and offline Windows x64 installers.

| 产品 / Product | 北京时间 / Asia/Shanghai | 状态 / Status |
| --- | --- | --- |
| 省Token助手 | 2026-12-01 01:23:49 | 双包上线 / Both installers live |
| innorouter Assistant | 2026-12-01 02:00:39 | 双包上线 / Both installers live |

### 中文

- **省Token助手** — 修复下载授权向安装包追加票据导致数字签名失效的问题。授权凭据保存在原浏览器，通过限时、限定站点的本机连接交给助手。下载后在工作台点击连接助手，安装程序保持原始字节。兼容旧版授权安装包。首次使用的 Codex 页面默认选择 GPT，已有有效选择继续保留。修复英文工具类型标签及 Windows 文件版本信息。正式 OV 签名及第三方扫描结果以实际送签文件为准。
- **innorouter Assistant** — 修复下载授权向安装包追加票据导致数字签名失效的问题。授权凭据保存在原浏览器，通过限时、限定站点的本机连接交给助手。下载后在工作台点击连接助手，安装程序保持原始字节。兼容旧版授权安装包。首次使用的 Codex 页面默认选择 GPT，已有有效选择继续保留。修复英文工具类型标签及 Windows 文件版本信息。正式 OV 签名及第三方扫描结果以实际送签文件为准。

### English

- **省Token助手** — Fixes download authorization appending a receipt to the installer and invalidating its digital signature. Authorization remains in the original browser and is handed to the assistant through an expiring, origin-bound local connection. After downloading, use Connect assistant in the workbench. Installer bytes remain intact. Legacy authorized installers remain supported. First use of the Codex page defaults to GPT while valid saved choices are retained. Fixes English tool-type labels and Windows file version metadata. OV signing and third-party scan results depend on the files submitted for signing.
- **innorouter Assistant** — Fixes download authorization appending a receipt to the installer and invalidating its digital signature. Authorization remains in the original browser and is handed to the assistant through an expiring, origin-bound local connection. After downloading, use Connect assistant in the workbench. Installer bytes remain intact. Legacy authorized installers remain supported. First use of the Codex page defaults to GPT while valid saved choices are retained. Fixes English tool-type labels and Windows file version metadata. OV signing and third-party scan results depend on the files submitted for signing.

### 验证 / Verification

双版构建与安装包资源摘要已核对。公开下载正文及工作台挂载包与发布清单一致，运行服务及下载网关 BBR 已复验。
Builds and installer resource hashes were checked for both editions. Public download bodies and workbench-mounted installers match the release manifests. Running services and download-gateway BBR were checked.

### 验证范围 / Verification scope

正式 OV 签名、VirusTotal 或 MetaDefender 扫描由送签流程继续完成。本轮未执行真实上游付费生成。
Production OV signing and VirusTotal or MetaDefender scans remain pending. This release did not perform real paid upstream generation.

完整浏览器到已安装助手的图形界面授权流程尚待实机复验。
The complete browser-to-installed-assistant GUI authorization workflow still requires verification on a test computer.
- 省Token助手 账号授权下载 / authenticated download — 待验 / not verified.
- innorouter Assistant 账号授权下载 / authenticated download — 通过 / passed.

### 安装包摘要 / Installer SHA-256

| 产品 / Product | 包 / Package | SHA-256 |
| --- | --- | --- |
| 省Token助手 | Lightweight | `f5a75b87f2ae3cf95615d39934ba3f3d845fa809bb1e215e144f0fc0df83c4f7` |
| 省Token助手 | Offline | `e426b951d4a236737d01da72f3ca57c0319f5c939081c4c822ecffa5fda8e068` |
| innorouter Assistant | Lightweight | `bd732a959f3b8e04e44903973aaf08234b35de1462f121a8d38e65754a1a41ef` |
| innorouter Assistant | Offline | `c62b12c7f4620d59e2b979f2d4a0f5a4ddbe0f14d2bc57bac01bb508f243e1ac` |

## 0.1.46 — 2026-11-30

已发布版本的补充记录 / Documentation for the previously released version.

### 省Token助手

修复 Codex 打开过程缺少反馈和窗口未前置却报告成功的问题。打开时显示准备、初始化及窗口切换状态，复用仍在运行的助手独立实例；初始化、窗口切换或状态查询超时会明确提示并允许重试。已安装 Codex 不再先等待 Node.js/Git Bash 安装。保留账号、Key、安装位置和有效设置。Codex 自身首次初始化仍可能较慢；Windows 拒绝窗口前置时可从任务栏打开。账号同步和路由准备超过 15 秒时提示重试，工具排序保持不变。

Fixes missing feedback while opening Codex and success being reported before its window reaches the foreground. Open shows preparation, initialization and window activation, reuses the running assistant-owned instance, and reports initialization, activation or status timeouts with a retry option. An installed Codex no longer waits for Node.js/Git Bash installation first. Accounts, Keys, installation locations and valid settings are retained. Codex itself may still initialize slowly on first use; open it from the taskbar if Windows declines foreground activation. Account sync and route preparation report a retry message after 15 seconds. Tool order is unchanged.

### innorouter Assistant

修复 Codex 打开过程缺少反馈和窗口未前置却报告成功的问题。打开时显示准备、初始化及窗口切换状态，复用仍在运行的助手独立实例；初始化、窗口切换或状态查询超时会明确提示并允许重试。已安装 Codex 不再先等待 Node.js/Git Bash 安装。保留账号、Key、安装位置和有效设置。Codex 自身首次初始化仍可能较慢；Windows 拒绝窗口前置时可从任务栏打开。工具列表中 WorkBuddy、DeepSeek Harness 依次移到 OpenClaw 后面，Codex 保留在列表前部。

Fixes missing feedback while opening Codex and success being reported before its window reaches the foreground. Open shows preparation, initialization and window activation, reuses the running assistant-owned instance, and reports initialization, activation or status timeouts with a retry option. An installed Codex no longer waits for Node.js/Git Bash installation first. Accounts, Keys, installation locations and valid settings are retained. Codex itself may still initialize slowly on first use; open it from the taskbar if Windows declines foreground activation. WorkBuddy and DeepSeek Harness now follow OpenClaw, in that order. Codex stays near the top of the list.

## 0.1.45 — 2026-11-30

已发布版本的补充记录 / Documentation for the previously released version.

### 省Token助手

自有 Key 直接添加到当前工具、当前模式的“正在应用的配置”。默认协议按工具选择，修复 WorkBuddy 等工具把未指定协议的 Key 判为不适用。旧 Key 沿用已保存的位置和手选协议。已保存为 Responses 协议的 Key 在 WorkBuddy 中仍可能被判为不适用。添加可离线完成，启动时仍需上游提供相应接口及模型。

New local Keys go directly into the applied configuration for the current tool and mode. Default protocol selection now follows the tool, fixing false incompatibility reports for Keys without a specified protocol in WorkBuddy and other tools. Existing placements and explicit protocols are preserved. Keys already saved with the Responses protocol may still be reported as incompatible in WorkBuddy. Adding works offline. Starting a tool requires a compatible upstream endpoint and model.

### innorouter Assistant

自有 Key 直接添加到当前工具、当前模式的“正在应用的配置”。默认协议按工具选择，修复 WorkBuddy 等工具把未指定协议的 Key 判为不适用。旧 Key 沿用已保存的位置和手选协议。已保存为 Responses 协议的 Key 在 WorkBuddy 中仍可能被判为不适用。添加可离线完成，启动时仍需上游提供相应接口及模型。

New local Keys go directly into the applied configuration for the current tool and mode. Default protocol selection now follows the tool, fixing false incompatibility reports for Keys without a specified protocol in WorkBuddy and other tools. Existing placements and explicit protocols are preserved. Keys already saved with the Responses protocol may still be reported as incompatible in WorkBuddy. Adding works offline. Starting a tool requires a compatible upstream endpoint and model.


## 0.1.44 — 2026-11-30

省Token助手与 innorouter Assistant 已同步发布 Windows x64 轻量及离线双包。

Both assistants have released lightweight and offline Windows x64 installers at version 0.1.44.

| 产品 / Product | 发布时间 / Released (Asia/Shanghai) | 状态 / Status |
| --- | --- | --- |
| 省Token助手 / 省Token Assistant | 2026-11-30 01:33:03 | 双包已上线 / Both installers live |
| innorouter Assistant | 2026-11-30 01:32:22 | 双包已上线 / Both installers live |

### 中文

- 修复助手持续打开时不能发现后来发布的新版本：每5分钟检查，返回窗口及网络恢复时复查；合并并发检查，临时网络失败保留已发现更新。
- 关于页读取与实际安装版本精确对应的双语说明，新版本提示读取对应的新版本说明，避免把旧描述标成当前版本。
- 继承0.1.43自有Key直接添加修复：未登录可本机保存，测试连接和协议识别在保存后独立进行。
- 继承0.1.42未登录提示及同步抖动修复：使用本机Key不要求平台登录，减少同步造成的无效界面刷新。

验证：国内52项、国际55项定向回归、两版类型与构建、安装包资源摘要通过；双站公开下载及更新入口、双包正文摘要和本机升级后的对应版本说明已核验。国内旧0.1.43手动检查已发现0.1.44，展开与收起侧栏更新图标通过。

验证边界：本轮国内账号授权下载尚未复验，国际账号授权下载已通过；没有执行真实上游付费生成请求。其他测试电脑的实际安装与运行状态需在对应电脑核实。旧版本不会自动获得新增检查逻辑，需先手动检查更新或重开助手并升级。

### English

- Fixed update discovery while the assistant remains open. Checks run every five minutes, on returning to the window and after reconnecting. Concurrent checks are coalesced and temporary network errors retain known updates.
- The About page now reads bilingual notes for the exact installed version, while available-update notes describe that update's version.
- Includes the 0.1.43 local-Key addition fix: save without platform sign-in, then test connectivity or identify the protocol separately.
- Includes the 0.1.42 login-notice and sync-flicker fixes: local Keys do not require platform sign-in, and synchronization avoids unnecessary UI refreshes.

Verification: 52 domestic and 55 international targeted checks, type checks, builds and installer-resource hashes passed. Public update/download entries, both installer bodies and installed-version notes after local upgrades were verified. The domestic 0.1.43 application detected 0.1.44 through a manual check; update icons were verified with the sidebar expanded and collapsed.

Limits: domestic authenticated downloads were not reverified in this release; international authenticated downloads passed. No real paid upstream generation requests were made. Installation and runtime behavior on other test computers require checks on those computers. Older versions must first check manually or restart and upgrade to receive the new checking logic.

### 官方安装包摘要 / Official installer hashes (SHA-256)

| 产品 / Product | 安装包 / Installer | SHA-256 |
| --- | --- | --- |
| 省Token | Lightweight | `f219a4d8a5fcde71ad86242bb48a560f02f6464b91a17d81dcf59ec5c2fdc44e` |
| 省Token | Offline | `7c1e1afe30139944237599f684c395c09d93c7f37bae447c5d3a8366a67a5a1e` |
| innorouter | Lightweight | `ee966b81b1147f06e3cb6280ec6e8d708c3d3b321fa71b57c9ec3febac3e1835` |
| innorouter | Offline | `0ae5c80734ae5a4d92ada3a87fc4a74f5a8682ffb96c4397d2d1647a213f92fe` |

摘要对应公开安装包正文。账号授权下载可能附加授权数据，完整文件摘要可能不同。Hashes describe the public installer bodies; authenticated downloads may append authorization data and have different whole-file hashes.

官方最新清单 / Official latest manifests: [省Token](https://shengtoken.com/downloads/assistant-latest.json) · [innorouter](https://innorouter.com/downloads/assistant-latest.json).
