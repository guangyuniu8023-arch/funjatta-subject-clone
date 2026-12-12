# Seedance 2.5 Video-Edit Prompt Templates & QA Reference

Reference guide for replicating [`assets/reference_template.mp4`](../assets/reference_template.mp4) (`幺幺踏んじゃった-1080p-H264.mp4`) in a single shot via **Seedance 2.5 Video-Edit / Omni-Reference mode**.

---

## 1. Seedance 2.5 Media Citation Placeholder Mapping

Replace `{VIDEO}`, `{SUBJECT}`, and `{EXTRA_REFS}` in the templates below with the exact citation syntax accepted by your **Seedance 2.5** tool:

| Seedance 2.5 Syntax Style | `{VIDEO}` | `{SUBJECT}` | `{EXTRA_REFS}` (only if 2+ angles uploaded) | Language |
| :--- | :--- | :--- | :--- | :--- |
| Chinese `@` tags *(recommended)* | `@视频1` | `@图片1` | `（结合@图片2、@图片3多角度参考）` | ZH |
| Chinese plain tags | `视频1` | `图片1` | `（结合图片2、图片3多角度参考）` | ZH |
| English `@` tags | `@Video1` | `@Image1` | ` (with multi-angle references @Image2, @Image3)` | EN |

Fill `{SUBJECT_DESC}` with `（<concise traits>）` (ZH) or ` (<concise traits>)` (EN), and `{EXTRA_NOTES}` only if the user gave an extra custom instruction (otherwise leave empty).

---

## 2. Concise Video-Edit Prompt Templates (Chinese — Recommended for Seedance 2.5)

> **Why short Edit-Mode prompts matter:** In Seedance 2.5, writing long generative descriptions of poses, cuts, or "beat-synced music" causes the model to leave strict Video-Edit mode and invent a brand-new 5–7s video with fabricated BGM. Keep the prompt laser-focused on **what is replaced** vs. **what stays 100% locked from `{VIDEO}`** (using positive wording).

### `pet`（萌宠：猫/狗/仓鼠/兔子/卡皮巴拉等）
> 编辑{VIDEO}，仅将{VIDEO}中出现的每一只狸花猫（包括画面中央主体以及四周边缘弹出的所有迷你小分身）全部逐帧替换为{SUBJECT}{EXTRA_REFS}中的主体{SUBJECT_DESC}。只提取{SUBJECT}的品种、毛色花纹、五官与体态细节，去掉{SUBJECT}原背景；100%完整保留{VIDEO}的纯白影棚背景、光影、广角鱼眼镜头、全部动作节奏、分身出现位置与时机、像素故障转场以及{VIDEO}的原始背景音乐和原声，保持原BGM完全不变、音画逐帧同步。{EXTRA_NOTES}

### `human`（真人 / 肖像 / Cosplay）
> 编辑{VIDEO}，仅将{VIDEO}中出现的每一只狸花猫（包括画面中央主体以及四周边缘弹出的所有迷你小分身）全部逐帧替换为{SUBJECT}{EXTRA_REFS}中的人物{SUBJECT_DESC}。只提取{SUBJECT}的真实人物五官、发型、服装与人类四肢比例，去掉{SUBJECT}原背景，以人类双手与双脚自然同步完成{VIDEO}每个镜头的蹦跳、伸手拍镜、托腮与转身动作；100%完整保留{VIDEO}的纯白影棚背景、光影、广角鱼眼镜头、分身出现位置与时机、像素故障转场以及{VIDEO}的原始背景音乐和原声，保持原BGM完全不变、音画逐帧同步。{EXTRA_NOTES}

### `anime`（二次元 / 卡通 / 3D 角色）
> 编辑{VIDEO}，仅将{VIDEO}中出现的每一只狸花猫（包括画面中央主体以及四周边缘弹出的所有迷你小分身）全部逐帧替换为{SUBJECT}{EXTRA_REFS}中的二次元/卡通角色{SUBJECT_DESC}。只保留{SUBJECT}角色原本的画风、线条、配色、头身比与服饰细节，去掉{SUBJECT}原背景；100%完整保留{VIDEO}的纯白影棚背景、广角鱼眼镜头、全部动作节奏、分身出现位置与时机、像素故障转场以及{VIDEO}的原始背景音乐和原声，保持原BGM完全不变、音画逐帧同步。{EXTRA_NOTES}

