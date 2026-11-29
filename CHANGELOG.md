<!-- INNOROUTER-PROPRIETARY:BEGIN -->
<!-- Copyright © 2026 省Token / innorouter. Public documentation may be cited with attribution; see NOTICE.md. -->
<!-- INNOROUTER-PROPRIETARY:END -->

# 版本说明 / Release notes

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
