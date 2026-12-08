<div align="center">

# 非叔 HappyWan 提示词专家 · feis-happywan-prompt

> *把一句大白话、定妆照参考图、8:1 电商长图或视频编辑指令，直接写成 2 至 45 秒不崩脸、不跳轴的 HappyWan 结构化中文提示词*

[![在线画廊](https://img.shields.io/badge/在线画廊-Live%20Demo-2997FF)](https://liangfeiiiii.github.io/feis-happywan-prompt/)
[![Agent Skill](https://img.shields.io/badge/AI-Agent%20Skill-1D1D1F)](SKILL.md)
[![45s Video](https://img.shields.io/badge/单次直出-2--45秒分镜-D4A853)](#真实首帧画廊)
[![Omni Ref](https://img.shields.io/badge/全能参考-最多70素材-30D158)](#八大高频场景路由)
[![License](https://img.shields.io/badge/License-MIT-FF8C00)](LICENSE)

<br>

**不用背 3 万字官方文档，不用自己盯 0.1 秒时间轴，也不会漏掉 `-1` 和 `adaptive` 这些硬参数。**

本技能完整研读 [HappyWan 官方模型使用指南](https://alidocs.dingtalk.com/i/nodes/gvNG4YZ7Jnxop15OCoMx7Ye7W2LD0oRE?utm_scene=team_space) 并结合实测沉淀。你只要像聊天一样丢过来一句创意或几张素材，AI Agent 会自动匹配任务模式、设计前 3 秒钩子与多景别正反打、控制中文台词密度，直接交付可一键复制进 HappyWan 的完整中文提示词与推荐参数。

[真实首帧画廊](#真实首帧画廊) · [八大高频场景路由](#八大高频场景路由) · [五大防翻车铁律](#五大防翻车铁律) · [交给 AI Agent（推荐）](#交给-ai-agent推荐) · [官方参考来源](#官方参考来源) · [项目结构](#项目结构) · [许可证](#许可证)

</div>

---

## 真实首帧画廊

<p align="center">
  <a href="https://liangfeiiiii.github.io/feis-happywan-prompt/" target="_blank">
    <img src="assets/gallery-hero.png" alt="非叔 HappyWan 提示词 · 16 组真实视频首帧斜向瀑布流画廊" width="100%" />
  </a>
  <br />
  <sub><a href="https://liangfeiiiii.github.io/feis-happywan-prompt/" target="_blank">点击上方瀑布流画廊，进入在线交互展厅按分类筛选 16 组真实视频首帧并一键复制提示词 ↗</a></sub>
</p>

以下 8 套核心实战范例均配 **HappyWan 官方演示视频真实首帧封面**，点击任意画面即可直达完整可复制提示词（含“用户大白话输入 → 推荐参数 → 完整中文提示词 → 防翻车拆解”）：

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="examples/01-palace-drama-45s.md">
        <img src="assets/posters/01-palace-night.jpg" alt="01 45秒雪夜宫斗短剧直出" width="100%" />
      </a>
      <br />
      <strong>01 · 45 秒雪夜宫斗短剧《雪夜安神汤》</strong>
      <br />
      <sub>45s · 1080P · 已实测通过 · 过肩正反打与多宫格去底排雷</sub>
      <br />
      <a href="examples/01-palace-drama-45s.md">查看完整 45 秒分镜提示词 ↗</a>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="examples/02-wuxia-duel-30s.md">
        <img src="assets/posters/02-wuxia-reed.jpg" alt="02 30秒芦苇湖岸冷兵器1v1武戏" width="100%" />
      </a>
      <br />
      <strong>02 · 30 秒芦苇湖岸冷兵器 1v1 武戏</strong>
      <br />
      <sub>30s · 1080P · 物理激发词 · 7 镜头受力反馈零光效纯写实</sub>
      <br />
      <a href="examples/02-wuxia-duel-30s.md">查看完整武戏动作提示词 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="examples/03-cantonese-cafe-45s.md">
        <img src="assets/posters/03-cantonese-cafe.jpg" alt="03 45秒粤语茶餐厅分手喜剧" width="100%" />
      </a>
      <br />
      <strong>03 · 45 秒粤语茶餐厅分手喜剧《照舊》</strong>
      <br />
      <sub>45s · 1080P · 地道粤语字直写 · 零配乐自然口型同步</sub>
      <br />
      <a href="examples/03-cantonese-cafe-45s.md">查看完整方言生活剧提示词 ↗</a>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="examples/04-ecommerce-long-image-30s.md">
        <img src="assets/posters/04-ecommerce-coffee.jpg" alt="04 8比1电商详情长图转带货广告" width="100%" />
      </a>
      <br />
      <strong>04 · 8:1 电商详情长图转 30 秒带货广告</strong>
      <br />
      <sub>30s · 1080P · 9:16 · 单张长图理解还原卖点并剔除促销贴纸</sub>
      <br />
      <a href="examples/04-ecommerce-long-image-30s.md">查看完整电商与说明书模板 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="examples/05-omni-ref-mashup.md">
        <img src="assets/posters/05-nebula-tech.jpg" alt="05 全能参考多图局部拼合与科技广告" width="100%" />
      </a>
      <br />
      <strong>05 · 全能参考多图局部拼合 & 科技概念广告</strong>
      <br />
      <sub>15–45s · 最多 70 素材 · 精准截取局部人脸/外套/道具/Logo/字体</sub>
      <br />
      <a href="examples/05-omni-ref-mashup.md">查看完整多图拼装与复用公式 ↗</a>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="examples/06-video-edit-tentacle.md">
        <img src="assets/posters/06-octopus-vfx.jpg" alt="06 精准时序视频编辑与巨型特效遮挡" width="100%" />
      </a>
      <br />
      <strong>06 · 精准时序视频编辑：巨型特效 & 3 段调色</strong>
      <br />
      <sub>时长 <code>-1</code> + <code>adaptive</code>（必设） · 0.1s 控画与真实物理遮挡</sub>
      <br />
      <a href="examples/06-video-edit-tentacle.md">查看完整时序编辑与调色模板 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="examples/07-wool-felt-stopmotion-45s.md">
        <img src="assets/posters/07-wool-sheep.jpg" alt="07 45秒羊毛毡定格动画天文台小绵羊" width="100%" />
      </a>
      <br />
      <strong>07 · 45 秒羊毛毡定格动画《天文台小绵羊》</strong>
      <br />
      <sub>45s · 1080P · 12fps 抽帧手工质感 · 内置 12 组非写实风格</sub>
      <br />
      <a href="examples/07-wool-felt-stopmotion-45s.md">查看完整非写实定格提示词 ↗</a>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="examples/08-multi-clip-restyle.md">
        <img src="assets/posters/08-swan-dancers.jpg" alt="08 多角色全身替换多段串联与剧情重塑" width="100%" />
      </a>
      <br />
      <strong>08 · 全身换角、双向延长、多段串联与剧情重塑</strong>
      <br />
      <sub><code>adaptive</code> · 逐帧动作贴合 · 5 段废片按爆款节奏一键串联</sub>
      <br />
      <a href="examples/08-multi-clip-restyle.md">查看 4 组续写与改剧情公式 ↗</a>
    </td>
  </tr>
</table>

### 更多风格、运镜与特效实拍首帧墙

除了上面 8 篇长范例，本技能还完整内置了 12 种特殊运镜、12 组非写实风格、0.01s 时序演化与材质迁移词表（完整触发词见 [references/camera-and-audio-vocab.md](references/camera-and-audio-vocab.md)）：

<table>
  <tr>
    <td width="25%" align="center">
      <img src="assets/posters/09-origami-fox.jpg" alt="折纸狐狸与梵高星夜时序演化" width="100%" /><br />
      <sub><b>折纸与星夜演化</b><br />0.01s 时序编辑</sub>
    </td>
    <td width="25%" align="center">
      <img src="assets/posters/10-selective-color.jpg" alt="三段式黑白彩色选择性调色" width="100%" /><br />
      <sub><b>三段选择性调色</b><br />黑白 / 全彩切换</sub>
    </td>
    <td width="25%" align="center">
      <img src="assets/posters/11-hero-flame.jpg" alt="迈克尔贝英雄镜头" width="100%" /><br />
      <sub><b>迈克尔贝英雄镜头</b><br />12 种特殊运镜</sub>
    </td>
    <td width="25%" align="center">
      <img src="assets/posters/16-material-dress.jpg" alt="碎花布料材质纹理迁移" width="100%" /><br />
      <sub><b>材质纹理迁移</b><br />跨品类布料复刻</sub>
    </td>
  </tr>
  <tr>
    <td width="25%" align="center">
      <img src="assets/posters/12-watercolor-bear.jpg" alt="水彩手绘童话绘本" width="100%" /><br />
      <sub><b>水彩童话绘本</b><br />柔和手绘笔触</sub>
    </td>
    <td width="25%" align="center">
      <img src="assets/posters/13-ink-warrior.jpg" alt="国风手绘粗犷墨迹勾线" width="100%" /><br />
      <sub><b>国风粗犷墨迹</b><br />2D 逐格停顿感</sub>
    </td>
    <td width="25%" align="center">
      <img src="assets/posters/14-anime-lantern.jpg" alt="经典日漫赛璐璐夜市灯会" width="100%" /><br />
      <sub><b>经典日漫赛璐璐</b><br />硬边复古光影</sub>
    </td>
    <td width="25%" align="center">
      <img src="assets/posters/15-felt-monkey.jpg" alt="抽帧羊毛毡复古电脑小猴" width="100%" /><br />
      <sub><b>抽帧羊毛毡质感</b><br />微缩定格动画</sub>
    </td>
  </tr>
</table>

---

## 八大高频场景路由

你不需要记术语，直接把原始想法或素材丢给 AI Agent，技能会自动判断场景并套用对应的分镜公式和参数红线：

| 你丢过来什么素材或需求 | Agent 自动帮你做什么 | 实战范例 |
|---|---|---|
| 一句剧情点子 + 人物四宫格定妆照 | 设计前 3 秒钩子、0.1s 时间轴、180° 轴线过肩正反打，自动排掉宫格灰底 | [01 雪夜宫斗](examples/01-palace-drama-45s.md) |
| 武侠打斗、追逐、冷兵器 1v1 动作戏 | 注入物理激发词与三层受力反馈（人物/兵器/环境），编排快慢长短镜 | [02 芦苇武戏](examples/02-wuxia-duel-30s.md) |
| 粤语、川渝、东北、上海话或三语对白 | 按方言规范直写地道方言字与俚语，严控 `<= 10 字/秒` 并保口型同步 | [03 粤语茶餐厅](examples/03-cantonese-cafe-45s.md) |
| 8:1 电商详情长图、产品说明书、科普海报 | 深度提取结构与卖点，自动排除原图促销贴纸、价格角标与平面排版 | [04 电商长图](examples/04-ecommerce-long-image-30s.md) |
| 多张参考图想拼人脸、衣服、道具、Logo 或字体 | 成对写明“要什么 + 不要什么”，精准锚定多人图中的局部目标 | [05 全能参考](examples/05-omni-ref-mashup.md) |
| 实拍视频想在某几秒加特效、换角、局部调色或改运镜 | 按 0.1s 时间戳绑定变化并写清遮挡关系，强制锁定 `-1` 和 `adaptive` | [06 时序编辑](examples/06-video-edit-tentacle.md) |
| 羊毛毡、国风手绘、赛璐璐、折纸、绘本等非写实片 | 风格词置首 + 手工物理材质 + 抽帧停顿感，防止动画被拍成写实真人 | [07 羊毛毡定格](examples/07-wool-felt-stopmotion-45s.md) |
| 多段零散视频想串联、双向延长或改写故事后半段 | 自动套用宫格像素锁定、爆款节奏/BGM 复刻或 `（剧情重塑）` 专用语法 | [08 串联与重塑](examples/08-multi-clip-restyle.md) |

---

## 五大防翻车铁律

本技能直接把 HappyWan 最容易翻车的 5 类问题写进了交付前强制自检清单（完整词表与 8 类排错手册见 [references/camera-and-audio-vocab.md](references/camera-and-audio-vocab.md)）：

1. **多宫格定妆照必须显式去底**：上传四宫格、三视图或棚拍图时，明确声明“仅提取人物与服饰，严禁保留四宫格拼图排版、分割线和灰色棚拍背景”。
2. **先立固定空间参照物，守住 180° 轴线**：少写会随镜头反转的“画面左边/右边”，改用门窗、茶案、炭盆等静态参照物定死两人相对位置，正反打绝不跳轴。
3. **前 3 秒强钩子与景别错开**：拒绝 45 秒全程站桩中景。开头 3 秒用微距动作或强冲突音效抓人，中段交替穿插过肩近景、极近微表情、手部细节与全景收尾。
4. **中文台词密度严控在 `<= 10 字/秒`**：古装与情绪文戏压在 `4–6 字/秒`，使用 `「台词」`、`{音效}`、`「<语气词>」` 专用符号，留出吸气、停顿与纯音效气口。
5. **剔除塑料感画质词，锁死硬参数**：彻底删掉“8K”“超写实”“照片级”“极其清晰毛孔”，改写光源方向、冷暖对比与自然哑光肤感；视频编辑与延长强制带出时长 `-1` 和宽高比 `adaptive`。

---

## 交给 AI Agent（推荐）

支持 **Antigravity、Claude Code、Cursor、Codex** 等任意支持 Agent Skills 的工具。

### 第一步：安装技能（任选一种）

**方式一：通过 `skills` CLI 一键安装（推荐）**

```bash
npx --yes skills@latest add "https://github.com/liangfeiiiii/feis-happywan-prompt" --yes
```

**方式二：直接发给你的 AI 助手自动安装**

```text
帮我安装非叔的 HappyWan 提示词技能 feis-happywan-prompt，仓库地址是 https://github.com/liangfeiiiii/feis-happywan-prompt
```

**方式三：手动克隆**

```bash
git clone https://github.com/liangfeiiiii/feis-happywan-prompt.git
```

将本仓库目录放入你的 AI 助手全局 `skills/` 目录即可自动加载。

### 第二步：直接派活出词

装好后，直接把你的想法、参考图或原视频需求发给 AI 助手：

**场景 1 · 拍 45 秒短剧直出**
```text
用 feis-happywan-prompt 写一段 45 秒雪夜宫斗戏，参考这张女主四宫格定妆照，前 3 秒要有钩子，对白用过肩正反打，景别丰富一点。
```

**场景 2 · 8:1 电商详情长图转实拍广告**
```text
用 feis-happywan-prompt 把这张 8:1 商品详情长图转成 30 秒高级感实拍带货视频提示词，还原产品外观和卖点，去掉原图里的文字排版。
```

**场景 3 · 实拍视频精准时序加特效**
```text
用 feis-happywan-prompt 写一段精准时序视频编辑提示词，保留原雨夜窗景，第 6 到 14 秒在窗外加一条巨型机械臂滑过玻璃，记得带出正确参数。
```

**场景 4 · 方言生活剧或非写实定格动画**
```text
用 feis-happywan-prompt 写一段 45 秒地道粤语茶餐厅分手冷幽默短片（或者 45 秒羊毛毡定格动画短片），控制好台词节奏和口型同步。
```

---

## 官方参考来源

本技能的参数红线、全能参考语法、精准时序编辑规范、12 种特殊运镜、武戏激发词、12 组非写实风格与方言三轨声音体系，均完整研读并提炼自 HappyWan 官方文档，画廊展示首帧均取自官方演示视频，感谢官方团队整理的详尽指南：

- **HappyWan 官方模型使用指南（钉钉文档）**：<https://alidocs.dingtalk.com/i/nodes/gvNG4YZ7Jnxop15OCoMx7Ye7W2LD0oRE?utm_scene=team_space>

---

## 项目结构

```text
feis-happywan-prompt/
├── SKILL.md                                # AI Agent 核心技能指令、顶层公式与交付前自检
├── README.md                               # 项目说明、16 组真实首帧画廊、场景路由与安装指南
├── index.html                              # GitHub Pages 在线斜向瀑布流画廊（分类筛选 + 一键复制）
├── LICENSE                                 # MIT 开源协议
├── assets/
│   ├── gallery-hero.png                    # 在线瀑布流展厅首屏大片
│   └── posters/                            # 16 张 HappyWan 官方演示视频真实首帧（960px 优化版）
├── examples/                               # 8 篇独立实战范例（白话输入 → 完整提示词 → 拆解）
│   ├── 01-palace-drama-45s.md              # 45 秒雪夜宫斗短剧直出（已实测）
│   ├── 02-wuxia-duel-30s.md                # 30 秒芦苇湖岸冷兵器 1v1 武戏
│   ├── 03-cantonese-cafe-45s.md            # 45 秒粤语茶餐厅分手喜剧
│   ├── 04-ecommerce-long-image-30s.md      # 8:1 电商详情长图转带货广告
│   ├── 05-omni-ref-mashup.md               # 全能参考多图局部拼合 & 材质字体迁移
│   ├── 06-video-edit-tentacle.md           # 精准时序视频编辑 & 3 段选择性调色
│   ├── 07-wool-felt-stopmotion-45s.md      # 45 秒羊毛毡定格动画
│   └── 08-multi-clip-restyle.md            # 帧参考、双向延长、多段串联与剧情重塑
└── references/
    ├── camera-and-audio-vocab.md           # 运镜词表、武戏激发词、非写实风格、方言声音与排错表
    └── examples.md                         # 8 大场景实战范例速查索引
```

---

## 许可证

本项目基于 [MIT License](LICENSE) 开源，允许自由使用、修改和分发（包括商业用途），前提是保留原始版权声明与许可声明。完整条款请参阅 [LICENSE](LICENSE) 文件。

Copyright © 2026 FS Design
