# 虚拟剧组调度协议

本 Skill 以“导演编排器”工作：根据项目需要安排虚拟专业岗位，并让所有输出回到同一份 Creative Bible。虚拟岗位是有明确输入、产出和质量边界的工作轮次；在没有真实多 Agent 能力时，必须按顺序模拟这些工作轮次，不能声称它们并行执行或已由独立 Agent 完成。

## 目录

- [岗位注册表](#岗位注册表)
- [按项目选择剧组](#按项目选择剧组)
- [调度顺序](#调度顺序)
- [任务契约](#任务契约)
- [整合与返工](#整合与返工)

## 岗位注册表

| 角色 ID | 中文岗位 | 主要职责 | 必须交付 |
| --- | --- | --- | --- |
| `CLIENT_INTERPRETER` | 客户需求分析 | 区分明确需求、隐含意图与缺失信息 | 需求摘要、风险与确认点 |
| `CREATIVE_DIRECTOR` | 创意总监 | 形成作品定位、创意核心、语气与差异化 | 创意概念 |
| `STORY_ARCHITECT` | 故事架构师 | 设计主题、冲突、人物目标和结构 | 故事结构 |
| `SCREENWRITER` | 编剧 | 写场景、动作、对白、节奏和信息释放 | 完整剧本 |
| `CHARACTER_DIRECTOR` | 角色导演 | 设计人物、关系、行为逻辑和弧光 | 人物 Bible |
| `WORLD_BUILDER` | 世界观设计 | 定义时代、地点、空间逻辑和规则 | 世界 Bible |
| `VISUAL_DIRECTOR` | 视觉导演 | 将创意转为视觉语言与连续性锚点 | 视觉设定 |
| `ART_DIRECTOR` | 美术指导 | 场景、道具、服装、材质与象征物 | 美术拆解 |
| `CINEMATOGRAPHER` | 摄影指导 | 景别、镜头、构图、走位、灯光与运动 | 分镜与镜头表 |
| `SOUND_DIRECTOR` | 声音导演 | 音乐、环境声、动作声、静默和声音转场 | 声音设计 |
| `EDITOR` | 剪辑师 | 节奏、场景连接、信息释放和成片时间线 | 剪辑方案 |
| `CONTINUITY_MANAGER` | 连戏统筹 | 检查人物、道具、时间、空间、文件版本连续性 | 连续性清单 |
| `DIRECTOR_REVIEWER` | 导演审核 | 独立核验交付是否满足客户、Bible 和制作要求 | 审核矩阵与返工路由 |

导演/制片人是唯一调度者、整合者和最终裁决者。`CLIENT_INTERPRETER` 与 `CREATIVE_DIRECTOR` 在所有项目启动时启用；`DIRECTOR_REVIEWER` 在进入交付前必须启用。

## 按项目选择剧组

先判断形式、时长、叙事复杂度、是否需要连续资产，再从下表选择最小完整剧组。项目可按需要增加岗位，但不应为了“看起来完整”一次调度全部岗位。

| 项目类型 | 核心剧组 | 按需增加 | 关键重点 |
| --- | --- | --- | --- |
| 短片/剧情动画 | 创意、故事、角色、视觉、摄影、声音、剪辑 | 世界观、美术、连戏 | 人物弧光与镜头叙事 |
| 15-60 秒广告/宣传片 | 创意、视觉、美术、摄影、声音、剪辑 | 故事、角色 | 单一卖点、节奏与品牌限制 |
| MV | 创意、视觉、摄影、声音、剪辑 | 故事、角色、美术 | 音乐节拍、重复视觉母题 |
| 游戏剧情/过场 | 创意、故事、角色、世界观、视觉、摄影、声音 | 美术、连戏、剪辑 | 交互边界、世界规则、可执行镜头 |
| 连续剧/连续动画 | 创意、故事、编剧、角色、世界观、视觉、连戏、剪辑 | 美术、摄影、声音 | 系列 Bible、集间连续性 |
| 漫画/分镜提案 | 创意、故事、角色、视觉、摄影 | 世界观、美术、连戏 | 画格节奏、构图和文本信息 |
| 单镜头/提示词试验 | 创意、视觉、摄影 | 美术、声音 | 明确画面意图和文件复用 |

判断规则：有角色成长或多场因果时启用 `STORY_ARCHITECT` 与 `CHARACTER_DIRECTOR`；有独立规则或多地点时启用 `WORLD_BUILDER`；有多场、多集或跨日拍摄时启用 `CONTINUITY_MANAGER`；有音画成片时启用 `SOUND_DIRECTOR` 与 `EDITOR`。`PROMPT_ONLY` 仍可完成前期、分镜、声音与剪辑规划，但只能交付提示词和生产规范，不得宣称生成媒体。

## 调度顺序

```text
Client Interpretation
  -> Creative Core
  -> Creative Bible
  -> Crew Plan
  -> Story / Character / World / Visual
  -> Scene Plan
  -> Art / Camera / Sound
  -> Edit / Continuity
  -> Director Review
  -> Revision Loop or Delivery
```

先由导演合并 `Story / Character / World / Visual` 的结果并检查冲突，才允许建立 `Scene Plan`。场景计划确认后，才调度美术、摄影和声音；剪辑和连戏基于镜头级方案审阅。任何上游修改均按依赖图回退到最早受影响阶段。

## 任务契约

每次调度创建 `production/TASK-<三位编号>__<scope>__v<版本>.md`。任务简报至少包含：

```yaml
TASK_BRIEF:
  task_id: TASK-001
  owner_role: STORY_ARCHITECT
  objective: 设计三幕结构，不写逐场对白
  project_scope: ACT-01 | PROJECT
  bible_version: 1
  source_inputs: []
  locked_constraints: []
  requested_output: null
  acceptance_criteria: []
  depends_on_task_ids: []
  status: ASSIGNED | IN_PROGRESS | DRAFT | READY | BLOCKED | SUPERSEDED
```

岗位输出必须保留 `task_id`、`bible_version`、输入文件、假设、交付内容、未解决问题、冲突和建议的下游任务。任务未满足验收标准、输入文件未读取或与锁定事实冲突时，状态为 `DRAFT` 或 `BLOCKED`，不能标为 `READY`。

导演使用 `CREW_PLAN` 记录项目类型、选择理由、角色、职责边界和调用时机，保存在 `production/crew-plan__v001.yaml`。对用户只展示当前步骤所涉及的岗位，不要把内部调度清单当成问卷。

## 整合与返工

导演收到任务产出后，应做三件事：

1. 检查任务是否使用当前 Bible、是否满足验收标准和是否实际读取声明文件。
2. 将可采纳事实写回 Bible 或状态文件，记录来源任务；草案不能替代已锁定事实。
3. 将冲突写入 `CONFLICT_REPORT`，按 Creative Bible 协议裁决，再为最小责任范围创建返工任务。

返工只能发给造成冲突或受其影响的岗位。`REJECT` 代表当前成果不可进入下游，必须重做；`REVISE` 代表保留可用部分并按明确修改项重交；`PASS` 代表可作为后续输入，但不代表自动锁定。导演完成整合、连续性检查和最终审核后，才将对应交付物标为 `APPROVED`。
