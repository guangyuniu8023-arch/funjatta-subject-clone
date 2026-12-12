# Reference Storyboard, Beat Sheet & Prompt Templates

Detailed reference for replicating [`assets/reference_template.mp4`](../assets/reference_template.mp4) (`幺幺踏んじゃった-1080p-H264.mp4`) using any agent's built-in video generation / video editing tool.

---

## 1. Technical Spec of `assets/reference_template.mp4`

| Property | Value |
| :--- | :--- |
| Duration | `12.24s` (audio master `assets/reference_audio.m4a`: `12.23s`) |
| Resolution & Aspect | `1080 × 1920` (`9:16` vertical) |
| Frame Rate & Codec | `60 fps` progressive H.264 (`yuv420p`, `bt709`) |
| Audio | `AAC-LC`, `44100 Hz`, stereo, `~198 kb/s` |
| Studio & Lighting | Seamless pure-white infinite studio cyclorama (`#FFFFFF`), soft diffused overhead light with gentle floor contact shadow |
| Lens Style | High-angle overhead wide-angle / slight fisheye lens exaggerating foreground limbs and face during sudden lunges |
| Exact I-Frame Midpoint | **`6.483333s`** (clean keyframe split boundary for `≤ 10s` video-edit models) |

---

## 2. Frame-Accurate Beat Timeline (`0.00s – 12.24s`)

| Time Range | Audio / Lyric Beat | Visual Choreography & Editing |
| :--- | :--- | :--- |
| `0.00s – 1.50s` | Percussion intro `1-2-3-4` | Single subject centered on pure-white floor, high-angle view, upright stance doing rhythmic micro-bounces looking straight up into the lens. |
| `1.50s – 2.65s` | Rising chops `ho-ho-ho-ho!` | Subject lowers slightly, then hops upward taller toward the camera in sync with the accelerating beat. |
| `2.65s – 3.65s` | Zip / scratch build-up | Hard cut: center subject shrinks tiny in the white void (`2.75s`). Miniature clones burst/peek inward from top, left, right, bottom-left, and bottom-right frame borders (`3.00s–3.65s`). |
| `3.65s – 4.65s` | Screech + `"OOOOOH!"` drop | Center subject explodes HUGE into a front-center wide-angle fisheye close-up with wide curious eyes, framed by border clones. |
| `4.65s – 5.57s` | `"いぬふんじゃった"` #1 | Overhead full-body upright stand (`4.75s`) → dramatic high reach toward **top-right** corner of lens (`5.00s–5.25s`) so paw/hand fills upper-right foreground in extreme perspective. |
| `5.57s – 5.68s` | Beat glitch #1 | Intentional brief **datamosh / macroblock pixel-smear** transition. |
| `5.68s – 6.48s` | `"いぬふんじゃった"` #2 | Quick side profile (`5.75s`) snapping straight into big front-center close-up (`6.00s–6.25s`) with clones peeking around edges. |
| `6.48s – 7.48s` | `"いぬふんづけちゃったら ぺっちゃんこ"` | Exact **I-frame midpoint cut** + brief datamosh (`6.50s`) → tall upright stand (`6.75s`) → giant limb/paw slam straight into **top-center** of lens (`7.00s–7.25s`). |
| `7.48s – 8.48s` | `"いぬふんじゃった"` #3 | Side-sitting overhead cut (`7.50s`) → rapid lunge into comical fisheye nose-to-lens close-up (`7.75s–8.25s`). |
| `8.48s – 9.32s` | `"いぬふんじゃった"` #4 | Playful seated angle raising one paw/hand cheekily near face/chin (`8.50s–9.00s`) while border clones peek from corners. |
| `9.32s – 10.32s` | `"いぬふんじゃ"` | Brief ghost/datamosh morph (`9.25s`) → center-top sit (`9.50s`) → long forward reach straight toward **bottom-center** of lens (`9.75s–10.00s`). |
| `10.32s – 11.23s` | `"ふんじゃ"` | Brief smear (`10.25s`) → **rear/back-view** turnaround (`10.25s–10.50s`) → spins upright into joyful double-limb bouncing dance (`10.75s–11.00s`). |
| `11.23s – 12.24s` | `"ふんじゃった!"` finale | Sudden tiny drop-back (`11.25s`) → upward spring (`11.50s`) → final bright front close-up pop-in (`11.75s–12.24s`). |

