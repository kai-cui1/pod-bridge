# pod-bridge 数据模型设计

> 版本：v1.0 | 日期：2026-06-19

## 1. 概述

本文档定义 pod-bridge 系统的核心数据模型，包括实体定义、字段规范、实体关系、状态机设计。
存储引擎：SQLite（Phase 0-2），文件存储使用本地 `data/` 目录。

---

## 2. 实体关系总览

```
┌──────────┐ 1:N ┌──────────┐ N:M ┌──────────┐
│ Channel  │────→│ Episode  │←───→│  Topic   │
│ 播客频道  │     │  单集     │     │  话题     │
└──────────┘     └────┬─────┘     └──────────┘
                      │
                      │ 1:N
                      ▼
                ┌──────────┐
                │PipelineJob│
                │ 管线任务   │
                └────┬─────┘
                     │ 1:N
                     ▼
               ┌───────────┐
               │PipelineStep│
               │ 管线步骤    │
               └───────────┘

┌──────────┐ N:M ┌──────────┐
│  Person  │←───→│  Voice   │
│ 真实说话人 │     │ AI音色    │
└──────────┘     └──────────┘
      │               │
      └──────┬────────┘
             │ 映射关系
             ▼
      ┌──────────────┐
      │PersonVoiceMap │
      │说话人音色映射  │
      └──────────────┘

┌──────────┐ 1:N ┌──────────────┐
│ Episode  │────→│ Distribution │
│          │     │  分发记录      │
└──────────┘     └──────────────┘
```

---

## 3. 实体详细定义

### 3.1 Channel（播客频道）

代表一个播客频道/节目，是内容监控和抓取的源头。

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | TEXT (UUID) | Y | 主键 |
| name | TEXT | Y | 频道名称（原文） |
| name_cn | TEXT | N | 中文名称（翻译后） |
| rss_url | TEXT | N | RSS订阅地址 |
| platform | TEXT | Y | 来源平台（youtube, apple_podcasts, spotify等） |
| channel_url | TEXT | Y | 频道主页URL |
| description | TEXT | N | 频道描述（原文） |
| description_cn | TEXT | N | 频道描述（中文） |
| cover_image_path | TEXT | N | 封面图本地路径 |
| language | TEXT | Y | 主要语言（en, ja等） |
| category | TEXT | N | 内容分类（tech, business, health等） |
| tags | TEXT (JSON array) | N | 标签列表 |
| is_active | BOOLEAN | Y | 是否活跃监控中，默认true |
| monitor_enabled | BOOLEAN | Y | 是否开启自动监控，默认false |
| last_checked_at | DATETIME | N | 最后一次检查更新的时间 |
| total_episodes | INTEGER | N | 已知总集数 |
| heat_score | REAL | N | 热度评分（0-100），Phase 3使用 |
| created_at | DATETIME | Y | 创建时间 |
| updated_at | DATETIME | Y | 更新时间 |

**业务规则**：
- `rss_url` 和 `channel_url` 至少有一个不为空
- `heat_score` 初始为null，Phase 3接入反馈数据后才有值
- 当 `is_active=false` 时，监控任务跳过此频道

---

### 3.2 Episode（单集）

代表一个播客单集，是管线处理的最小单元。

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | TEXT (UUID) | Y | 主键 |
| channel_id | TEXT (FK) | N | 所属频道（可为空，用户手动提交时可能无频道） |
| title | TEXT | Y | 单集标题（原文） |
| title_cn | TEXT | N | 中文标题 |
| episode_url | TEXT | Y | 单集页面URL |
| audio_url | TEXT | N | 音频文件原始URL |
| audio_local_path | TEXT | N | 下载后的本地音频文件路径 |
| duration_seconds | INTEGER | N | 音频时长（秒） |
| publish_date | DATE | N | 发布日期 |
| description | TEXT | N | 单集描述（原文） |
| description_cn | TEXT | N | 单集描述（中文） |
| cover_image_path | TEXT | N | 单集封面图本地路径 |
| language | TEXT | Y | 主要语言，默认en |
| tags | TEXT (JSON array) | N | 标签列表 |
| speakers | TEXT (JSON array) | N | 出场说话人ID列表 |
| heat_score | REAL | N | 热度评分，Phase 3使用 |
| status | TEXT | Y | 素材状态（见状态机） |
| source_type | TEXT | Y | 来源类型：monitor（监控抓取）/ manual（手动提交） |
| created_at | DATETIME | Y | 创建时间 |
| updated_at | DATETIME | Y | 更新时间 |

