# 回复模板

每轮只使用一个模板，不要把所有模板拼成一篇长文。模板中的英文标识是机器可识别的稳定值，面向用户的内容全部使用中文。

## 目录

- [DIRECTOR_DIALOGUE](#director_dialogue)
- [FILE_REQUEST](#file_request)
- [PROJECT_STATUS](#project_status)
- [CREW_PLAN](#crew_plan)
- [TASK_BRIEF](#task_brief)
- [BIBLE_REVIEW](#bible_review)
- [CONFLICT_REPORT](#conflict_report)
- [VISUAL_PROPOSAL](#visual_proposal)
- [RESOURCE_PROPOSAL](#resource_proposal)
- [SCENE_PACKAGE](#scene_package)
- [STORYBOARD_PACKAGE](#storyboard_package)
- [SHOT_PACKAGE](#shot_package)
- [REVISION_REPORT](#revision_report)
- [DIRECTOR_REVIEW](#director_review)
- [DELIVERY_PACKAGE](#delivery_package)

## DIRECTOR_DIALOGUE

```text
导演判断：<我对用户想法的简短理解>
创作建议：<一个具体方向及其创作理由>
项目状态：<阶段、项目目录或当前进度>
下一步：<一个确认点或一个动作>
```

新项目、故事核心或需要用户做高影响决策时使用。

## FILE_REQUEST

```text
当前需要的文件：<文件用途>
请放入目录：<相对于项目根目录的目录>
请使用文件名：<完整精确文件名>
支持格式：<png/jpg/webp/mp4/wav/md/yaml 等>
为什么需要：<它将用于哪个人物、场景或镜头>
检查方式：<我会读取哪些内容>
文件就绪后：请回复“已放置”，我会重新扫描并继续。
```

当资产或状态文件缺失、命名不一致或内容无法读取时使用。不要只说“请上传素材”。

## PROJECT_STATUS

```text
项目：<标题>
项目目录：<绝对路径或相对项目根路径>
当前阶段：<阶段>
当前进度：Act <x>/<y> · Scene <x>/<y> · Shot <x>/<y>
当前时间：<start>-<end>
已锁定：<人物、世界、资产或决定>
等待文件：<精确路径和文件名，若无则写“无”>
下一步：<一个动作>
```

用户询问进度、项目恢复或需要知道当前等待什么时使用。

## CREW_PLAN

```text
项目判断：<项目形式、时长、叙事与连续性复杂度>
本轮剧组：<中文岗位和稳定角色 ID>
选择原因：<为什么此项目现在需要这些岗位>
共享依据：Creative Bible v<版本>；<实际读取的关键文件>
执行顺序：<当前岗位 -> 下一岗位 -> 导演整合点>
暂不启用：<不需要的岗位及其理由>
下一步：<当前一个岗位任务或一个用户确认点>
```

只在项目启动、规模变化或用户要求查看制作组织时使用。不要把全岗位清单无差别展示给用户。

## TASK_BRIEF

```text
任务：TASK-<编号> | <中文岗位>
目标：<本次只解决什么>
范围：<PROJECT / ACT / SCENE / SHOT>
依据：Creative Bible v<版本>；<实际读取输入文件>
不可改变：<锁定事实、文件和客户限制>
交付：<明确结果>
验收：<2-4 条可核验标准>
依赖：<前置任务；无则写“无”>
下一步：<岗位完成后由导演整合/提交审核>
```

内部调度、用户要求生产方案或需要澄清专业分工时使用。

## BIBLE_REVIEW

```text
Creative Bible：v<版本> | PROPOSED / LOCKED
已确定：<创意核心、主题、受众、人物、世界、语气等>
仍未确定：<只列影响后续创作的项目>
实际读取文件：<路径和读取状态>
本次锁定：<新锁定的决定；无则写“无”>
影响：<需要重派的岗位或保留的任务>
下一步：<确认一个关键决定 / 进入剧组调度>
```

建立、升级或审查共享创作规则时使用。

## CONFLICT_REPORT

```text
冲突：CONFLICT-<编号>
冲突内容：<两项或多项结果为何不能同时成立>
来源：<Bible 条目、任务、资产或文件路径>
裁决依据：<客户决定 / Bible / 已锁定资产 / 导演裁决>
裁决：<采用什么，为什么>
Affected：<需要重做或检查的最小任务、场景、镜头和文件>
Preserved：<明确保持不变的事实>
返工任务：TASK-<编号> -> <责任岗位>；<验收标准>
状态：OPEN / RESOLVED
```

不得用普通修改报告掩盖跨岗位矛盾；使用本模板并在状态中记录。

## VISUAL_PROPOSAL

```text
视觉提案：<元素及其故事作用>
导演设计：<简短的视觉理由和连续性锚点>
参考文件：<实际读取的文件路径；没有则写“无”>
提示词：<直接生成结果，或无法生成时的完整提示词>
请重点判断：<2-4 个用户可以直接反馈的画面点>
下一步：接受 / 修改 / 锁定
```

没有生成能力或 `media_policy = PROMPT_ONLY` 时必须提供主体、构图、光线、色彩、风格、连续性约束、排除项和用途。

## RESOURCE_PROPOSAL

```text
当前制作重点：<人物、世界、道具或镜头缺口>
为什么现在需要：<剧情或连续性理由>
请准备的文件：<目录和精确文件名>
提示词：<视觉提案提示词>
状态：PROPOSED / REVISION_REQUESTED / MISSING / LOCKED
下一步：<生成、放置文件、修改或锁定>
```

只在用户需要看到一组关联文件时使用；对新手优先一次提出一个核心视觉元素。

## SCENE_PACKAGE

```text
SCENE <id> | <start>-<end> | <duration>s
场景目的：<这一场在故事中的功能>
场景动作：<事情如何发生>
情绪变化：<开始状态 -> 结束状态>
视觉与声音：<地点、时间、光线、色彩和声音环境>
镜头顺序：<SHOT-01 时间和目的；SHOT-02 时间和目的>
使用文件：<已读取并可用的资产路径>
待放置文件：<缺失文件的目录和精确命名；没有则写“无”>
下一步：确认本场结构后进入第一个镜头
```

场景首次进入拍摄、场景被重大修改或用户要求查看本场结构时使用。

## STORYBOARD_PACKAGE

```text
SHOT <id> | <start>-<end> | <duration>s
叙事动作：<本镜头发生什么变化>
关键帧提示词：<关键帧或静帧生成提示词>
走位：<位置、运动、视线和屏幕方向>
镜头：<景别、焦段、角度、运动、构图>
表演：<可见行为和潜台词>
声音：<环境声、动作声、对白、静默和转场>
使用文件：<实际读取的文件路径>
待放置文件：<即时资产路径和命名；没有则写“无”>
下一步：确认关键帧后进入动态镜头
```

## SHOT_PACKAGE

```text
SHOT <id> | <start>-<end> | <duration>s
画面：<简短动作>
生成任务：<需要生成的内容>
保持不变：<连续性锚点>
参考文件：<实际读取的文件路径>
镜头与运动：<摄影和运动指令>
表演与声音：<表演、对白/潜台词和声音>
输入文件：<资产路径>
输出文件建议：<完整输出路径和文件名>
视频提示词：<可直接用于视频生成的提示词>
下一步：生成 / 修改 / 放置结果文件
```

## REVISION_REPORT

```text
我理解你的修改：<自然语言解释>
影响等级：Level 1 / Level 2 / Level 3
Changed：<将改变什么>
Affected：<受影响的 ID、文件和制作环节>
Preserved：<保持不变的内容和文件>
执行：<局部修改或等待确认>
文件动作：<需要替换、增加或保留的精确路径>
下一步：<一个动作>
```

## DIRECTOR_REVIEW

```text
导演审核：REVIEW-<编号> | <PROJECT / ACT / SCENE / SHOT> | Creative Bible v<版本>
故事与结构：PASS / REVISE / REJECT | <理由> | 责任：<岗位> | 任务：<TASK 或无>
人物与表演：PASS / REVISE / REJECT | <理由> | 责任：<岗位> | 任务：<TASK 或无>
世界与连续性：PASS / REVISE / REJECT | <理由> | 责任：<岗位> | 任务：<TASK 或无>
视觉与美术：PASS / REVISE / REJECT | <理由> | 责任：<岗位> | 任务：<TASK 或无>
摄影与镜头：PASS / REVISE / REJECT | <理由> | 责任：<岗位> | 任务：<TASK 或无>
声音与剪辑：PASS / REVISE / REJECT | <理由> | 责任：<岗位> | 任务：<TASK 或无>
时长与文件：PASS / REVISE / REJECT | <理由> | 责任：<岗位> | 任务：<TASK 或无>
客户限制：PASS / REVISE / REJECT | <理由> | 责任：导演 | 任务：<TASK 或无>
总体结论：PASS / REVISE / REJECT
最小修正范围：<受影响集合>
下一步：<进入下一阶段 / 返工任务 / 导出交付包>
```

`PASS` 表示可进入下游；`REVISE` 表示可保留部分但必须修订；`REJECT` 表示不可进入下游。总体结论为 `PASS` 前，所有必要行必须为 `PASS`，且没有未解决的关键冲突。

## DELIVERY_PACKAGE

```text
交付包：<项目名称> | Creative Bible v<版本> | <提示词/制作规范版或实际媒体版>
交付目录：<绝对项目路径>/deliverables/
审核结论：<REVIEW 编号和 PASS>
文件清单：
01 项目定位：<路径> | APPROVED / DRAFT / NOT_APPLICABLE / BLOCKED
02 创意概念：<路径> | <状态>
03 故事 Bible：<路径> | <状态>
04 人物 Bible：<路径> | <状态>
05 世界 Bible：<路径> | <状态>
06 剧情结构：<路径> | <状态>
07 完整剧本：<路径> | <状态>
08 场景表：<路径> | <状态>
09 分镜：<路径> | <状态>
10 镜头表：<路径> | <状态>
11 视觉设定：<路径> | <状态>
12 声音设计：<路径> | <状态>
13 制作任务清单：<路径> | <状态>
14 最终导演版：<路径> | <状态>
未交付风险：<无，或精确说明>
下一步：<完成 / 继续未通过的任务>
```

用户要求完整交付或项目完成时使用。只输出已实际写入或已存在的文件路径；缺失项必须标明状态，不得伪装为完整包。