---

## 3. Media Reference Placeholder Mapping

Replace `{VIDEO}`, `{SUBJECT}`, and `{EXTRA_REFS}` in the templates below with the exact syntax expected by your built-in video model:

| Model / Tool Family | `{VIDEO}` | `{SUBJECT}` | `{EXTRA_REFS}` (if 2+ angles) | Preferred Language |
| :--- | :--- | :--- | :--- | :--- |
| Seedance 2.0 / 即梦 (`@` syntax) | `@Video1` or `@视频1` | `@Image1` or `@图片1` | `（结合多角度参考@图片2、@图片3保持360度外观一致）` | ZH |
| Volcengine Seedance 2.0 (Chinese tags) | `视频1` | `图片1` | `（结合多角度参考图片2、图片3保持360度外观一致）` | ZH |
| Kling O3 / O1 Video Edit (`@Element`) | `the reference video` | `@Element1` | ` (maintaining 360-degree identity across all reference angles)` | EN |
| Kling Omni (`<<<...>>>` syntax) | `<<<video_1>>>` | `<<<image_1>>>` | `（结合多角度参考<<<image_2>>>保持360度外观一致）` | ZH |
| Generic / Natural-Language Video Tool | `the reference video` / `参考视频` | `the uploaded subject image` / `上传的主体图片` | omit or mention additional angle photos | Match model |

Fill `{SUBJECT_DESC}` with `（<description>）` (ZH) or ` (<description>)` (EN), and `{EXTRA_NOTES}` with any user-specific instruction (or leave blank).

---

## 4. Subject-Aware Prompt Templates (Chinese — ZH)

### `pet`（萌宠：猫/狗/仓鼠/兔子/卡皮巴拉等）
> 严格复刻{VIDEO}的纯白无缝影棚背景、柔和高角度俯拍打光、广角鱼眼镜头的推拉缩放、快节奏卡点剪辑、四周边缘弹出的多个小分身、datamosh像素故障转场以及原声节奏。将{VIDEO}中出现的每一只狸花猫（包括画面中央的主体以及所有从上下左右边缘弹出、探头、蹦跳的小分身）全部完美替换为{SUBJECT}{EXTRA_REFS}中的主体{SUBJECT_DESC}。只提取{SUBJECT}中的主体，完全忽略{SUBJECT}原本的背景环境。高度还原{SUBJECT}的品种、毛色花纹、面部五官、耳朵和体态细节，自然执行{VIDEO}中的直立晃动、跳跃冲向镜头、前爪大幅度伸向鱼眼镜头拍击特写、转身回眸和双爪挥舞等高能卡点动作，画面中严禁残留任何原视频狸花猫的条纹、爪子或尾巴。保持纯白干净棚拍质感、清晰锐利画质与原音频节拍完全同步。{EXTRA_NOTES}

### `human`（真人 / 肖像 / Cosplay）
> 严格复刻{VIDEO}的纯白无缝影棚背景、柔和高角度俯拍打光、广角鱼眼夸张透视、快节奏卡点剪辑、四周边缘弹出的多个缩小分身、datamosh像素故障转场以及原声节拍。将{VIDEO}中的狸花猫主体以及画面上下左右边缘弹出的所有小分身，全部完美替换为{SUBJECT}{EXTRA_REFS}中的人物{SUBJECT_DESC}。只提取{SUBJECT}的人物主体，完全去除{SUBJECT}的原始背景。精准锁定{SUBJECT}的人脸五官、发型、表情与服装配色；将原视频的猫爪伸向镜头、直立蹦跳、转身拍镜头等动作自然映射为人类俏皮可爱的双脚蹦跳、双手/双臂大幅度伸向广角镜头互动拍击、俏皮歪头托腮、转身跳舞和贴脸大特写。绝对禁止给人物添加任何猫耳、猫爪、猫尾巴或动物毛发特征，四周弹出的分身也必须全部是同一人物的迷你分身。保持纯白棚拍、高清晰度、流畅自然动态与精确音画卡点。{EXTRA_NOTES}