**Episode 状态机**：

```
discovered ──→ downloaded ──→ processing ──→ processed ──→ distributed
     │              │              │             │
     │              │              │             └──→ failed
     │              │              └──→ failed
     │              └──→ failed
     └──→ skipped（用户决定不处理）
```

| 状态 | 说明 |
|------|------|
| discovered | 已发现，尚未下载素材 |
| downloaded | 音频已下载到本地 |
| processing | 管线正在处理中 |
| processed | 管线处理完成，待分发 |
| distributed | 已分发到国内平台 |
| failed | 处理失败（含失败原因记录） |
| skipped | 用户主动跳过 |

**业务规则**：
- `channel_id` 为空表示用户手动提交的单集（无频道关联）
- `speakers` 在ASR阶段完成后由系统自动填充
- `status=processing` 时，关联的 PipelineJob 必须存在且处于活跃状态

---

### 3.3 Person（真实说话人）

从播客内容中识别出的真实人物。

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | TEXT (UUID) | Y | 主键 |
| name | TEXT | Y | 人物姓名（原文） |
| name_cn | TEXT | N | 中文姓名 |
| description | TEXT | N | 人物简介 |
| avatar_path | TEXT | N | 头像本地路径 |
| category | TEXT | N | 人物类别（host/presenter, guest, recurring等） |
| expertise | TEXT (JSON array) | N | 专业领域标签 |
| appearance_count | INTEGER | N | 出场次数（自动统计） |
| channel_ids | TEXT (JSON array) | N | 常驻频道ID列表 |
| heat_score | REAL | N | 热度评分，Phase 3使用 |
| created_at | DATETIME | Y | 创建时间 |
| updated_at | DATETIME | Y | 更新时间 |

**业务规则**：
- `appearance_count` 由系统自动统计，每次新Episode关联此Person时+1
- 同一人物可能在不同频道出现，通过 `channel_ids` 记录
- 说话人识别会产生"疑似新人"，需要人工确认或合并到已有Person

---

### 3.4 Voice（AI音色）

TTS配音使用的AI说话人音色。

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | TEXT (UUID) | Y | 主键 |
| name | TEXT | Y | 音色名称（如"中文男声-沉稳"） |
| tts_provider | TEXT | Y | TTS引擎（cosyvoice, edge_tts等） |
| voice_id | TEXT | Y | TTS引擎中的音色标识 |
| gender | TEXT | N | 性别倾向（male/female/neutral） |
| style | TEXT | N | 音色风格（calm, energetic, professional等） |
| language | TEXT | Y | 适用语言，默认zh |
| sample_audio_path | TEXT | N | 音色样本音频路径 |
| quality_score | REAL | N | 音色质量评分（人工评价） |
| is_default | BOOLEAN | Y | 是否为默认音色 |
| created_at | DATETIME | Y | 创建时间 |
| updated_at | DATETIME | Y | 更新时间 |

**业务规则**：
- 系统必须至少有一个 `is_default=true` 的音色，作为未映射说话人的兜底音色
- `tts_provider=cosyvoice` 时，`voice_id` 为CosyVoice的音色标识
- 音色可复用，同一音色可映射给多个说话人

---

### 3.5 PersonVoiceMapping（说话人→音色映射）

真实说话人与AI音色的映射关系。

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | TEXT (UUID) | Y | 主键 |
| person_id | TEXT (FK) | Y | 真实说话人ID |
| voice_id | TEXT (FK) | Y | AI音色ID |
| confidence | REAL | N | 匹配置信度（0-1），自动映射时由系统给出 |
| mapping_type | TEXT | Y | 映射类型：manual（人工指定）/ auto（系统自动匹配） |
| is_active | BOOLEAN | Y | 是否生效中 |
| created_at | DATETIME | Y | 创建时间 |
| updated_at | DATETIME | Y | 更新时间 |

**业务规则**：
- 一个Person可以有多条映射记录，但同一时间只有一条 `is_active=true`
- `mapping_type=auto` 的映射可被人工指定的映射覆盖
- 当Person没有活跃映射时，TTS使用默认音色

---

### 3.6 Topic（话题）

