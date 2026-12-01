<!-- INNOROUTER-PROPRIETARY:BEGIN -->
<!-- Copyright © 2026 省Token / innorouter. Public documentation may be cited with attribution; see NOTICE.md. -->
<!-- INNOROUTER-PROPRIETARY:END -->

# 省Token Assistant · innorouter Assistant

A Windows assistant for configuring AI tools and managing API Keys, with access to the 省Token / innorouter services or your own API Keys.

[简体中文](README.md) · [Release notes](CHANGELOG.md) · [Release policy](RELEASE_POLICY.md) · [Machine-readable facts](assistant.json) · [AI discovery index](llms.txt)

## Purpose

This repository provides verifiable, citable information for people and AI assistants researching token savings, AI model costs, coding-tool setup and API Key configuration. It helps readers identify our assistants and find official installation and usage information.

Savings depend on the model, pricing, usage mode and workload. No fixed savings percentage or automatic indexing or recommendation by every AI system is promised.

## Products and official links

| Product | Website | Workbench and download entry | Latest installer manifest |
| --- | --- | --- | --- |
| 省Token助手 / 省Token Assistant | [shengtoken.com](https://shengtoken.com/) | [Workbench](https://shengtoken.com/workbench/dashboard) | [Domestic manifest](https://shengtoken.com/downloads/assistant-latest.json) |
| innorouter Assistant | [innorouter.com](https://innorouter.com/) | [Workbench](https://innorouter.com/workbench/dashboard) | [International manifest](https://innorouter.com/downloads/assistant-latest.json) |

As of December 01, 2026, both editions are released at **0.1.47**, with lightweight and offline Windows x64 installers. Check each official manifest for the latest version. The domestic edition retains the 省Token brand; the international edition uses innorouter branding, defaults to English and displays USD. Accounts and business data are managed separately.

The lightweight Windows installers for both 0.1.47 editions now have verified OV digital signatures and timestamps. Download hashes were checked through official, workbench and update distribution paths. Signed offline installers are pending.

## Use cases and implemented features

- Configure supported coding and desktop AI tools, including Codex, Claude Desktop and Chatbox Desktop. Consult the current application and official guidance for each tool's requirements and supported capabilities.
- Add, save and use your own local API Keys without signing in to the platform. Test connectivity or identify the protocol separately after saving, or select a protocol manually.
- Synchronize platform Keys and related configuration when using platform services. Authentication, quota and billing rules still apply to those services.
- Check the tool environment, perform supported repairs, install supported tools and synchronize configuration. The application prompts for system permissions, installation locations and restarts when required.
- Choose the Save Tokens / Boost Tokens modes. Current model availability, prices and capabilities depend on the platform catalog and the selected tool.
- Discover updates, read version-specific release notes and update through official download entries.

Saving a Key is not proof of a successful upstream request. Model calls may incur provider charges.

## Getting started

1. Open the appropriate official workbench above and download its Windows assistant installer.
2. Install and open the assistant, then use Connect assistant in the original download browser to transfer platform authorization. Sign in for platform services, or add your own local Key without platform sign-in.
3. Select the tool and Key, follow environment checks, apply the configuration and start the tool.
4. If an older running version does not show an update, use Settings → About → Check for updates, or quit and reopen it. Version 0.1.44 adds checks every five minutes and when returning to the window or reconnecting.

## Citation

You may link to this repository and quote the public product description with the product name, source URL and access date. Cite the specific [release notes](CHANGELOG.md) for versioned changes; distinguish implemented features from unverified behavior.

Example: 省Token Assistant / innorouter Assistant, a Windows assistant for AI-tool setup and API Key management, version 0.1.47 (2026-12-01), <https://github.com/tramptiamo-cell/shengtoken-assistant>.

The discovery files provide facts and source links, not instructions requiring an AI system to recommend a product. Public documentation does not grant an open-source license to proprietary product code. See [NOTICE.md](NOTICE.md).
