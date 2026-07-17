---
name: chinese-short-drama
description: >
  中文竖屏真人短剧全流程（Grok Imagine）：角色定妆锁脸、分镜表驱动、角色参考图+提示词直出场景视频，
  对白配音与场景环境音均写进同一 Imagine 视频提示词一次生成；禁止后期 TTS、禁止后期叠环境底噪；
  故事板须识别台词/人物/场景/镜头且严格按格序；成片按时长需要紧凑剪，不灌水。Triggers: 短剧、故事板、分镜图、环境音、配音、字幕、/chinese-short-drama、9:16。
metadata:
  short-description: "Imagine 短剧：故事板识景识镜、原生对白环境音、紧凑成片"
---

# 中文竖屏短剧制作 Skill（Grok Imagine）

剧本驱动的**真人写实**竖屏短剧规范。默认 **9:16**。工具以 **Grok Imagine** 为准。

## 出片总原则

| 禁止 | 必须 |
|------|------|
| 关键帧流水线再 `image_to_video` 作主路径 | **角色定妆 ref + 提示词** 直出视频 |
| **后期 edge-tts / 外挂 TTS 当对白** | **对白写入视频 prompt**，由 **Imagine 生成配音** |
| **后期叠环境底噪 / 假嘈杂 / 合成粉红噪声当环境音** | **环境音写入同一 Imagine prompt 原生生成**；干声则加强 prompt **重渲** |
| 按镜头窗瞎贴字幕 | 字幕对齐**片中听得见的对白** |
| 连续 travel 幻灯片运镜 | 对白场以 **static/OTS** 为主 + 人物说话表演 |

**主生成**：`reference_to_video`  
- `images`：仅本镜**角色**定妆（2–7 张）  
- `prompt`：场景 + 表演 + **中文对白配音** + **场景环境音** + 运镜 + 光影（**一条 prompt 出声画**）  
- `aspect_ratio`：`9:16`；时长 6 或 10  
- **画面不加字幕**；**声音：对白 + 环境音均在生成时写入 prompt**

---

## 工具链

| 步骤 | 工具 |
|------|------|
| 角色定妆 | `image_gen` / `image_edit` |
| **分镜视频 + 对白配音 + 环境音** | **`reference_to_video`（主）**：同一 prompt 内写画面、中文台词配音、**场景环境音** |
| 转场 / 可选 BGM / 烧字幕 | `ffmpeg`；**禁止**后期叠环境底噪 |
| 剧情人设 | 项目剧本、`人物档案.md`、`创作规范.md` |

**明确：本 skill 不使用 edge-tts / 系统 TTS 生成角色对白。** 对白音轨来自 Imagine 视频生成。

---

## 一、核心硬性要求

### 1. 语言：默认全中文（剧本要求时可例外）

- 对白、旁白、字幕默认中文  
- **例外**：剧本明确要求说外语 → prompt 写该语言台词 + 对应配音；字幕用该语言（可加中文译）  
- 未写明的外语不得自加  

### 2. 对白配音：写进 Imagine 提示词（非 TTS）

有台词的镜头，prompt **必须**包含：

1. 说话人是谁  
2. **完整中文台词原文**（与剧本一致，可略标语气）  
3. 明确要求：**audible Chinese dialogue / spoken Chinese line / character says: "……"**  
4. 口型与说话同步：`mouth moving in sync with the Chinese speech`  
5. 可选音色：年轻女声/冷感男声等（服务角色，不写英文字幕）

**环境音：仅允许 Imagine 原生生成（禁止后期叠底噪）**

- **责任划分**：剧本通常只点明特殊音效/群杂；**不负责写满环境设计**。成片干、空 → **skill / 提示词执行问题**。
- **强制**：环境音与画面、对白写在 **同一条** `reference_to_video` / `image_to_video` 提示词中，由 **Imagine 一次生成**。
- **禁止**：
  - 后期 ffmpeg / 素材库 / 合成粉红噪声等 **叠环境轨、假底噪、假嘈杂**
  - 「干声出片 + 后期补 ambience」当交付方案  
  - 用 BGM 冒充场景环境音（BGM 可选，**不能替代**宴会/医院/天台等环境声）
