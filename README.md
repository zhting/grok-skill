# grok-skill

Grok / Grok Build 用 Skills 仓库。

## 安装

### 项目内
```powershell
Copy-Item -Recurse chinese-short-drama <项目>\.grok\skills\
```

### 用户全局
```powershell
Copy-Item -Recurse chinese-short-drama $env:USERPROFILE\.grok\skills\
```

## Skills

### `chinese-short-drama`

中文竖屏真人短剧（Grok Imagine）：

- 角色定妆 ref + 提示词直出视频（非关键帧主流程）
- 对白/配音写进 Imagine 提示词（禁止后期 TTS）
- 场景环境音写进同一 prompt 原生生成（**禁止后期叠环境底噪**）
- 生成阶段不烧字幕；后期按片中人声对齐；**字幕仅台词、无角色名**
- **故事板**：识别台词/人物/**场景**/**镜头**；成片严格 **1→N 格序**；按时长需要紧凑裁剪，不灌水
- 运镜反幻灯片；转场 xfade（梗图可硬切）

```
chinese-short-drama/
├── SKILL.md
└── references/
    ├── shot-list-template.md
    └── sources.md
```