### `plush`（毛绒玩偶 / 潮玩盲盒 / 手办 / 吉祥物）
> 编辑{VIDEO}，仅将{VIDEO}中出现的每一只狸花猫（包括画面中央主体以及四周边缘弹出的所有迷你小分身）全部逐帧替换为{SUBJECT}{EXTRA_REFS}中的玩偶/手办{SUBJECT_DESC}。只保留{SUBJECT}原本的毛绒/搪胶材质纹理与可爱比例，去掉{SUBJECT}原背景，以Q弹动态逐帧同步{VIDEO}的动作；100%完整保留{VIDEO}的纯白影棚背景、光影、广角鱼眼镜头、分身出现位置与时机、像素故障转场以及{VIDEO}的原始背景音乐和原声，保持原BGM完全不变、音画逐帧同步。{EXTRA_NOTES}

### `object`（商品 / 美食 / 道具物体）
> 编辑{VIDEO}，仅将{VIDEO}中出现的每一只狸花猫（包括画面中央主体以及四周边缘弹出的所有迷你小分身）全部逐帧替换为{SUBJECT}{EXTRA_REFS}中的物体{SUBJECT_DESC}。只保留{SUBJECT}原本的外形轮廓、材质反光与色彩细节，去掉{SUBJECT}原背景，以Q弹动态逐帧同步{VIDEO}的跳动与推镜；100%完整保留{VIDEO}的纯白影棚背景、光影、广角鱼眼镜头、分身出现位置与时机、像素故障转场以及{VIDEO}的原始背景音乐和原声，保持原BGM完全不变、音画逐帧同步。{EXTRA_NOTES}

### `auto`（通用自适应）
> 编辑{VIDEO}，仅将{VIDEO}中出现的每一只狸花猫（包括画面中央主体以及四周边缘弹出的所有迷你小分身）全部逐帧替换为{SUBJECT}{EXTRA_REFS}中的主体{SUBJECT_DESC}。只提取{SUBJECT}的主体外观、材质与细节特征，去掉{SUBJECT}原背景；100%完整保留{VIDEO}的纯白影棚背景、光影、广角鱼眼镜头、全部动作节奏、分身出现位置与时机、像素故障转场以及{VIDEO}的原始背景音乐和原声，保持原BGM完全不变、音画逐帧同步。{EXTRA_NOTES}

---

## 3. Concise Video-Edit Prompt Templates (English — EN)

### `pet`
> Edit {VIDEO} to replace EVERY tabby cat—both the main center cat and every miniature clone peeking from the top, bottom, left, and right edges—frame-for-frame with the pet in {SUBJECT}{EXTRA_REFS}{SUBJECT_DESC}. Extract only the pet's exact breed, markings, face, and proportions while removing {SUBJECT}'s original background. Keep {VIDEO}'s pure-white studio background, lighting, wide-angle fisheye camera zooms, exact motion timing, clone positions, datamosh pixel-glitch transitions, and the exact original background music and audio track 100% unchanged and perfectly synced. {EXTRA_NOTES}

### `human`
> Edit {VIDEO} to replace EVERY tabby cat—both the main center cat and every miniature clone peeking from all four frame edges—frame-for-frame with the person in {SUBJECT}{EXTRA_REFS}{SUBJECT_DESC}. Extract only the person's real face, hair, outfit, and human proportions while removing {SUBJECT}'s original background, performing all matching bounces, lens-reaching hand interactions, and turns naturally with human hands and feet. Keep {VIDEO}'s pure-white studio background, lighting, wide-angle fisheye camera zooms, clone positions, datamosh pixel-glitch transitions, and the exact original background music and audio track 100% unchanged and perfectly synced. {EXTRA_NOTES}

### `anime`
> Edit {VIDEO} to replace EVERY tabby cat—both the main center cat and every miniature edge clone—frame-for-frame with the anime/cartoon character in {SUBJECT}{EXTRA_REFS}{SUBJECT_DESC}. Preserve 100% of {SUBJECT}'s original art style, linework, colors, proportions, and outfit while removing {SUBJECT}'s original background. Keep {VIDEO}'s pure-white studio background, wide-angle fisheye zooms, exact motion timing, clone positions, datamosh pixel-glitch transitions, and the exact original background music and audio track 100% unchanged and perfectly synced. {EXTRA_NOTES}

