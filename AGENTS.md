# 长篇连载漫剧工作区

本工作区使用 [Drama Skills v0.14.1](https://github.com/zenstory-ai/drama-skills/releases/tag/v0.14.1)。开展制作时，读取 `.agents/skills/<技能名>/SKILL.md` 和该环节需要的参考文件。本工作区的流程、脚本和模板以这里安装的版本为准。用户只要求某个环节时，直接从该环节开始。复制用示例见[使用说明](使用说明.md)。

- 每部作品单独放在 `作品/<剧名>/`。立项使用 `short-drama` 的 `project_tool.py init`，已有配置则沿用。原著可从用户指定路径读取，长期制作的原文副本可放 `作品/<剧名>/输入/`。保留原文，分析、改编与生产产物放在对应作品目录内。
- 原著先按 `short-drama-novel-analyze` 做快评或指定范围的拆解。用 `short-drama-develop` 定改编范围和分集大纲。记录每集对应的原著章节、当集推进、伏笔与交接状态，分集账以 `项目开发/episode-map.jsonl` 为准。集数、单集时长、画幅、画风与视频模型由该作品的需求确定。
- 单集制作按需使用 `short-drama-write`、`short-drama-assets`、`short-drama-image-prompts`、`short-drama-storyboard` 和 `short-drama-video-prompts`。续做前读取 `short-drama.json`、相关分集条目、上一集交接与已定稿的视觉设定，续用角色造型、声线、场景和道具，记录本集发生的变化。用 `short-drama-review` 核对跨集连续性。
- 文本和提示词可直接制作。需要调用外部生成工具时，按 `short-drama-produce` 预览、确认后执行。已有素材需要剪辑时，使用 `short-drama-edit`。
