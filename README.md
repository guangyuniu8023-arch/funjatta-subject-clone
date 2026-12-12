# funjatta-subject-clone (`幺幺踏んじゃった` · Seedance 2.5 视频编辑复刻 Skill)

一个面向 AI Agent 的极简原生视频复刻 Skill：无需分段、无需外部 API 脚本或独立音频文件，强制通过 **Seedance 2.5 视频编辑 / 全能参考模式**，将**内置原版参考视频（`12.24s` 自带原声）+ 用户上传主体图 + 精炼编辑型 Prompt** 一次性送入模型，逐帧 1:1 复刻「幺幺踏んじゃった / いぬふんじゃった」纯白棚拍广角多分身卡点视频。

## 包含内容

```text
funjatta-subject-clone/
├── SKILL.md                           # 强约束前置检查 + Seedance 2.5 视频编辑一步直出流程 + 三重 QA 门禁
├── assets/
│   └── reference_template.mp4         # 原版 12.24s 1080x1920 60fps 纯白棚拍参考视频模板（内置原声）
├── references/
│   └── storyboard-and-prompts.md      # 精炼编辑型中英文防串猫模板（不重写分镜，防丢原BGM）与仅用于 QA 的对照时间表
├── LICENSE
└── README.md
```

## 核心设计（为什么能真正 1:1 还原 BGM 与特效）

- **强制视频编辑模式（严禁退化为图生视频）**：明确要求将 `assets/reference_template.mp4` 作为 `@视频1` 传入、显式设置 `duration = 12`（禁止默认 5s/7s）、禁止无参考视频时静默回退图生视频。
- **精炼编辑指令，不重写分镜**：采用 Seedance 2.5 最佳实践的短指令结构（`编辑@视频1，仅将所有狸花猫逐帧替换为@图片1中的主体，100%完整保留@视频1的镜头、分身位置、故障转场与原始BGM`），避免冗长画面描写诱发模型重新编排镜头或编造新 BGM。
- **三重交付门禁**：自动核验成片时长（`11.5s–12.6s`）、关键分镜与 datamosh 故障转场对齐度、以及原版 `"いぬふんじゃった"` BGM 一致性。

## 使用方式

将本仓库安装到你的 Agent Skills 目录（如 `.agents/skills/funjatta-subject-clone` 或 `~/.codex/skills/funjatta-subject-clone`），上传 1–4 张新主体照片并对 Agent 说：

> 用 `$funjatta-subject-clone` 把这张图里的主体复刻成「幺幺踏んじゃった」卡点视频。