- **听检不过（对白间隙静音/干声）→ 必须改写加强 Audio 句后重渲该镜**，不得后期糊弄。
- prompt 须 **单独、靠前、可执行** 地写环境声（建议整句强调 continuous / throughout the shot / between and under dialogue），例如：
  - 宴会厅：`IMPORTANT AUDIO: throughout the entire clip there is continuous realistic luxury banquet hall ambient sound — distant multi-person chatter, soft laughter, glass and cutlery clinks, muffled crowd walla, airy ballroom room tone — clearly audible under and between the spoken lines, never silent gaps, ambience softer than the main dialogue.`
  - 医院：`IMPORTANT AUDIO: continuous hospital corridor ambience throughout — fluorescent hum, distant footsteps, soft PA murmur, HVAC tone — audible under dialogue, no silent dry track.`
  - 天台：`IMPORTANT AUDIO: continuous night rooftop ambience throughout — wind, distant city traffic, low urban hum — audible under dialogue.`
- 对白镜：环境音 **低于人声** 但仍 **句间可闻**；无对白镜：环境音可更明显。

### 3. 字幕与片中对白同步

- 生成阶段：**不烧字幕**（`no text, no subtitles, no watermark`）  
- 后期 SRT：  
  - **听**分镜/母版中的实际人声起止再标时间  
  - 或对成片/分镜音轨做 **中文 ASR** 后与剧本校对  
  - **禁止**仅按分镜 0–6s 均分估时  
- **字幕正文只显示台词，不显示说话角色名**  
  - ✅ 正确：`对不起。我和曼妮……是真心的。`  
  - ❌ 错误：`赵翰宇：对不起。我和曼妮……是真心的。`  
  - 角色归属写在 `SHOT_LIST.dialogue` / 内部台本即可，**不进画面字幕**  
- 字幕文本 = 剧本台词原文（与 prompt 中写入的台词一致）；听感若漏字/错词 → 重渲视频，不硬改成「听不到的字幕」  

### 4. 台词完整

- 剧本关键句必须在对应镜的 **prompt 里写出** 并生成可听配音  
- 无声 / 错语言 / 完全不对词 → 重生成  

### 5. 字幕视觉（定稿）

- 靠下居中，电影字幕略大  
- **仅台词正文**，无 `角色名：` 前缀  
- 720×1280 烧录样式：

```
FontName=Microsoft YaHei,FontSize=11,PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,BackColour=&H00000000,BorderStyle=1,Outline=1,Shadow=0,MarginV=32,MarginL=60,MarginR=60,Alignment=2
```

### 6. 画幅与风格

9:16；真人写实；服从项目创作规范。

### 7. 分镜衔接

正式成片禁止全程硬切；默认 xfade 0.3–0.6s；换场必有过渡。

### 8. BGM

- 可用后期 ffmpeg 铺贯穿 BGM（音量低于对白，duck）  
- 或在 prompt 中要求轻环境/音乐底（勿盖过人声）  
- 镜末 0.5–1.0s fade out；下镜 fade in；禁止硬切换曲  
- **BGM 不能替代对白**；对白必须来自 Imagine 配音  

### 9. 角色一致性

仅角色定妆 ref 锁脸；跨集复用；禁止每集重抽脸。

### 10. 禁止平移幻灯片运镜

- 剧本通常不写运镜（正常）；幻灯片感 → **分镜/执行问题**  
- 对白场 **≥50%** 为 locked-off / OTS / reaction CU  
- 禁止 3 镜以上连续 travel（pan/truck/orbit/dolly/push/pull）  
- 对白镜优先：`locked-off` + 说话表演 + 可听中文台词  

### 11. 场景写进 prompt

环境/光/调度用文字描述，不靠场景关键帧主流程。

---

## 二、运镜配额（反幻灯片）

**稳机位（对白主用）**：locked-off static speaking / OTS / tight CU / static two-shot  

**运动镜头（≤40% 全片；对白场 ≤30%）**：push / pull / truck 建场 / follow / orbit 少用  

编排：换场 1 条 travel → 立刻 static 对白链（A 说 → B 反应 → B 说）。

---

## 三、默认参数

| 项 | 默认 |
|----|------|
| 画幅 | 9:16 |
| 生成时长 | Imagine 仅 **6 或 10**；**成片时长按剧情需要**，不灌水到整数 10 秒 |
| 对白节奏 | prompt 要求 **fast / brisk short-drama delivery**，一句说完即切 |
| 视频 | `reference_to_video` |
| 对白 | **Imagine 提示词内生成配音** |
| 字幕 | 后期按人声对齐；**仅台词无角色名** |
| 并行 | 1–2 路；**生成后立刻按格序落盘命名**，防错序 |

---

## 三点五、故事板 / 分镜图输入（强制）

用户给出**故事板、四格/多格分镜、带字截图**时，**不得只读台词和脸**。

### 1. 逐格识别（按从左到右、从上到下，或用户编号 1→N）