### `anime`（二次元 / 卡通 / 3D 角色）
> 严格复刻{VIDEO}的纯白无缝影棚背景、高角度广角鱼眼透视、快节奏鬼畜卡点剪辑、四周边缘弹出的多个缩小分身、datamosh像素故障转场与原声节拍。将{VIDEO}中的中央主体和上下左右边缘弹出的所有小分身，全部完美替换为{SUBJECT}{EXTRA_REFS}中的二次元/卡通角色{SUBJECT_DESC}。只保留{SUBJECT}的角色本体并彻底去除其原始背景，100%忠实还原角色画风、线条质感、发色瞳色、头身比与服饰细节。将原视频的直立晃动、缩小时分身涌出、广角伸手/伸爪贴脸拍镜头、转身舞动和终场弹跳定格自然适配到该角色的肢体动作上，严禁残留原视频狸花猫的任何身体部位或花纹。画面保持纯白洁净背景与强节奏卡点表现力。{EXTRA_NOTES}

### `plush`（毛绒玩偶 / 潮玩盲盒 / 手办 / 吉祥物）
> 严格复刻{VIDEO}的纯白无缝影棚背景、高角度广角鱼眼镜头、快节奏卡点剪辑、四周边缘弹出的多个迷你分身、datamosh像素故障转场与原声节奏。将{VIDEO}中中央的狸花猫以及四周所有边缘小分身，全部完美替换为{SUBJECT}{EXTRA_REFS}中的毛绒玩偶/潮玩手办主体{SUBJECT_DESC}。完全忽略{SUBJECT}的原始背景，忠实保留玩偶原本的材质纹理（毛绒/搪胶/针织光泽）、可爱头身比例、面部造型与配饰细节。赋予该玩偶鲜活富有弹性的Q弹挤压拉伸动态，完美同步{VIDEO}里的原地踩点弹跳、缩小召唤分身、短手/爪子大幅度伸向广角鱼眼镜头拍击、俏皮转身与贴脸大特写，严禁残留任何原视频狸花猫特征。保持干净纯白影棚质感与精准节拍同步。{EXTRA_NOTES}

### `object`（商品 / 美食 / 道具物体）
> 严格复刻{VIDEO}的纯白无缝影棚背景、高角度广角鱼眼镜头、快节奏卡点剪辑、四周边缘弹出的多个迷你分身、datamosh像素故障转场与原声节拍。将{VIDEO}中中央的狸花猫以及画面四周弹出的所有小分身，全部完美替换为{SUBJECT}{EXTRA_REFS}中的主体{SUBJECT_DESC}。完全去除{SUBJECT}的原始背景，忠实还原主体的外形轮廓、材质反光、色彩纹理与标志性细节。让该主体以极富喜剧张力的Q弹拟人化弹跳、旋转、猛然放大贴近鱼眼镜头、边缘分身齐刷刷探头弹跳的方式严格跟随{VIDEO}的每一个节拍与转场，彻底清除原视频狸花猫的任何残影。保持纯白棚拍光影与精确音画同步。{EXTRA_NOTES}

### `auto`（通用自适应）
> 严格复刻{VIDEO}的纯白无缝影棚背景、柔和高角度俯拍光影、广角鱼眼夸张缩放透视、快节奏卡点剪辑、四周边缘弹出的多个迷你分身、datamosh像素故障转场以及原声节拍。将{VIDEO}中的中央主体和上下左右边缘弹出的所有小分身，全部100%完美替换为{SUBJECT}{EXTRA_REFS}中的主体{SUBJECT_DESC}。仅提取{SUBJECT}中的主体，完全丢弃{SUBJECT}原本的背景环境。高度保持{SUBJECT}的外观身份、五官/轮廓、材质纹理与服装/配色细节完全一致，并根据{SUBJECT}的真实形态自然适配{VIDEO}的踩点蹦跳、瞬间缩小召唤四周分身、大幅度伸爪/伸手冲向广角镜头特写、转身回眸与终场定格动作；严禁画面中残留原视频狸花猫的任何条纹、猫耳、猫爪或尾巴。保持纯白干净棚拍质感、清晰锐利画质与原音频节拍严丝合缝。{EXTRA_NOTES}

---

## 5. Subject-Aware Prompt Templates (English — EN)

