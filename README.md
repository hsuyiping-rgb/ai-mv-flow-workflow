# ai-mv-flow-workflow

一个面向 **Antigravity / AI Agent** 的可复用技能（Skill），将「**Suno MCP 出歌 + 自动对词分镜 + Google Flow 0 点固定底图与静态首帧 + Omni 1.1 Flash 10 秒视频 + 1080p 自动放大下载 + 卡点剪辑**」封装为标准化五步产线。

> 灵感与实测数据参考：[AI造物所《Gemini 4 Neon 实测：不到 2 小时，360 点做出电影级 AI MV？》](https://youtu.be/xNtzt49D3l8)

---

## 核心亮点

- **极低点数成本**：24 个 1080p 连续剧情镜头（5 分钟 MV）实测仅消耗 **360 点**（生图全 0 点 + `Omni 1.1 Flash` 720p·10s 15 点×24 + Pro 会员 1080p 放大 0 点）。
- **彻底解决换脸与穿帮**：通过固定「人物定妆图」与「核心场地底图」双锚点，全片挂载同一批参考图。
- **把试错前置在 0 点阶段**：先画完 24 张 0 点静态首帧图并人工审核，满意再统一转视频，一次成片率拉满。
- **人机分工清晰**：AI 跑全流程，人只在 **定歌 / 审首帧图 / 终剪成片** 三个节点做审美把关。
- **内置三大实操避坑规范**：10 秒单一微动作、结构化英文摄影提示词、信纸/书页浅景深防乱码。

---

## 目录结构

```text
ai-mv-flow-workflow/
├── SKILL.md                           # 主技能指令（五步 SOP + 点数规则 + 验证清单）
├── references/
│   ├── prompt-templates.md            # Suno 标签模板、英文摄影提示词公式、冷暖色温弧线与避坑自检表
│   └── storyboard-template.md         # 24 镜分镜表、固定资产清单与 360 点预算核算表
└── README.md
```

---

## 安装与使用（Antigravity）

### 方式一：全局安装（推荐，所有项目可用）
```bash
git clone https://github.com/hsuyiping-rgb/ai-mv-flow-workflow.git ~/.agents/skills/ai-mv-flow-workflow
```

### 方式二：单项目安装
```bash
git clone https://github.com/hsuyiping-rgb/ai-mv-flow-workflow.git .agents/skills/ai-mv-flow-workflow
```

### 触发方式
安装完成后，在对话中直接说例如：
- 「帮我做一支 5 分钟的电影级 AI MV」
- 「用 Suno + Google Flow 工作流生成 MV 分镜和首帧提示词」
- 「制作连续剧情短片，先定人物和场地底图」

Agent 会自动加载本技能并按五步流程引导与执行。
