# Sound Party Companion-AI/Agent download

这个仓库帮助第一次使用 GitHub 的 Windows 11 x64 用户，通过 **AI 对话提示词**或 **Agent Skill** 获取 Sound Party Companion 安装包。主项目提供完整安装包、同版 SHA‑256 校验文件和使用说明。[主项目最新正式版](https://github.com/fang-123559/SoundPartyCompanion/releases/latest)

也可下载 `v0.1.5` 社媒分发版 ZIP。完整解压后，打开《更新与使用说明》，并用 GitHub 的同版校验文件核对安装包。[GitHub ZIP](https://github.com/fang-123559/SoundPartyCompanion/releases/download/v0.1.5/SoundPartyCompanion-0.1.5-Windows-x64.zip) · [v0.1.5 SHA‑256 校验文件](https://github.com/fang-123559/SoundPartyCompanion/releases/download/v0.1.5/SoundPartyCompanion-Setup-0.1.5-win-x64.exe.sha256)

- **AI 助手提示词**：复制[提示词全文](./download-with-ai.txt)，发送给豆包或其他 AI 聊天助手，请它提供安装包直链并逐步指导下载。
- **Agent Skill**：将 [Skill ZIP](https://github.com/fang-123559/Sound-Party-Companion-AI-Agent-download/releases/latest/download/download-sound-party-companion.zip) 导入支持导入 Skill 的 Agent。具备本机下载权限的 Agent 可以代下载并校验文件，也可以提供链接和手动操作步骤。

**怎么选** · 普通 AI 聊天工具可以提供指定版本的直链和步骤。支持导入 Skill 且有本机下载权限的 Agent 还可以代下载并校验 SHA256。

下面用已实测的豆包对话和豆包工作演示这两种用法。

## 豆包对话

打开[豆包提示词](./download-with-ai.txt)，复制全文并发给豆包。可指定 `v0.1.5` 或要求获取最新正式版。按它给出的链接和步骤在 Windows 电脑上下载。

![P3：豆包对话返回安装包和 SHA256 校验文件的 GitHub 下载链接](./assets/doubao-chat.png)

## 豆包工作

1. 下载 [Skill ZIP](https://github.com/fang-123559/Sound-Party-Companion-AI-Agent-download/releases/latest/download/download-sound-party-companion.zip)，把 ZIP 原文件上传到豆包工作。
2. 随附件发送下面这句话。

> 请从我上传的 ZIP 中导入并安装到项目级，同时启用 download-sound-party-companion 技能，帮我从 GitHub 下载 Sound Party Companion 最新正式版的 Windows 11 x64 安装包，核对 SHA256，并一步步指导我安装。

可以直接查看 [SKILL.md](./download-sound-party-companion/SKILL.md)。

![P1：豆包工作下载 v0.1.1 安装包并核对 SHA256，校验结果一致](./assets/doubao-work-checksum.png)

![P2：Windows 资源管理器显示已下载的安装包和校验文件](./assets/doubao-work-files.png)

## 首次启用均衡器

`v0.1.5` 完整安装包自带 Equalizer APO。连接小米音箱并选为立体声输出后，在组件中点「启用均衡器」。需要设置时授权一次，组件就会自动安装或复用 APO 并绑定音箱。[v0.1.5 使用说明](https://github.com/fang-123559/SoundPartyCompanion/blob/v0.1.5/docs/release-0.1.5.md)

## v0.1.1 历史下载验证

- ✅ **豆包对话（P3）**：发送提示词后，豆包给出了 `v0.1.1` 的 Windows x64 安装包和 SHA256 校验文件的 GitHub 直链。
- ✅ **豆包工作（P1–P2）**：导入 Skill 后，在 Windows 11 x64 上下载了 `v0.1.1` 安装包（56,202,850 字节）和校验文件。实测 SHA256 与项目发布值一致，资源管理器中也能看到下载的文件。

本次反馈验证到下载与 SHA256 校验，安装和启动结果待确认。

原项目与安装包发布页见 [Sound Party Companion](https://github.com/fang-123559/SoundPartyCompanion) 和 [最新正式版](https://github.com/fang-123559/SoundPartyCompanion/releases/latest)。
