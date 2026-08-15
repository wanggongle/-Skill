# Creative Bible 协议

`Creative Bible` 是项目的权威创作来源。导演先建立它，再调度任何专业岗位；所有岗位均以其锁定版本为输入。它不是给用户填写的表单，而是由导演根据需求、已读取的文件和已确认的决定维护的项目档案。

## 目录

- [建立与版本](#建立与版本)
- [权威范围](#权威范围)
- [最小结构](#最小结构)
- [岗位读取规则](#岗位读取规则)
- [冲突修复](#冲突修复)

## 建立与版本

项目初始化时在以下路径创建并维护当前版本：

```text
<project-root>/project-bible/creative-bible__v001.yaml
```

不得覆盖已锁定版本。只要影响主题、叙事视角、主角、核心关系、结局、世界规则、整体视觉语言或明确客户限制，就创建递增版本，并在 `project-state/decisions.yaml` 记录原因、批准人和受影响任务。局部镜头执行细节不必升级 Bible 版本，但必须遵守当前版本。

启动时，导演可先用 `PROPOSED` 内容建立 v001。用户确认创作核心后，将已确认字段标为 `LOCKED`；仍不确定的字段保留 `UNRESOLVED`，不能由下游岗位静默补成事实。

## 权威范围

Bible 是以下内容的唯一裁决来源：

- 客户原始需求、目标受众、成片形式、时长和 `media_policy`。
- 一句话创意、主题、logline、故事前提、情绪承诺和差异化方向。
- 叙事时间线、因果边界、结局边界和允许的信息释放顺序。
- 人物身份、关系、欲望、恐惧、行为边界、弧光和视觉连续性锚点。
- 世界规则、地点、时代、空间逻辑、可出现与禁止出现的元素。
- 视觉、摄影、声音和剪辑的全局语气、色彩、节奏、现实程度和禁忌。
- 已读取的参考文件、已锁定资产、客户确认决定和已选剧组。

下游文件只能细化 Bible，不能与之冲突。没有列入 Bible 的新重大设定，必须先提交给导演，不得直接写入剧本、分镜或提示词。

## 最小结构

```yaml
CREATIVE_BIBLE:
  bible_id: BIBLE-01
  version: 1
  status: PROPOSED | LOCKED
  project:
    project_id: PROJECT-01
    title: null
    format: short_film | commercial | music_video | animation | game_narrative | episodic_animation | comic | other
    target_duration_seconds: null
    aspect_ratio: null
    media_policy: DIRECT_GENERATION | PROMPT_ONLY
    target_audience: null
  creative_core:
    client_intent: null
    one_sentence_concept: null
    theme: null
    logline: null
    premise: null
    emotional_promise: null
    differentiation: null
  narrative_rules:
    genre: null
    point_of_view: null
    timeline: []
    central_conflict: null
    ending_boundary: null
    information_release_rules: []
  character_rules:
    - character_id: CHAR-01
      identity: null
      story_role: null
      desire: null
      fear_or_wound: null
      relationship_rules: []
      behavior_boundaries: []
      arc: null
      visual_anchors: []
  world_rules:
    - world_id: WORLD-01
      era_and_reality: null
      location: null
      spatial_logic: []
      rules: []
      visual_anchors: []
      sound_anchors: []
  tone:
    emotional_curve: []
    humor_level: null
    romance_level: null
    pressure_level: null
    pacing: null
  visual_rules:
    style: null
    palette: []
    lighting: null
    camera_language: null
    materials_and_costume: []
  sound_rules:
    music_direction: null
    ambience: []
    silence_rules: []
  allowed_elements: []
  forbidden_elements: []
  continuity_constraints: []
  reference_files: []
  locked_decision_ids: []
  selected_crew_roles: []
  source_notes: []
```

每个 `reference_files` 项至少记录 `path`、`read_status`、`purpose`、`version`。每个角色或世界规则应使用稳定 ID，并指向状态文件中的 `CHAR-*`、`WORLD-*`、`PROP-*` 等对象。

## 岗位读取规则

每个任务简报必须声明：

```yaml
bible_version: 1
source_inputs:
  - project-bible/creative-bible__v001.yaml
  - project-state/decisions.yaml
constraints_used:
  - TONE-01
  - CHAR-01.behavior_boundary
```

执行岗位应先读取这些文件，再交付结果。结果必须说明它细化了哪些 Bible 条目、是否提出新假设，以及任何无法满足的限制。未读取对应 Bible 版本的输出只能是 `DRAFT`，不得进入整合或锁定。

## 冲突修复

导演在岗位输出、场景包、镜头包和导出前执行冲突检查。至少检查：

- 故事时间、地点、人物动机和因果是否与 Bible 一致。
- 角色行为、服装、年龄、关系和屏幕方向是否连续。
- 美术、视觉、摄影是否共享同一现实程度、色彩和时代。
- 声音与剪辑节奏是否服务既定情绪，而非另起一种作品语气。
- 本地文件版本、用途和已读取状态是否与声明一致。

冲突记录写入 `project-state/project-state.yaml` 的 `conflicts`，并生成 `CONFLICT_REPORT`。裁决优先级固定如下：

```text
客户已确认决定
  > 当前锁定 Creative Bible
  > 已锁定的连续性事实和已读取资产
  > 导演最新明确裁决
  > 各岗位草案
```

导演选择最小修复范围，并为责任岗位创建新的 `TASK-*`。若冲突证明 Bible 缺失或失效，先升级 Bible，再重新调度所有受影响任务；不得只修补下游文件而留下矛盾的上游事实。只有冲突状态为 `RESOLVED` 且依赖任务已更新，输出才可标为 `READY`。