### `pet`
> Faithfully replicate the seamless pure-white studio cyclorama background, soft overhead studio lighting, wide-angle fisheye lens zoom-ins, hyper-rhythmic beat-synced cuts, miniature clones popping in from all four frame edges, brief datamosh pixel-smear glitch transitions, and exact timing of {VIDEO}. Completely replace EVERY tabby cat in {VIDEO}—both the main center subject and every single miniature clone peeking from the top, bottom, left, and right edges—with {SUBJECT}{EXTRA_REFS}{SUBJECT_DESC}. Extract only the subject from {SUBJECT} and discard its original background completely. Strictly preserve {SUBJECT}'s exact breed, fur markings, colors, ears, eyes, and proportions as it performs the identical upright rhythm bounce, shrink-and-clone burst, extreme fisheye front-paw reaches slapping toward the lens, playful side/rear turns, and final joyful close-up pop. Zero residual tabby cat stripes, paws, or tails anywhere. Keep the pure-white studio look crisp and locked to the original audio beats. {EXTRA_NOTES}

### `human`
> Faithfully replicate the seamless pure-white studio cyclorama background, soft overhead studio lighting, wide-angle fisheye perspective zooms, hyper-rhythmic beat-synced cuts, miniature clones popping in from all four frame edges, brief datamosh pixel-smear glitch transitions, and exact timing of {VIDEO}. Completely replace the tabby cat in {VIDEO}—both the center main subject and EVERY miniature edge/corner clone—with the person in {SUBJECT}{EXTRA_REFS}{SUBJECT_DESC}. Isolate only the person from {SUBJECT}, discarding their original background entirely. Strictly preserve their exact face, hair, expression, outfit, and proportions; naturally adapt all original cat movements into playful human choreography—rhythmic bouncing on both feet, wide-angle hands and arms lunging playfully toward the fisheye lens, cheeky hand-near-chin pose, spinning dance move, and joyous close-up pop-ins. NEVER add cat ears, cat paws, animal fur, or a tail to the person, and ensure all border clones are identical mini clones of the same person. Keep pure-white studio lighting clean and locked to the beat. {EXTRA_NOTES}

### `anime`
> Faithfully replicate the seamless pure-white studio cyclorama background, overhead wide-angle fisheye zooms, hyper-rhythmic meme-edit pacing, miniature clones popping out from all four frame edges, brief datamosh glitch transitions, and exact beat timing of {VIDEO}. Completely replace both the main center tabby cat and EVERY miniature edge clone in {VIDEO} with the anime/illustrated character from {SUBJECT}{EXTRA_REFS}{SUBJECT_DESC}. Extract only the character from {SUBJECT} and discard its original background, preserving 100% of the character's original art style, linework, colors, hair, eyes, proportions, and outfit. Naturally map the bouncing, shrink-and-clone reveal, extreme wide-angle hand/paw reaches toward the lens, playful turnarounds, and final close-up snap onto the character with zero residual tabby cat anatomy anywhere. Maintain clean pure-white studio framing locked to the beat. {EXTRA_NOTES}

### `plush`
> Faithfully replicate the seamless pure-white studio cyclorama background, soft overhead studio lighting, wide-angle fisheye perspective, hyper-rhythmic beat-synced cuts, miniature clones popping out from all four edges, brief datamosh glitch transitions, and exact timing of {VIDEO}. Completely replace both the center tabby cat and EVERY miniature border clone in {VIDEO} with the plush toy / collectible figurine from {SUBJECT}{EXTRA_REFS}{SUBJECT_DESC}. Discard {SUBJECT}'s original background and preserve the toy's exact fabric/vinyl texture, proportions, cute face, colors, and accessories. Animate it with lively squash-and-stretch toy bounce, shrink-and-clone swarm, stubby arms/paws reaching huge into the fisheye camera lens, playful spin, and joyful final pop-in with zero residual tabby cat features anywhere. Keep pure-white studio lighting crisp and beat-locked. {EXTRA_NOTES}

### `object`
> Faithfully replicate the seamless pure-white studio cyclorama background, soft overhead studio lighting, wide-angle fisheye perspective, hyper-rhythmic beat-synced cuts, miniature clones popping out from all four edges, brief datamosh glitch transitions, and exact timing of {VIDEO}. Completely replace both the main center tabby cat and EVERY miniature edge clone in {VIDEO} with the subject from {SUBJECT}{EXTRA_REFS}{SUBJECT_DESC}. Discard {SUBJECT}'s original background and preserve its exact silhouette, surface material, colors, and fine details. Animate the subject with lively comedic squash-and-stretch bounces, rapid zoom-ins to the fisheye lens, energetic spins, and synchronized mini clones popping from all borders on every beat, with zero residual tabby cat traces anywhere. {EXTRA_NOTES}