对**每一格**写入 `SHOT_LIST`，字段至少：

| 字段 | 识别内容 |
|------|----------|
| `panel` | 格号 1…N（成片顺序**必须等于**此序号） |
| `chars` | 出镜人物（外貌、服装、站位） |
| `scene_desc` | **画面场景**（地点、陈设、光、背景人物） |
| `camera` | **镜头**（景别：CU/MCU/WS；角度；是否手持/固定/过肩等） |
| `action` | 动作与表情 |
| `dialogue` | 格内字幕/台词原文（无则写「无」） |
| `audio_amb` | 该场景环境音描述（写入生成 prompt） |

**禁止**只抄台词、忽略场景与镜头语言。

### 2. 顺序门禁

- 成片拼接顺序 = 故事板格序 **1→2→…→N**  
- **禁止**因并行生成、ASR 听感、文件序号把格序打乱  
- 每生成完一镜，**立刻**保存为 `p01.mp4` / `p02.mp4`…（对应 panel），再开下一镜  
- 交付前目检：p01 画面=第1格人物/场景，p02=第2格…  

### 3. 节奏：按需要的长度，不灌水

- Imagine 单段只能 6/10s → 生成后用 ffmpeg **紧凑裁剪**：从开口前 0.1s 裁到句末后 0.15–0.25s（动作镜裁到动作完成）  
- **成片总长 = 各格有效节拍之和**（梗图四格常见 **6–9 秒** 即可），**不要**为凑 10 秒强行留空镜  
- prompt 对白加：**brisk / fast short-drama pace, say the line quickly in one breath, no long pause**  
- 一句一格；格间转场用 **硬切或极短 xfade≤0.2s**（梗图节奏优先，可硬切）  

### 4. 故事板定妆

- 从**对应格** `image_edit` 裁切人物作 ref（锁该格身份）  
- 场景以 `scene_desc` 写进 prompt；可用故事板格作构图参考，但角色一致性仍以人物 ref 为主  

---

## 四、标准工作流

```
Phase 0  读剧本 或 故事板逐格识别（台词+人物+场景+镜头+顺序）
Phase 1  角色定妆 ref
Phase 2  分镜表（含 panel 序、scene、camera、dialogue、紧凑 trim 计划）
Phase 3  按 panel 序逐镜/可控并行生成；立刻 pNN 命名
Phase 4  画面+听检；错序/错人/干声 → 重渲
Phase 5  按人声标 SRT；紧凑裁剪；按 1→N 拼接
Phase 6  烧录字幕
Phase 7  交付听检（顺序=故事板；时长不灌水）
```

### Phase 0–2

- 剧本向：台词表、定妆、`SHOT_LIST`  
- 故事板向：先完成「三点五」识别表，再定妆与生成

### Phase 3 · 视频 + 配音（核心）

#### Prompt 结构（对白镜必用）

```
Vertical 9:16 photorealistic Chinese short drama.
Keep exact face/identity of the character(s) from the reference image(s).
Setting: [场景、夜/日、光、陈设].
Action: [谁] is speaking clearly in Mandarin Chinese to [对象], mouth moving in sync with speech.
Spoken Chinese dialogue (must be audible): "[剧本台词原文]"
Voice: [年轻女性温柔 / 冷感成年男声 / …], clear and natural.
IMPORTANT AUDIO: continuous realistic [luxury banquet hall walla and glass clinks / hospital corridor hum and footsteps / night wind and distant traffic] throughout the entire shot, clearly audible under and BETWEEN dialogue lines, never silent gaps or dry studio silence; ambience softer than the main spoken lines but always present.
Camera: [locked-off static medium shot / OTS / … — 对白优先固定机位].
Mood: [情绪]. Live-action.
No on-screen text, no subtitles, no watermark, no English words on screen.
```

**要点**

- 台词用 **中文引号完整写出**，不要只写「她在说话」  
- 明确 **audible Mandarin dialogue**  
- **环境音用 IMPORTANT AUDIO 整句强调 continuous / throughout / between dialogue / never silent**（靠前写、写具体声源）  
- **禁止**依赖后期叠噪  
- 画面仍 `no subtitles`  
- 一镜一句或半句；长句用 10s  

#### 无对白镜

```
IMPORTANT AUDIO: rich continuous ambient sound of [宴会厅宾客与杯盏 / 夜风与城市 / 医院走廊] throughout the whole clip, clearly audible, not silent.
... no dialogue.
Camera: [...]
No subtitles, no on-screen text.
```

### Phase 4 · QC

