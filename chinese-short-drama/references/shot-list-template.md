# 分镜表模板（提示词直出视频版）

> 单集目标时长：____ s  
> **禁止**连续 3 镜以上 travel；对白场优先 locked-off / OTS  
> 视频主路径：角色 ref + `reference_to_video`  
> 有 dialogue 的镜头：prompt 必须写入完整中文台词并要求 audible Mandarin 配音（Imagine 生成，非 TTS）

| id | dur | scene_desc | chars | char_refs | action | dialogue | lang | camera | emotion | transition_out | beat |
|----|-----|------------|-------|-----------|--------|----------|------|--------|---------|----------------|------|
| s01 | 6 | 五星酒店入口，夜，水晶灯，红毯，白玫瑰拱门 | 苏念薇 | 01_sunianwei.jpg | 握戒指盒轻声说话 | 苏念薇：妈，今天之后…… | zh | slow lateral tracking left to right | 期待 | dissolve | hook |
| s02 | 6 | 同上，大门前 | 苏念薇 | 01_sunianwei.jpg | 深吸气推门 | （无） | zh | slow push-in to her hand on handle | 紧张 | dissolve | push |
| s03 | 6 | 宴会厅舞台，宾客虚化 | 赵翰宇,苏曼妮 | 04_zhaohanyu,03_sumanni | 挽臂站舞台 | （无） | zh | gentle orbit | 优越 | hard | twist |

## camera 自检

列出本集所有 camera 值，确认：

- [ ] 无单一类型占比过高  
- [ ] 相邻两镜 camera 类型不同（正反打 static 可例外，但需穿插 reaction）  
- [ ] 每条都能写进视频 prompt 的一句话运镜  
