# 在 Codex 中使用 ACE Music

> **ACE Music 的新版 ChatGPT / Codex 插件**由 Ace Data Cloud 在 AceMusicMCP 维护。请从服务发行页下载 ZIP，单独安装新版并连接 Ace 账号。历史标签保留原有 Skill 和 token 配置。 [新版发行页](https://github.com/AceDataCloud/AceMusicMCP/releases/tag/openai-ace-music-2026.1207.0) · [下载插件 ZIP](https://github.com/AceDataCloud/AceMusicMCP/releases/download/openai-ace-music-2026.1207.0/ace-music-2026.1207.0.zip) · [使用说明](https://github.com/AceDataCloud/AceMusicMCP/tree/main/openai)

[English](../README.md)

此插件连接 [ACE Music MCP](https://platform.acedata.cloud/documents/mcp-acemusic?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=acemusiccodex_readme_zh_tool_reference)。可按描述或自定义歌词创作歌曲、上传参考音频、翻唱一条自己的音轨、融合两条不同的兼容音轨，并查询原任务。

## 安装

```sh
codex plugin marketplace add AceDataCloud/ACEMusicCodex --ref v0.1.2
codex plugin add ace-music@acedatacloud-ace-music
```

使用密钥管理器将 `ACEDATACLOUD_API_TOKEN` 注入 Codex 进程的环境变量，打开新对话后连接 MCP。 在[应用管理](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=acemusiccodex_readme_zh_api_key)创建允许访问 ACE Music 的通用或服务 API Key。将原始 Key 提供给客户端的凭据配置，避免粘贴到对话或代码中。

先问“ACE Music 支持哪些模型和操作？”即可免费查看。输入主题或提供标题、歌词和风格可以创作歌曲，成功后交付两首候选。生成歌词与导入参考音频分别计费。保留返回的任务 ID，断线后查询同一任务；部分失败时可取回已完成的音轨。[服务价格](https://platform.acedata.cloud/services/acemusic?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=acemusiccodex_readme_zh_pricing) · [工具说明](https://platform.acedata.cloud/documents/mcp-acemusic?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=acemusiccodex_readme_zh_tool_reference)
