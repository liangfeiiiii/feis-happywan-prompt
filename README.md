# feis-happywan-prompt

**非叔 HappyWan 45 秒长视频与全能参考提示词技能（Agent Skill）**

把一句大白话创意、定妆照参考图、电商详情长图或视频编辑指令，直接转化成适用于 **HappyWan** 视频生成大模型的 2–45 秒结构化中文提示词，同步附带推荐生成参数与防踩坑检查。

---

## 核心能力

- **45 秒单次直出短剧分镜**：自动设计前 3 秒强钩子、0.1 秒级时间轴分镜、过肩正反打（OTS）与多景别切换，解决长视频后半段崩脸、全程站桩中景、人物跳轴的问题。
- **全能参考与内容理解**：规范最多 70 个素材（图/视频/音频）的 `@素材` 绑定写法，明确排除无关背景或宫格边界，支持 8:1 电商详情长图、说明书转讲解视频。
- **精准时序视频编辑**：按时间戳、镜头号或画面事件精准控画，自动带出必填参数（时长 `-1` + 宽高比 `adaptive`）。
- **文戏微表情 / 武戏受力反馈 / 三轨声音**：内置 12 种特殊运镜、物理激发词、多方言与 `「台词」` / `{音效}` / `「<语气词>」` 专用语法，严控中文台词密度在 `<= 10 字/秒`。

---

## 快速安装

### 方式一：通过 `skills` CLI 一键安装（推荐）

```bash
npx --yes skills@latest add "https://github.com/liangfeiiiii/feis-happywan-prompt" --yes
```

### 方式二：发给你的 AI 助手自动安装

把下面这句话直接发给支持 Agent Skills 的 AI 助手（Antigravity / Claude Code / Cursor 等）：

```text
帮我安装非叔的 HappyWan 提示词技能 feis-happywan-prompt，仓库地址是 https://github.com/liangfeiiiii/feis-happywan-prompt
```

### 方式三：手动克隆

```bash
git clone https://github.com/liangfeiiiii/feis-happywan-prompt.git
```

将本仓库目录放入你的 AI 助手全局 `skills/` 目录即可自动加载。

---

## 怎么用

装好之后，直接把你的需求发给 AI 助手即可触发，例如：

- **拍 45 秒短剧**：`用 HappyWan 写一段 45 秒雪夜宫斗戏，参考这张女主定妆照，前 3 秒要有钩子，对白用过肩正反打，景别丰富一点`
- **电商长图转带货视频**：`我有张 8:1 商品详情长图，帮我写成 HappyWan 30 秒实拍带货视频提示词`
- **实拍视频加特效编辑**：`帮我写一段 HappyWan 视频编辑提示词，保留原雨夜窗景，第 6 到 14 秒在窗外加一条机械臂滑过玻璃`

---

## 仓库结构

```text
feis-happywan-prompt/
├── SKILL.md                              # 核心技能指令、顶层公式与红线自检
├── README.md                             # 项目说明与安装指南
├── LICENSE                               # MIT 开源协议
└── references/
    ├── camera-and-audio-vocab.md         # 运镜词表、武戏激发词、方言三轨声音与排错表
    └── examples.md                       # 已实测 45 秒宫斗戏、电商长图与视频编辑范例
```

---

## 开源协议

MIT License