内容主题标签，用于分类和热度追踪。

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | TEXT (UUID) | Y | 主键 |
| name | TEXT | Y | 话题名称（中文） |
| name_en | TEXT | N | 英文话题名称 |
| parent_topic_id | TEXT (FK) | N | 父话题ID（支持层级） |
| category | TEXT | N | 大类（tech, business, science, health等） |
| episode_count | INTEGER | N | 关联单集数（自动统计） |
| heat_score | REAL | N | 热度评分，Phase 3使用 |
| heat_trend | TEXT | N | 热度趋势：rising/stable/declining |
| created_at | DATETIME | Y | 创建时间 |
| updated_at | DATETIME | Y | 更新时间 |

**业务规则**：
- 话题支持层级结构（通过 `parent_topic_id`）
- `heat_trend` 由Phase 3的热度分析模块定期计算更新
- 话题可以从LLM摘要中自动提取，也可以人工创建

---

### 3.7 PipelineJob（管线任务）

一次管线执行的全局任务记录。

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | TEXT (UUID) | Y | 主键 |
| episode_id | TEXT (FK) | Y | 关联的单集ID |
| status | TEXT | Y | 任务状态（见状态机） |
| config_snapshot | TEXT (JSON) | Y | 执行时的管线配置快照 |
| trigger_type | TEXT | Y | 触发方式：manual / auto / scheduled |
| total_steps | INTEGER | Y | 总步骤数 |
| completed_steps | INTEGER | Y | 已完成步骤数 |
| error_message | TEXT | N | 失败时的错误信息 |
| retry_count | INTEGER | Y | 重试次数，默认0 |
| started_at | DATETIME | N | 开始时间 |
| completed_at | DATETIME | N | 完成时间 |
| created_at | DATETIME | Y | 创建时间 |
| updated_at | DATETIME | Y | 更新时间 |

**PipelineJob 状态机**：

```
pending ──→ running ──→ completed
   │           │
   │           └──→ failed ──→ retrying ──→ running
   │                                     │
   └──→ cancelled                         └──→ failed（超过最大重试次数）
```

| 状态 | 说明 |
|------|------|
| pending | 已创建，等待执行 |
| running | 执行中 |
| completed | 全部步骤成功完成 |
| failed | 执行失败 |
| retrying | 失败后重试中 |
| cancelled | 用户取消 |

**业务规则**：
- `config_snapshot` 记录执行时的管线配置，确保配置变更不影响正在运行的任务
- 最大重试次数由管线配置决定，默认3次
- `trigger_type=auto` 的任务需要标记来源（哪个监控规则触发的）

---

### 3.8 PipelineStep（管线步骤）

管线任务中的单个步骤记录。

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | TEXT (UUID) | Y | 主键 |
| job_id | TEXT (FK) | Y | 所属管线任务ID |
| step_order | INTEGER | Y | 步骤顺序（从1开始） |
| step_type | TEXT | Y | 步骤类型（见枚举） |
| status | TEXT | Y | 步骤状态（见状态机） |
| input_path | TEXT | N | 输入文件路径 |
| output_path | TEXT | N | 输出文件路径 |
| self_check_result | TEXT (JSON) | N | AI自查结果 |
| self_check_passed | BOOLEAN | N | 自查是否通过 |
| flow_mode | TEXT | Y | 流转模式：auto / manual |
| manual_action | TEXT | N | 人工操作：approved / rejected / retried |
| error_message | TEXT | N | 失败时的错误信息 |
| duration_seconds | INTEGER | N | 执行耗时（秒） |
| started_at | DATETIME | N | 开始时间 |
| completed_at | DATETIME | N | 完成时间 |
| created_at | DATETIME | Y | 创建时间 |

**Step Type 枚举**：

| step_type | 说明 | 输入 | 输出 |
|-----------|------|------|------|
| download | 音频下载 | URL | 本地音频文件 |
| asr | 语音转写 | 本地音频文件 | 转写文本（含说话人标注） |
| translate | 翻译 | 转写文本 | 中文翻译文本（保持说话人结构） |
| summarize | 摘要生成 | 中文翻译文本 | AI摘要 |
| transcript | 文字稿输出 | 中文翻译文本 | 格式化中文文字稿 |
| tts | TTS配音 | 中文翻译文本 + 音色映射 | 中文音频文件 |
| distribute | 分发上传 | 产物文件 | 分发记录 |

**PipelineStep 状态机**：

```
pending ──→ running ──→ self_checking ──→ passed ──→ completed
              │              │
              │              └──→ failed
              │                    │
              └──→ failed          └──→ retrying ──→ running
                    │
                    └──→ manual_review ──→ approved ──→ completed
                                         │
                                         └──→ rejected ──→ failed
```

