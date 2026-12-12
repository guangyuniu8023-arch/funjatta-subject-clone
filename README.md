# funjatta-subject-clone (`幺幺踏んじゃった` 主体复刻 Skill)

一个面向具备生视频/视频编辑能力的 AI Agent 的极简原生 Skill：无需任何外部 API 脚本或独立音频文件，直接将**内置原版参考视频（自带完整原声） + 用户上传主体图 + 精调防串猫 Prompt** 送入 Agent 内置生视频模型，1:1 复刻 `12.24s · 1080×1920 · 60fps · 9:16`「幺幺踏んじゃった / いぬふんじゃった」纯白棚拍广角多分身卡点视频。

## 包含内容

```text
funjatta-subject-clone/
├── SKILL.md                           # Agent 完整执行工作流（主体分类 -> 直送视频+主体图+Prompt -> 视觉 QA）
├── assets/
│   └── reference_template.mp4         # 原版 12.24s 1080x1920 60fps 纯白棚拍参考视频模板（内置原声）
├── references/
│   └── storyboard-and-prompts.md      # 逐帧卡点分镜表（含 6.483s 精确 I 帧中点）、工具引用语法映射、6 类主体中英文防串猫模板
├── LICENSE
└── README.md
```

## 核心特性

- **极简三输入直送生视频模型**：`assets/reference_template.mp4` + 用户主体图（支持 1–4 张多角度）+ 精调 Prompt，直接由 Agent 调用自身生视频/视频编辑模型生成，无需拆分或后处理音频。
- **全场景防串原猫提示词**：按 `pet` / `human` / `anime` / `plush` / `object` / `auto` 细化解剖动作映射，强制同时替换**画面中央主体 + 四周边缘所有弹出迷你分身**，彻底剥离上传图杂乱背景、锁死纯白无缝影棚与 datamosh 像素故障转场。
- **兼容短窗口模型**：若模型单次参考视频上限 `≤ 10s`，按精确 I 帧中点 **`6.483s`** 分为前后两段保留原声分别生成后直接拼接。
- **关键帧视觉 QA 闭环**：内置 6 个高风险时间点抽检清单（`0.5s`、`3.8s`、`5.2s`、`7.1s`、`10.4s`、`11.9s`），确保零原猫残留、零背景串色。

## 使用方式

将本仓库安装到你的 Agent Skills 目录（如 `.agents/skills/funjatta-subject-clone` 或 `~/.codex/skills/funjatta-subject-clone`），然后上传 1–4 张新主体照片并对 Agent 说：

> 用 `$funjatta-subject-clone` 把这张图里的主体复刻成「幺幺踏んじゃった」卡点视频。
