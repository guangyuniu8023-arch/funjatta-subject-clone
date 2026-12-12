# funjatta-subject-clone (`幺幺踏んじゃった` 主体复刻 Skill)

一个面向具备生视频/视频编辑能力的 AI Agent 的纯原生 Skill：无需任何外部 API 脚本或密钥配置，直接利用 Agent 内置的视频生成模型，结合内置的 **`12.24s · 1080×1920 · 60fps · 9:16`** 原版参考视频与无损原声母带，把任意上传的新主体（宠物、真人、二次元角色、毛绒玩偶/潮玩或物体）1:1 复刻成病毒式爆款「幺幺踏んじゃった / いぬふんじゃった」纯白棚拍广角多分身卡点视频。

## 包含内容

```text
funjatta-subject-clone/
├── SKILL.md                           # Agent 完整执行工作流（主体分析 -> 分档生视频策略 -> 防串猫提示词 -> 音画对齐与视觉 QA）
├── agents/
│   └── openai.yaml                    # Agent Skill 元数据与默认触发词
├── assets/
│   ├── reference_template.mp4         # 原版 12.24s 1080x1920 60fps 纯白棚拍参考视频模板
│   └── reference_audio.m4a            # 无损提取的 198kbps AAC 原声卡点母带
├── references/
│   └── storyboard-and-prompts.md      # 逐帧卡点分镜表（含 6.483s 精确 I 帧中点）、工具引用语法映射、6 类主体中英文防串猫模板与 FFmpeg 对拍命令
├── LICENSE
└── README.md
```

## 核心特性

- **Agent 原生直调，无脚本负担**：明确定义 Mode A（`≥ 12s` 全长参考视频直出，如 Seedance 2.0 / Kling O3 Omni）、Mode B（`≤ 10s` 模型按 `6.483s` 精确 I 帧中点两段生成再拼接，如 Kling O1）与 Mode C（纯图生视频兜底），由 Agent 根据自身工具能力自动调用。
- **全场景防串原猫提示词**：按 `pet` / `human` / `anime` / `plush` / `object` / `auto` 细化解剖动作映射，强制同时替换**画面中央主体 + 四周边缘所有弹出迷你分身**，剥离上传图杂乱背景、锁死纯白无缝影棚与 datamosh 像素故障转场。
- **支持 1–4 张多角度参考图**：在 `5.75s` 侧身与 `10.32s` 背影转身镜头中保持 360° 身份一致。
- **可选原声毫秒对拍 + 必做视觉 QA**：内置原声母带对齐命令与关键帧抽检清单（`0.5s`、`3.8s`、`5.2s`、`7.1s`、`10.4s`、`11.9s`），确保成片无残留原猫、无背景串色。

## 使用方式

将本仓库安装到你的 Agent Skills 目录（如 `.agents/skills/funjatta-subject-clone` 或 `~/.codex/skills/funjatta-subject-clone`），然后直接上传 1–4 张新主体照片并对 Agent 说：

> 用 `$funjatta-subject-clone` 把这张图里的主体复刻成「幺幺踏んじゃった」卡点视频。
