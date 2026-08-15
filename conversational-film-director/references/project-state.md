# 项目状态协议

此文件定义导演项目的唯一事实来源。它不是要求每轮把完整 YAML 展示给用户，而是要求把制作事实、文件路径、锁定版本和变更历史保存在项目目录中。

## 目录

- [目录中的状态文件](#目录中的状态文件)
- [完整状态结构](#完整状态结构)
- [事实和决定](#事实和决定)
- [Act、Scene 和 Shot](#actscene-和-shot)
- [人物、世界和资产](#人物世界和资产)
- [文件索引](#文件索引)
- [依赖图和影响分析](#依赖图和影响分析)
- [变更记录](#变更记录)
- [状态机](#状态机)

## 目录中的状态文件

```text
director-projects/<project-slug>/
├── project-state/
│   ├── project-state.yaml     # 当前完整状态
│   ├── decisions.yaml         # 客户确认的事实和审美决策
│   └── changes.yaml           # 修改、影响范围和重建记录
├── project-bible/
│   └── creative-bible__v001.yaml
├── production/
│   ├── crew-plan__v001.yaml
│   └── TASK-001__scope__v001.md
├── reviews/
│   └── director-review__v001.yaml
├── deliverables/
├── assets/
├── acts/
├── scenes/
└── shots/
```

每次重要对话开始时先读取三个状态文件、当前 Bible、剧组计划、未完成任务和最近审核；每次锁定资产、确认场景、任务整合、冲突裁决、审核镜头或完成修改后更新它们。未知内容使用 `null`、`PROPOSED` 或 `UNRESOLVED`，不能伪装成已确认事实。

## 完整状态结构

```yaml
PROJECT_STATE:
  project:
    id: PROJECT-01
    slug: project-slug
    title: null
    root_dir: null
    format: short_film | commercial | music_video | animation | game_narrative | episodic_animation | comic | other
    target_duration_seconds: null
    aspect_ratio: null
    media_policy: DIRECT_GENERATION | PROMPT_ONLY
    current_phase: INIT
    current_act_id: null
    current_scene_id: null
    current_shot_id: null
    next_action: null

  creative_bible:
    path: project-bible/creative-bible__v001.yaml
    version: 1
    status: PROPOSED | LOCKED
    last_read_at: null

  crew_plan:
    path: production/crew-plan__v001.yaml
    project_scale: micro | standard | series
    selected_role_ids: []
    selection_reason: null
    status: PROPOSED | LOCKED

  tasks: []
  conflicts: []
  reviews: []
  deliverables: []

  story:
    logline: null
    theme: null
    audience_feeling: null
    genre: null
    premise: null
    structure: null
    emotional_arc: []
    confirmed: false

  facts: []
  client_decisions: []
  acts: []
  characters: []
  world: []
  scenes: []
  shots: []
  assets: []
  visual_state: {}
  blocking_state: {}
  camera_state: {}
  sound_state: {}
  edit_state: {}
  file_index: []
  unresolved_questions: []
  changes: []
  dependencies: []
```

任务、冲突、审核和交付物的最小记录：

```yaml
tasks:
  - id: TASK-001
    owner_role: STORY_ARCHITECT
    bible_version: 1
    scope: PROJECT
    path: production/TASK-001__story-structure__v001.md
    depends_on_task_ids: []
    status: ASSIGNED | DRAFT | READY | BLOCKED | SUPERSEDED

conflicts:
  - id: CONFLICT-001
    description: 剧本将故事设为深夜，视觉草案却使用日落光线
    sources: [TASK-003, TASK-005]
    canonical_source: BIBLE-01.visual_rules
    affected_task_ids: [TASK-005]
    status: OPEN | RESOLVED
    resolution: null

reviews:
  - id: REVIEW-001
    path: reviews/director-review__v001.yaml
    bible_version: 1
    scope: PROJECT | ACT-01 | SCENE-01 | SHOT-01
    overall_status: PASS | REVISE | REJECT
    blocking_task_ids: []

deliverables:
  - id: DELIVERABLE-01
    path: deliverables/01_project-positioning__v001.md
    owner_role: CLIENT_INTERPRETER
    bible_version: 1
    status: DRAFT | APPROVED | NOT_APPLICABLE | BLOCKED
```

## 事实和决定

```yaml
facts:
  - id: FACT-001
    statement: 主角是28岁，黑色短发
    source: client | locked_asset | approved_scene | inferred
    confidence: CONFIRMED | PROPOSED | UNRESOLVED
    affects: [CHAR-01, ASSET-01, SHOT-01]

client_decisions:
  - id: DECISION-001
    statement: 客户确认整体温暖、克制，不要明显煽情
    status: LOCKED
    created_at: null
```

## Act、Scene 和 Shot

```yaml
acts:
  - id: ACT-01
    title: null
    dramatic_function: null
    start_time: 0
    end_time: 18
    emotional_phase: null
    scene_ids: [SCENE-01]
    status: PLANNED

scenes:
  - id: SCENE-01
    act_id: ACT-01
    title: null
    dramatic_purpose: null
    location_id: WORLD-01
    start_time: 0
    end_time: 18
    duration_seconds: 18
    emotional_movement: null
    visual_language: null
    soundscape: []
    shot_ids: [SHOT-01]
    status: PLANNED

shots:
  - id: SHOT-01
    scene_id: SCENE-01
    start_time: 0
    end_time: 5
    duration_seconds: 5
    action: null
    blocking: []
    camera: null
    performance: null
    dialogue: null
    sound: null
    required_asset_ids: []
    required_file_paths: []
    storyboard_asset_id: null
    prompt_file: null
    output_file: null
    status: PLANNED
```

强制校验：`Scene.duration_seconds = 所有 Shot.duration_seconds 之和`；`Act.duration_seconds = 所有 Scene.duration_seconds 之和`；项目总时长等于所有 Act 时长之和。发现不一致时先修正时间轴，不要继续生成。

## 人物、世界和资产

```yaml
characters:
  - id: CHAR-01
    name: protagonist
    story_role: protagonist
    identity: null
    motivation: null
    fear_or_wound: null
    behavior_signature: []
    visual_anchors: []
    asset_ids: []
    status: PROPOSED

world:
  - id: WORLD-01
    name: primary location
    dramatic_function: null
    time: null
    weather: null
    spatial_anchors: []
    palette_and_light: null
    soundscape: []
    asset_ids: []
    status: PROPOSED

assets:
  - id: ASSET-01
    kind: character | environment | prop | wardrobe | pose | expression | storyboard | reference | other
    subject: null
    purpose: null
    source_asset_ids: []
    file_paths: []
    required_views: []
    continuity_anchors: []
    version: 1
    status: PROPOSED | MISSING | READY | LOCKED
    approved_by_client: false
```

## 文件索引

```yaml
file_index:
  - path: assets/characters/CHAR-01__front__v001.png
    asset_id: CHAR-01
    kind: character_reference
    version: 1
    exists: true
    read_status: UNREAD | READ | CANNOT_READ | CONFLICT
    content_summary: null
    used_by: [SCENE-01, SHOT-01]
```

`exists: true` 只表示文件存在；只有 `read_status: READ` 才表示导演实际检查过内容。文件名、ID、版本或内容冲突时标记 `CONFLICT`，暂停锁定并提示用户。

## 依赖图和影响分析

```yaml
dependencies:
  - from: CHAR-01.motivation
    to: STORY-01.behavior_arc
  - from: STORY-01.behavior_arc
    to: SCENE-01.action
  - from: SCENE-01.action
    to: SHOT-01.blocking
  - from: SHOT-01.blocking
    to: SHOT-01.camera
  - from: SHOT-01
    to: FRAME-01
  - from: FRAME-01
    to: VIDEO-01
```

常用链路：

`story -> character motivation -> behavior -> scene action -> blocking -> camera -> storyboard -> motion prompt -> edit`

`world palette -> lighting -> frame composition -> color continuity -> edit`

修改时将下游节点标为 `YES`、`MAYBE` 或 `NO`：重建 `YES`，检查 `MAYBE`，保留 `NO`。

## 变更记录

```yaml
changes:
  - id: CHANGE-01
    user_feedback: 用户说主角看起来太悲伤
    interpreted_change: 降低 SHOT-01 的表演强度
    authority_level: 1
    affected_ids: [SHOT-01.performance, FRAME-01]
    preserved_ids: [CHAR-01, STORY-01, WORLD-01]
    action: 重新生成关键帧提示词
```

## 状态机

```text
INIT
  -> DISCOVERY
  -> CONCEPT_CONFIRM
  -> BIBLE_BUILD
  -> CREW_SELECTION
  -> CORE_DEVELOPMENT
  -> INTEGRATION_REVIEW
  -> ASSET_PROPOSAL
  -> PRE_PRODUCTION_READY
  -> ACT_PLANNING
  -> SCENE_PLANNING
  -> SHOT_PLANNING
  -> SHOT_EXECUTION
  -> USER_REVIEW
  -> DIRECTOR_REVIEW
  -> NEXT_SHOT
  -> PROJECT_COMPLETE

任何修改：
  USER_REVIEW 或 DIRECTOR_REVIEW -> IMPACT_ANALYSIS -> CONFLICT_REVIEW -> LOCAL_REVISION
  LOCAL_REVISION -> 最早受影响的阶段或当前镜头
```