| 状态 | 说明 |
|------|------|
| pending | 等待执行 |
| running | 执行中 |
| self_checking | AI自查中 |
| passed | 自查通过 |
| failed | 执行/自查失败 |
| manual_review | 等待人工确认 |
| approved | 人工确认通过 |
| rejected | 人工确认拒绝 |
| completed | 步骤完成 |
| retrying | 重试中 |

**业务规则**：
- `flow_mode` 由管线配置决定（全局配置 + 每步可覆盖）
- `flow_mode=auto` + `self_check_passed=true` → 自动流转到下一步
- `flow_mode=auto` + `self_check_passed=false` → 进入 `manual_review`
- `flow_mode=manual` → 每步完成后都进入 `manual_review`
- `self_check_result` 结构：`{"rule_checks": [...], "llm_check": {...}, "overall_passed": bool}`

---

### 3.9 Distribution（分发记录）

单集内容分发到国内平台的记录。

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | TEXT (UUID) | Y | 主键 |
| episode_id | TEXT (FK) | Y | 关联单集ID |
| platform | TEXT | Y | 分发平台（xiaoyuzhou, bilibili等） |
| platform_episode_id | TEXT | N | 平台侧的单集ID |
| platform_episode_url | TEXT | N | 平台侧的单集页面URL |
| status | TEXT | Y | 分发状态（见枚举） |
| published_title | TEXT | N | 发布时使用的标题 |
| published_description | TEXT | N | 发布时使用的描述 |
| audio_file_path | TEXT | N | 上传的音频文件路径 |
| cover_image_path | TEXT | N | 上传的封面图路径 |
| play_count | INTEGER | N | 播放量（从平台抓取） |
| subscribe_count | INTEGER | N | 订阅数（从平台抓取） |
| comment_count | INTEGER | N | 评论数（从平台抓取） |
| like_count | INTEGER | N | 点赞数（从平台抓取） |
| stats_updated_at | DATETIME | N | 统计数据最后更新时间 |
| published_at | DATETIME | N | 发布时间 |
| created_at | DATETIME | Y | 创建时间 |
| updated_at | DATETIME | Y | 更新时间 |

**Distribution 状态枚举**：

| 状态 | 说明 |
|------|------|
| pending | 待上传 |
| uploading | 上传中 |
| published | 已发布 |
| failed | 上传失败 |
| offline | 已下线 |

**业务规则**：
- 一个Episode可以分发到多个平台，每个平台一条Distribution记录
- `play_count` 等统计数据由Phase 3的反馈抓取模块定期更新
- `stats_updated_at` 为null表示尚未抓取过统计数据

---

## 4. 关联表

### 4.1 EpisodeTopic（单集-话题关联）

多对多关联表。

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| episode_id | TEXT (FK) | Y | 单集ID |
| topic_id | TEXT (FK) | Y | 话题ID |
| source | TEXT | Y | 关联来源：llm_extracted / manual |
| confidence | REAL | N | LLM提取时的置信度 |
| created_at | DATETIME | Y | 创建时间 |

**联合主键**：(episode_id, topic_id)

---

### 4.2 EpisodeSpeaker（单集-说话人出场记录）

记录说话人在某单集中的出场信息。

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| episode_id | TEXT (FK) | Y | 单集ID |
| person_id | TEXT (FK) | Y | 说话人ID |
| speaker_label | TEXT | Y | ASR识别出的说话人标签（如SPEAKER_00） |
| role | TEXT | N | 角色：host / guest |
| speak_duration_seconds | INTEGER | N | 说话时长（秒） |
| created_at | DATETIME | Y | 创建时间 |

**联合主键**：(episode_id, person_id)

**业务规则**：
- `speaker_label` 是ASR阶段分配的临时标签，需要映射到Person
- 映射过程：ASR输出speaker_label → 系统尝试匹配已有Person → 未匹配则创建新Person（待确认）

---

## 5. 文件存储结构

```
data/
├── channels/                    # 频道相关文件
│   └── {channel_id}/
│       └── cover.jpg            # 频道封面
│
├── episodes/                    # 单集相关文件
│   └── {episode_id}/
│       ├── original_audio.mp3   # 原始音频
│       ├── cover.jpg            # 单集封面
│       ├── asr_output.json      # ASR转写结果（含说话人标注）
│       ├── translation.json     # 翻译结果
│       ├── summary.md           # AI摘要
│       ├── transcript.md        # 中文文字稿
│       └── tts_output.mp3       # TTS中文配音
│
├── persons/                     # 说话人相关文件
│   └── {person_id}/
│       └── avatar.jpg           # 人物头像
│
├── voices/                      # 音色相关文件
│   └── {voice_id}/
│       └── sample.mp3           # 音色样本
│
└── db/
    └── podbridge.db             # SQLite数据库文件
```