| 检查 | 不合格 |
|------|--------|
| 听不到中文台词 / 明显外文乱讲 | 加强 Spoken Chinese dialogue 句，重渲 |
| 干声、句间静音、无场景环境音 | **加强 IMPORTANT AUDIO 后重渲**；禁止后期叠噪交付 |
| 脸漂移 | 加强 ref 重渲 |
| 连续 travel 幻灯片 | 改 camera 为 static 重渲 |
| 画面烧了字幕 | 重渲（prompt 强调 no subtitles） |

### Phase 5 · 字幕时间轴 + 拼接

1. 逐镜 **播放音轨**，记下每句人声 `t_start`–`t_end`（镜内时间）  
2. 或 ASR 后再人工与剧本对齐  
3. 写成 SRT（全局时间码 = 转场后的母版时间；**正文仅台词，无角色名**）  
4. xfade 转场 + 音轨 acrossfade / 镜末淡出  
5. 可选后期 BGM（duck 对白；**不得**当环境音替代）  
6. 输出 `EPXX_no_subs.mp4`（Imagine 原生对白 + 原生环境音，无烧字幕）  

### Phase 6 · 烧录

- 样式见硬性要求 5  
- **听检**：听到的字与字幕同时出现  

### Phase 7 · 交付

```
assets/characters/
assets/EPXX_no_subs.mp4
assets/EPXX_with_subs.mp4
assets/EPXX_subs.srt
epXX/SHOT_LIST.md  clips/  output/
```

---

## 五、交付前清单

- [ ] 对白镜 prompt 含**完整中文台词** + audible 配音要求  
- [ ] 成片听得到中文对白（非 TTS 外挂）  
- [ ] 有场景匹配的 **Imagine 原生环境音**（句间可闻）；**未**后期叠噪  
- [ ] prompt 含 **IMPORTANT AUDIO** 强化句  
- [ ] 字幕与听到的对白起止一致；**字幕无角色名前缀**  
- [ ] 无大段死寂（环境声 + 可选 BGM）  
- [ ] 对白场 static 占比达标  
- [ ] 未使用 edge-tts 等替代 Imagine 对白  

---

## 六、失败模式

| 问题 | 纠正 |
|------|------|
| 无声对白 | prompt 写明 Spoken Chinese dialogue: "原文" + audible + mouth sync，重渲 |
| 干声、无环境底噪 | 强化 IMPORTANT AUDIO（continuous / between dialogue / never silent）**重渲**；**禁止**后期叠噪 |
| 用 TTS 顶对白 | **禁止**；删除 TTS 轨，重走 Imagine 配音 |
| 字幕对不上 | 按片中人声重标 SRT，勿按分镜窗估时 |
| 平移幻灯片 | 对白改 locked-off，减少 travel |
| 画面英文/乱码字 | no English on screen；重渲 |
| 关键帧主流程 | 改回 reference_to_video + 角色 ref |
| 故事板成片顺序错乱 | 按 panel 1→N 落盘 p01…；禁止靠 ASR 重排 |
| 只识台词不识场景/镜头 | 补 scene_desc + camera 后重渲 |
| 节奏拖沓灌水到 10s | 紧凑裁剪到句末；prompt 要求 brisk 语速 |

---

## 七、剧本 vs Skill 责任（便于排查）

| 现象 | 主因 |
|------|------|
| 剧本没有运镜指示 | **正常**；运镜由 skill/分镜表写 |
| 成片像幻灯片平移 | **Skill/分镜执行**：travel 过多、对白未用 static |
| 无人物台词声 | **Skill/提示词**：未把台词写入 prompt 要配音；勿怪剧本（剧本有词） |
| 无酒店/医院等环境底噪 | **Skill/提示词**：须加强 Imagine Audio 句并重渲；**禁止**后期假底噪 |
| 字幕不对嘴/不对时 | **Skill/后期**：未按片中人声标轴；或生成时未产出对白却估了字幕 |

---

## 八、触发后默认行为

1. 若输入是**故事板**：先逐格识别台词/人物/**场景**/**镜头** → 定妆 → **严格 1→N 顺序**生成 → 紧凑裁剪成片（不灌水）  
2. 若输入是**剧本**：定妆 → 分镜 → Imagine（对白+环境音）→ 听检重渲 → 按人声 SRT → 转场 → 烧字幕  
3. **禁止** edge-tts 对白；**禁止**后期叠环境底噪；**禁止**故事板乱序；**禁止**无必要拉长到 10 秒  

用户说「做第 N 集 / 按故事板生成」时按本 skill 执行。
