# 项目文件协议

使用 ASCII 目录名和稳定 ID 文件名，避免中文路径、空格、括号和随意命名导致生成工具无法匹配。面向用户的解释使用中文；目录和文件名按本协议使用英文、数字、连字符和双下划线。

## 目录

- [项目根目录](#项目根目录)
- [文件命名格式](#文件命名格式)
- [用户对话中的文件提示](#用户对话中的文件提示)
- [生成前的读取流程](#生成前的读取流程)
- [参考图和结果文件策略](#参考图和结果文件策略)
- [不同阶段的文件最小集合](#不同阶段的文件最小集合)

## 项目根目录

按以下优先级选择根目录：

1. 用户明确提供的项目根目录。
2. 当前任务工作区下的 `director-projects/<project-slug>/`。
3. 如果工作区不可写或路径不明确，先给出 `FILE_REQUEST`，让用户指定目录；不要擅自写入用户主目录或其他磁盘位置。

`<project-slug>` 使用小写字母、数字和连字符，例如 `black-cat-medieval-church`。项目启动时建议创建：

```text
director-projects/<project-slug>/
├── project-state/
│   ├── project-state.yaml
│   ├── decisions.yaml
│   └── changes.yaml
├── project-bible/
│   └── creative-bible__v001.yaml
├── production/
│   ├── crew-plan__v001.yaml
│   └── TASK-001__story-structure__v001.md
├── reviews/
│   ├── director-review__v001.yaml
│   └── CONFLICT-001__visual-time__v001.md
├── deliverables/
│   └── 01_project-positioning__v001.md
├── assets/
│   ├── characters/
│   ├── environments/
│   ├── props/
│   ├── wardrobe/
│   ├── poses/
│   ├── expressions/
│   └── references/
├── acts/
├── scenes/
│   └── SCENE-01/
│       ├── scene.yaml
│       ├── storyboard/
│       ├── prompts/
│       └── outputs/
└── shots/
    └── SHOT-01/
        ├── frame/
        ├── prompts/
        ├── video/
        └── audio/
```

如果用户只想在对话中获得提示词，也必须先告知建议目录；用户可以暂时不创建，状态标记为 `MISSING`，但不能把未保存的内容标记为 `LOCKED`。

## 文件命名格式

统一格式：

```text
<ID>__<用途>__v<三位版本号>.<扩展名>
```

示例：

```text
assets/characters/CHAR-01__front__v001.png
assets/characters/CHAR-01__expression-neutral__v001.png
assets/environments/WORLD-01__wide-day__v001.jpg
assets/props/PROP-01__hero__v001.png
assets/poses/CHAR-01__walking-left-to-right__v001.png
assets/expressions/CHAR-01__looking-at-church__v001.png
scenes/SCENE-01/storyboard/SCENE-01__SHOT-01__frame__v001.png
shots/SHOT-01/prompts/SHOT-01__video__v001.md
shots/SHOT-01/video/SHOT-01__video__v001.mp4
shots/SHOT-01/audio/SHOT-01__sound__v001.wav
project-bible/creative-bible__v001.yaml
production/crew-plan__v001.yaml
production/TASK-001__story-structure__v001.md
reviews/director-review__v001.yaml
reviews/CONFLICT-001__visual-time__v001.md
deliverables/01_project-positioning__v001.md
```

命名规则：

- `<ID>` 必须与状态文件中的 `asset_id`、`scene_id` 或 `shot_id` 完全一致。
- `<用途>` 使用短英文小写词和连字符，例如 `front`、`side`、`wide-day`、`frame`、`video`。
- 版本必须使用三位数字，从 `v001` 开始；修改后递增，不覆盖已锁定版本。
- 图片使用 `.png`、`.jpg` 或 `.webp`；视频使用 `.mp4` 或 `.mov`；音频使用 `.wav` 或 `.mp3`；提示词使用 `.md` 或 `.txt`；状态使用 `.yaml`。
- 不使用 `final`、`latest`、`new`、`好用`、`修改版` 等不稳定名称；版本号就是唯一版本依据。
- 一个文件只服务一个主要用途；同一文件被多个镜头使用时，在状态文件中记录多个 `used_by`，不要复制出不同名字的副本。

## 用户对话中的文件提示

不要说“请上传一些角色素材”。必须给出完整的相对路径和文件名：

```text
请将主角正面参考图放入：
<project-root>/assets/characters/CHAR-01__front__v001.png

用途：保持后续镜头中的脸部、发型和服装一致。
支持格式：png、jpg、webp。
放置后请回复“已放置”，我会重新扫描并读取文件。
```

一次只请求当前步骤真正需要的文件。文件已经存在但命名不符合规则时，先报告实际路径和建议的新名称，不要偷偷移动或覆盖用户文件。

## 生成前的读取流程

每次生成关键帧、视频提示词、声音提示词或场景导出前：

1. 读取三个状态文件，以及当前 `project-bible/creative-bible__v<版本>.yaml`、`production/crew-plan`、未完成任务和最近审核。
2. 使用 `rg --files <project-root>` 获取实际文件列表。
3. 按 ID、用途和版本匹配 `required_file_paths`、任务声明的 `source_inputs` 与 Bible 引用文件。
4. 读取状态、文本和提示词文件；图片、视频、音频使用当前环境可用的查看/媒体检查能力。
5. 将结果写入 `file_index`：`READ`、`CANNOT_READ` 或 `CONFLICT`。
6. 只把 `READ` 且状态为 `READY` 或 `LOCKED` 的文件作为已确认输入。
7. 生成提示词时，在提示词文件开头记录 `Bible 版本`、`任务 ID`、`输入文件`、`读取版本`、`生成时间` 和 `输出文件建议路径`。

若缺少输入文件，返回 `FILE_REQUEST`；若文件内容与锁定事实冲突，返回 `REVISION_REPORT`，暂停生成并请求确认。

## 参考图和结果文件策略

优先级：

1. 已锁定并已读取的本地文件。
2. 用户新增的参考文件。
3. 已存在但未锁定的项目文件。
4. 全新生成提示词。

用户提供参考图时，提示词中明确“基于输入参考图保持哪些内容不变、只修改哪些内容”。用户要求修改已有视觉时，使用新版本号保存结果，例如 `v002`，保留 `v001` 作为历史记录。用户确认后才把新版本状态改为 `LOCKED`。

## 不同阶段的文件最小集合

### 进入人物镜头前

```text
CHAR-01__front__v001.png
CHAR-01__full-body__v001.png
```

缺少侧身、坐姿、行走或特定表情时，不提前要求整套素材；进入对应镜头后即时请求：

```text
CHAR-01__walking-left-to-right__v001.png
CHAR-01__looking-at-church__v001.png
```

### 进入场景前

```text
WORLD-01__wide-day__v001.jpg
WORLD-01__street-to-church__v001.jpg
```

### 进入镜头生成前

```text
SCENE-01__SHOT-01__frame__v001.png
shots/SHOT-01/prompts/SHOT-01__video__v001.md
```

动态生成完成后建议保存：

```text
shots/SHOT-01/video/SHOT-01__video__v001.mp4
```