### `plush`
> Edit {VIDEO} to replace EVERY tabby cat—both the main center cat and every miniature edge clone—frame-for-frame with the plush toy/figurine in {SUBJECT}{EXTRA_REFS}{SUBJECT_DESC}. Preserve {SUBJECT}'s exact fabric/vinyl texture and cute proportions while removing {SUBJECT}'s original background. Keep {VIDEO}'s pure-white studio background, lighting, wide-angle fisheye zooms, exact motion timing, clone positions, datamosh pixel-glitch transitions, and the exact original background music and audio track 100% unchanged and perfectly synced. {EXTRA_NOTES}

### `object`
> Edit {VIDEO} to replace EVERY tabby cat—both the main center cat and every miniature edge clone—frame-for-frame with the object in {SUBJECT}{EXTRA_REFS}{SUBJECT_DESC}. Preserve {SUBJECT}'s exact silhouette, material texture, and colors while removing {SUBJECT}'s original background. Keep {VIDEO}'s pure-white studio background, lighting, wide-angle fisheye zooms, exact motion timing, clone positions, datamosh pixel-glitch transitions, and the exact original background music and audio track 100% unchanged and perfectly synced. {EXTRA_NOTES}

### `auto`
> Edit {VIDEO} to replace EVERY tabby cat—both the main center cat and every miniature edge clone—frame-for-frame with the subject in {SUBJECT}{EXTRA_REFS}{SUBJECT_DESC}. Extract only {SUBJECT}'s exact visual identity and details while removing {SUBJECT}'s original background. Keep {VIDEO}'s pure-white studio background, lighting, wide-angle fisheye zooms, exact motion timing, clone positions, datamosh pixel-glitch transitions, and the exact original background music and audio track 100% unchanged and perfectly synced. {EXTRA_NOTES}

---

## 4. Visual QA Reference Storyboard (DO NOT Paste Into Prompt!)

> **IMPORTANT:** Use this table **ONLY** to verify the generated video against `assets/reference_template.mp4`. **Do NOT copy these shot descriptions into the Seedance 2.5 prompt**, or Seedance may abandon strict Video-Edit mode and hallucinate new cuts and BGM.

### Technical Baseline (`assets/reference_template.mp4`)
- **Duration:** `12.24s` (generated video MUST be `11.5s – 12.6s`; a `5s` or `7s` output indicates duration or video-reference binding failed)
- **Resolution / Aspect / FPS:** `1080 × 1920` (`9:16`), `60 fps` H.264
- **Original Audio:** `"いぬふんじゃった"` Japanese upbeat rhythm track (`44.1kHz` stereo AAC)

### Key QA Checkpoints (`0.00s – 12.24s`)

| Checkpoint | Expected Visual in `reference_template.mp4` | Failure Red Flag |
| :--- | :--- | :--- |
| `0.00s – 2.65s` | Single centered subject on pure-white floor, upright bounce → rising hop | Subject stays static or clones appear too early (e.g. at `1.5s`) |
| `2.65s – 3.65s` | Sudden tiny shrink in center + asymmetric miniature clones peeking in from frame edges | Symmetrical floating ring of clones instead of edge peeks |
| `3.65s – 4.65s` | Explosive giant front-center fisheye pop-in surrounded by edge clones | Disembodied floating head or leftover tabby clones on edges |
| `4.65s – 5.68s` | Upright stand → huge **top-right** paw/hand reach into lens → brief **datamosh pixel-smear glitch** (`5.57s`) | Missing top-right reach or missing datamosh glitch |
| `5.68s – 7.48s` | Side profile → close-up → datamosh (`6.50s`) → tall stand → giant **top-center** lens slam (`7.00s–7.25s`) | Video already ended around `7s`! |
| `7.48s – 10.32s` | Nose-to-lens fisheye zoom (`7.75s`) → cheeky paw/hand-near-chin (`8.55s`) → datamosh (`9.25s`) → **bottom-center** forward reach (`9.75s`) | Missing second half of choreography |
| `10.32s – 12.24s` | Datamosh (`10.25s`) → **rear/back-view** turnaround (`10.4s`) → double-limb dance (`10.8s`) → tiny drop → final joyful close-up (`11.75s–12.24s`) | Identity breaks on back-turn or premature end |
| **Audio (Full)** | Original Japanese `"いぬふんじゃった"` vocal rhythm track | Invented beatbox / hip-hop / unrelated BGM |
