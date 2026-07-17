# 参考来源（完善本 skill 时吸收的要点）

## 外部工业 skill（思想迁移，非绑定其工具）

- [OnlyShot / ai-short-drama-skill](https://github.com/A-cat-with-carrots/OnlyShot)  
  吸收：先分镜图后视频、工业 ref 库、分镜字段（duration/video_mode/首尾帧）、节奏到秒、失败模式沉淀、9:16、审静帧再出片。  
  未绑定：即梦 CLI、积分体系、红果必爆 7 招的硬编码数字（改为对齐本项目创作规范）。

- 知乎等 Seedance/短剧实践文  
  吸收：分镜表管拍什么、参考图管谁出镜、统一风格词；配音/字幕/BGM 后期统一。

## 本环境

- Grok `imagine` skill：镜头思维、6s 优先、单动作运镜、一致性 base→edit、image_to_video 工作流。
- 本项目：`创作规范.md`、`人物档案.md`、用户追加规则（中文默认真源、字幕同步、转场、BGM 淡出、外语例外、字号靠下等）。

## 本项目 EP01 实战踩坑（已写入失败模式）

- 并行 image 序号与角色错位  
- 字幕均分导致不对口  
- 中文路径 ffmpeg subtitles 失败  
- 视频 429 需降并行  
- 大号字幕挡脸  

## 工作流修订（用户明确要求）

- **废弃主路径**：场景/角色合成关键帧 → `image_to_video`  
- **现行主路径**：仅角色定妆 ref + 提示词描述场景/表演/运镜 → `reference_to_video`  
- **对白/配音**：写入 Imagine **视频提示词**生成，**禁止** edge-tts 等后期 TTS 顶对白  
- **字幕**：后期按片中真实人声对齐，禁止按分镜窗估时  
- **运镜**：对白场 static 为主，反平移幻灯片
 
