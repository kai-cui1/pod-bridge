# pod-bridge 项目规范

## 项目定位

pod-bridge 是面向个人的高频播客内容生产工作站，将国外优质播客内容通过自动化管线搬运、翻译、配音后分发到国内平台（首批：小宇宙）。

## 目录结构

```
pod-bridge/
├── code/                         # 前后端代码
│   ├── backend/                  # Python 后端（管线引擎 + API）
│   │   ├── pipeline/             # 管线核心：Stage抽象、状态机、编排引擎
│   │   ├── stages/               # 各管线步骤实现（download/asr/translate/summarize/transcript/tts/distribute）
│   │   ├── self_check/           # AI自查模块（规则引擎 + LLM自查）
│   │   ├── models/               # 数据模型定义（SQLAlchemy / Pydantic）
│   │   ├── api/                  # Web API（供前端调用）
│   │   ├── services/             # 业务逻辑层
│   │   ├── config/               # 配置管理（pipeline.yaml、llm_config.yaml等）
│   │   └── main.py               # 入口
│   │
│   └── frontend/                 # Next.js 前端（Phase 2 Web控制台）
│       ├── src/
│       │   ├── app/              # Next.js App Router 页面
│       │   ├── components/       # UI组件
│       │   └── lib/              # 前端工具库
│       └── package.json
│
├── data/                         # 管线运行时数据与文件（不入版本控制）
│   ├── channels/                 # 频道相关文件
│   │   └── {channel_id}/
│   │       └── cover.jpg
│   ├── episodes/                 # 单集相关文件
│   │   └── {episode_id}/
│   │       ├── original_audio.*  # 原始音频
│   │       ├── cover.jpg         # 单集封面
│   │       ├── asr_output.json   # ASR转写结果（含说话人标注）
│   │       ├── translation.json  # 翻译结果
│   │       ├── summary.md        # AI摘要
│   │       ├── transcript.md     # 中文文字稿
│   │       └── tts_output.mp3    # TTS中文配音
│   ├── persons/                  # 说话人相关文件
│   │   └── {person_id}/
│   │       └── avatar.jpg
│   ├── voices/                   # 音色相关文件
│   │   └── {voice_id}/
│   │       └── sample.mp3
│   └── db/
│       └── podbridge.db          # SQLite数据库
│
├── docs/                         # 所有文档
│   ├── 00-design-idea/           # 设计构想、发心、定位讨论
│   ├── 01-domain-model/          # 领域模型、实体关系、核心概念
│   ├── 02-workflow/              # 管线流程、状态机、业务规则
│   ├── 03-system-prd/            # 产品需求文档
│   └── 04-tech-design-docs/      # 技术设计文档（数据模型、API设计、架构图等）
│
├── config/                       # 管线配置文件（入版本控制，作为默认配置模板）
│   ├── pipeline.yaml             # 管线编排配置（步骤、自查规则、流转模式）
│   └── llm_config.yaml           # LLM模型配置（翻译/摘要/自查各用什么模型）
│
├── tests/                        # 测试代码
│   ├── unit/
│   ├── integration/
│   └── fixtures/
│
├── agent.md                      # 本文件：项目规范
└── .gitignore
```

## 目录规范要点

### code/
- 所有前后端源代码放在此目录下
- `code/backend/` 为 Python 后端，管线引擎和 API 的核心实现
- `code/frontend/` 为 Next.js 前端，Phase 2 开始建设
- 后端模块按职责划分：pipeline（引擎）、stages（步骤实现）、self_check（自查）、models（数据）、api（接口）、services（业务）、config（配置）

### data/
- **不入版本控制**（.gitignore 中排除 data/）
- 管线运行产生的所有动态数据和文件存放于此
- 以实体ID为子目录，每个实体的产物文件统一管理
- SQLite数据库文件放在 `data/db/` 下
- 运行时配置覆盖（用户修改后的 pipeline.yaml 等）也放在 data/ 下

### docs/
- 所有项目文档按编号分类存放
- 编号规则：00=构想、01=领域、02=流程、03=PRD、04=技术设计
- 技术设计文档是开发的主要参考依据

## 技术栈

| 层面 | 技术选型 |
|------|---------|
| 后端语言 | Python |
| 前端框架 | Next.js（Phase 2） |
| 数据库 | SQLite |
| 管线编排 | Python 自研轻量状态机 |
| 音频下载 | yt-dlp |
| ASR转写 | Faster-Whisper + pyannote-audio |
| 翻译/摘要/自查 | 可配置多模型LLM（OpenAI / Claude 等） |
| TTS配音 | CosyVoice（多音色，一人一音色） |
| 分发平台 | 小宇宙（首批） |

## 开发规范

- 后端代码遵循 PEP 8 风格
- 使用 `uv` 管理 Python 依赖
- 提交信息使用中文，格式：`[模块] 简述`
- 配置文件使用 YAML 格式
- 数据模型变更需同步更新 `docs/04-tech-design-docs/data-model.md`

## Roadmap

| Phase | 目标 |
|-------|------|
| Phase 0 | 骨架搭建，跑通 ASR→翻译→TTS 最简管线 |
| Phase 1 | 最小可用管线（URL输入→全管线→CLI审查） |
| Phase 2 | Web控制台 + 小宇宙分发 |
| Phase 3 | 自动化运营 + 内容智能（实体沉淀、热度反馈闭环） |
| Phase 4 | 扩展与开放（视频、多平台、MCP Server、多用户） |
