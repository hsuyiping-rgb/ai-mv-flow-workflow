# 提示词模板与实操避坑指南

## 1. Suno 歌词与曲风标签模板

```text
[Style: Cinematic Winter Ballad, Warm Piano & Strings, Emotional Female Vocal, 72 BPM, Dynamic Build to Chorus]

[Intro]
(Soft solo piano with distant winter wind ambience)

[Verse 1]
<对应前半段冷色调叙事歌词...>

[Pre-Chorus]
<情绪递进、场景过渡歌词...>

[Chorus]
<副歌高潮、暖色调情感爆发歌词...>

[Outro]
(Gentle strings fade out, warm peaceful resolve)
```

---

## 2. 结构化英文摄影提示词公式（用于 Step 3 首帧 & Step 4 转视频）

> **原则**：永远不要直接用口语中文写视频提示词，统一由 Agent 翻译为标准英文摄影指令。

### 通用公式
```text
[Shot Size & Angle], [Subject + Fixed Outfit Anchor], [Single Subtle Micro-Action], [Location Anchor + Color Temperature], [Camera Lens & Depth of Field], [Lighting & Atmosphere], cinematic film grain, natural subtle motion.
```

### 正反例对比

| 维度 | ✗ 容易翻车的口语中文 | ✓ 高稳定度结构化英文 |
| :--- | :--- | :--- |
| **车厢翻书特写** | 老奶奶在雪夜火车上翻开书卷，光线暖一点，拍得有电影感一点 | `Close-up, elderly woman's hands gently resting on an open vintage book, 85mm f/1.4 shallow DOF, soft focus on handwritten pages, warm interior train lamp mixed with cool blue snowy window bokeh, subtle breathing motion.` |
| **街头抬头看雪** | 老奶奶在雪地里走路，抬头看看天上的雪，然后露出微笑转身推门 | `Medium close-up, silver-haired elderly woman in beige chunky knit scarf and dark wool coat, slowly looking up at falling snowflakes with a gentle emotional gaze, cold 6200K winter night street, 50mm f/1.8 shallow DOF, soft streetlight bokeh, subtle motion.` |

---

## 3. 全片冷暖色调弧线参考（Emotional Color Arc）

| 叙事阶段 | 情绪关键词 | 推荐色温 | 典型光影提示词 |
| :--- | :--- | :--- | :--- |
| 开篇 / 独处 | 孤独、回忆、寒冷 | `6500K` | `cold steel blue shadows, overcast winter window light` |
| 启程 / 旅途 | 思念、行进、微光 | `6200K → 4500K` | `cool snowy night exterior, faint warm tungsten interior accents` |
| 关键转折（副歌） | 希望、推门、温暖涌入 | `3200K` | `golden doorway light spilling onto falling snow, warm rim light` |
| 高潮 / 重逢 | 治愈、团聚、归属 | `2700K` | `warm candlelight glow, soft golden bokeh, cozy amber interior` |

---

## 4. 三大实操避坑自检表

1. **单镜动作数 ≤ 1**：检查每个 10 秒视频提示词，确认只含 **1 个轻微动作**（如 `slowly looks up`、`gently rests hand`、`softly smiles`），删除所有连续位移/转身/推门组合动作。
2. **英文摄影参数齐全**：检查是否包含景别（`Close-up` / `Medium shot` / `Wide shot`）、焦段与景深（`85mm f/1.4 shallow DOF`）、色温光影与 `subtle motion`。
3. **文字近景强制虚化**：凡涉及书页、信纸、照片、路牌等小字元素，必须加入 `soft focus, shallow DOF, illegible blurred handwriting`，避免 AI 动态生成文字乱码。