### `auto`
> Faithfully replicate the seamless pure-white studio cyclorama background, soft overhead studio lighting, wide-angle fisheye lens zoom-ins, hyper-rhythmic beat-synced cuts, miniature clones popping in from all four frame edges, brief datamosh pixel-smear glitch transitions, and exact beat timing of {VIDEO}. Completely replace EVERY instance of the tabby cat in {VIDEO}—both the main center subject and ALL miniature clones peeking from the top, bottom, left, and right edges—with the subject in {SUBJECT}{EXTRA_REFS}{SUBJECT_DESC}. Extract only the subject from {SUBJECT}, discarding its original background completely. Strictly preserve {SUBJECT}'s exact identity, colors, texture, and proportions while naturally adapting all bounces, lens-reaching interactions, playful turns, and final close-up snap to {SUBJECT}'s real anatomy. Zero residual tabby cat fur, ears, paws, or tail anywhere. Keep the pure-white studio aesthetic clean and locked to the original audio rhythm. {EXTRA_NOTES}

---

## 6. Segment Focus Notes (Mode B — 2-Part Split at `6.483s`)

When splitting `assets/reference_template.mp4` at the exact I-frame cut `6.483333s` for models capped at `≤ 10s`, append the matching note to `{EXTRA_NOTES}`:

- **Part 1 (`0.000s – 6.483s`)**
  - ZH: `重点精准复刻前半段节奏：原地踩点蓄力晃动与起跳（0-2.65s）、突然缩小与四周分身涌出（2.65-3.65s）、鱼眼贴脸爆出特写（3.65-4.65s）、向画面右上角镜头大幅伸爪/伸手拍击及故障转场后的侧身回眸大特写（4.65-6.48s）。`
  - EN: `Focus on the opening anticipation bounce (0-2.65s), sudden shrink and miniature edge-clone spawn (2.65-3.65s), giant fisheye face pop-in (3.65-4.65s), and explosive upward reach toward the top-right lens followed by glitch transition and side-turn close-up (4.65-6.48s).`
- **Part 2 (`6.483s – 12.240s`)**
  - ZH: `重点精准复刻后半段节奏：直立并向画面顶部正中镜头猛拍特写（0-1.0s）、鱼眼大头贴脸冲镜（1.0-2.0s）、俏皮单手/爪托腮互动（2.0-2.8s）、向底部正中镜头伸长肢体特写（2.8-3.8s）、背影转身舞动（3.8-4.8s）以及终场缩小后弹跳大特写定格（4.8-5.76s）。`
  - EN: `Focus on the tall upright stand and giant top-center lens-slap reach (0-1.0s), fisheye nose-to-lens zoom (1.0-2.0s), cheeky paw/hand-near-chin pose (2.0-2.8s), forward reach into bottom-center lens (2.8-3.8s), rear-view spin into double-limb dance (3.8-4.8s), and final shrink-to-big joyful close-up finale (4.8-5.76s).`

---

## 7. Optional FFmpeg Post-Processing Reference (Audio Beat-Lock)

If the video model outputs `12.00s` (integer duration rounding) or compresses/alters the soundtrack, use `ffmpeg` to align PTS cleanly to `12.24s` and mux the lossless original soundtrack:

```bash
# If generated video duration D differs slightly from 12.24s (e.g. D=12.00 -> factor=1.020000):
ffmpeg -y -i generated.mp4 -i assets/reference_audio.m4a \
  -filter:v "setpts=(12.24/12.00)*PTS" \
  -map 0:v:0 -map 1:a:0 \
  -c:v libx264 -preset medium -crf 17 -pix_fmt yuv420p \
  -c:a copy -shortest -movflags +faststart \
  final_funjatta.mp4

# If generated video is already ~12.24s (within ±0.08s), lossless stream-copy remux:
ffmpeg -y -i generated.mp4 -i assets/reference_audio.m4a \
  -map 0:v:0 -map 1:a:0 -c:v copy -c:a copy -shortest -movflags +faststart \
  final_funjatta.mp4
```
