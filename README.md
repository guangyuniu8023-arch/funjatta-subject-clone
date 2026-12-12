# funjatta-subject-clone (`幺幺踏んじゃった` · Seedance 2.5 一步复刻 Skill)

一个面向 AI Agent 的极简原生视频复刻 Skill：无需分段、无需外部 API 脚本或独立音频文件，直接将**内置原版参考视频（自带原声） + 用户上传主体图 + 精调防串猫 Prompt** 一次性送入 **Seedance 2.5**，1:1 复刻 `12.24s · 1080×1920 · 60fps · 9:16`「幺幺踏んじゃった / いぬふんじゃった」纯白棚拍广角多分身卡点视频。

## 包含内容

```text
funjatta-subject-clone/
├── SKILL.md                           # Agent 完整执行工作流（主体分类 -> Seedance 2.5 一次直出 -> 视觉 QA）
├── assets/
│   └── reference_template.mp4         # 原版 12.24s 1080x1920 60fps 纯白棚拍参考视频模板（内置原声）
├── references/
│   └── storyboard-and-prompts.md      # 逐帧卡点分镜表、Seedance 2.5 引用占位符映射与 6 类主体中英文防串猫模板
├── LICENSE
└── README.md
```

## 核心特性

- **Seedance 2.5 一次完整直出**：直接把 `assets/reference_template.mp4` + 用户主体图（支持 1–4 张多角度）+ 精调 Prompt 一次性送给 **Seedance 2.5**，全长 `12s` 一镜到底、原声同步，不分段不拼接。
- **全场景防串原猫提示词**：按 `pet` / `human` / `anime` / `plush` / `object` / `auto` 细化解剖动作映射，强制同时替换**画面中央主体 + 四周边缘所有弹出迷你分身**，彻底剥离上传图杂乱背景、锁死纯白无缝影棚与 datamosh 像素故障转场。
- **关键帧视觉 QA 闭环**：内置 6 个高风险时间点抽检清单（`0.5s`、`3.8s`、`5.2s`、`7.1s`、`10.4s`、`11.9s`），确保零原猫残留、零背景串色。

## 使用方式

将本仓库安装到你的 Agent Skills 目录（如 `.agents/skills/funjatta-subject-clone` 或 `~/.codex/skills/funjatta-subject-clone`），然后上传 1–4 张新主体照片并对 Agent 说：

> 用 `$funjatta-subject-clone` 把这张图里的主体复刻成「幺幺踏んじゃった」卡点视频。