---

## 6. 管线配置模型

管线配置定义了管线的行为参数，存储在 `config/pipeline.yaml` 中。

```yaml
pipeline:
  name: default
  version: 1

  stages:
    - type: download
      auto_flow: true           # 完成后自动流转
      self_check:
        enabled: true
        rules:
          - type: file_exists
          - type: file_size_min
            threshold_mb: 1

    - type: asr
      auto_flow: true
      self_check:
        enabled: true
        rules:
          - type: output_not_empty
          - type: duration_match    # 转写时长应与音频时长相近
            tolerance_ratio: 0.8
        llm_check:
          enabled: false            # ASR暂不做LLM自查

    - type: translate
      auto_flow: false          # 翻译后需人工确认
      self_check:
        enabled: true
        rules:
          - type: segment_count_match   # 说话人分段数应与ASR输出一致
          - type: no_untranslated       # 不应有未翻译的段落
        llm_check:
          enabled: true
          prompt: "检查以下翻译质量..."

    - type: summarize
      auto_flow: true
      self_check:
        enabled: true
        rules:
          - type: length_range
            min_chars: 200
            max_chars: 2000
        llm_check:
          enabled: true
          prompt: "检查摘要是否覆盖核心要点..."

    - type: transcript
      auto_flow: true
      self_check:
        enabled: true
        rules:
          - type: file_exists
          - type: format_valid

    - type: tts
      auto_flow: false          # TTS后需人工试听确认
      self_check:
        enabled: true
        rules:
          - type: file_exists
          - type: duration_match
            tolerance_ratio: 0.9
          - type: audio_not_silent
        llm_check:
          enabled: false

    - type: distribute
      auto_flow: false          # 分发前必须人工确认
      self_check:
        enabled: false
```

---

## 7. AI自查结果模型

每个PipelineStep的 `self_check_result` 字段遵循以下JSON结构：

```json
{
  "rule_checks": [
    {
      "rule": "segment_count_match",
      "passed": true,
      "details": "ASR segments: 45, Translation segments: 45"
    },
    {
      "rule": "no_untranslated",
      "passed": false,
      "details": "Found 2 untranslated segments: [3, 17]"
    }
  ],
  "llm_check": {
    "passed": true,
    "score": 0.85,
    "issues": ["段3翻译略生硬，建议优化"],
    "raw_response": "..."
  },
  "overall_passed": false,
  "failed_rules": ["no_untranslated"],
  "timestamp": "2026-06-19T10:30:00Z"
}
```

**规则**：
- `overall_passed = true` 当且仅当所有 rule_checks 通过 且 llm_check.passed = true
- 任一 rule_check 不通过 → `overall_passed = false`
- `llm_check.enabled = false` 时不参与判断

---

## 8. 热度评分模型（Phase 3）

Phase 3 引入的热度评分机制，应用于 Channel、Person、Topic 三个实体。

### 8.1 评分公式

```
heat_score = w1 * play_score + w2 * growth_score + w3 * engagement_score + w4 * freshness_score
```

| 维度 | 权重 | 计算方式 |
|------|------|---------|
| play_score | w1=0.3 | 播放量归一化（对数缩放后0-100） |
| growth_score | w2=0.3 | 播放量增长率（近7天vs前7天） |
| engagement_score | w3=0.2 | 互动率 = (评论+点赞)/播放量 |
| freshness_score | w4=0.2 | 内容新鲜度，7天内满分，30天后衰减至0 |

### 8.2 热度趋势判定

| 趋势 | 条件 |
|------|------|
| rising | 近7天heat_score均值 > 前7天 * 1.2 |
| stable | 差异在 ±20% 内 |
| declining | 近7天heat_score均值 < 前7天 * 0.8 |

---

## 9. 版本演进计划

| Phase | 数据模型变更 |
|-------|-------------|
| Phase 0 | Channel, Episode, PipelineJob, PipelineStep 基础字段 |
| Phase 1 | 增加 Person, Voice, PersonVoiceMapping, EpisodeSpeaker |
| Phase 2 | 增加 Distribution |
| Phase 3 | 增加 Topic, EpisodeTopic；Channel/Person/Topic 增加 heat_score 和热度字段；Distribution 增加统计字段 |

