# grok-skill

Grok / Grok Build 用 Skills 仓库。

## 安装

### 项目内使用
```bash
# 克隆后复制到项目
cp -r chinese-short-drama <你的项目>/.grok/skills/
```

Windows PowerShell:
```powershell
Copy-Item -Recurse chinese-short-drama <你的项目>\.grok\skills\
```

### 用户全局
```powershell
Copy-Item -Recurse chinese-short-drama $env:USERPROFILE\.grok\skills\
```

## Skills 列表

### `chinese-short-drama`

中文竖屏真人短剧制作规范（Grok Imagine）：

- 角色定妆 ref 锁脸 + 提示词直出视频（非关键帧主流程）
- 对白/配音写进 Imagine 视频提示词生成（禁止后期 TTS）
- 场景环境音写进同一 prompt 原生生成（禁止后期叠环境底噪）
- 生成阶段不烧字幕；后期按片中人声对齐；字幕仅台词、无角色名前缀
- 运镜反幻灯片；转场 xfade；可选 BGM（不可替代环境音）

触发：`/chinese-short-drama`、短剧、竖屏、定妆、配音、环境音、字幕同步等。

```
chinese-short-drama/
├── SKILL.md
└── references/
    ├── shot-list-template.md
    └── sources.md
```