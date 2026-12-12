---
name: funjatta-subject-clone
description: >-
  Replicates the viral 12.24s 9:16 "幺幺踏んじゃった / いぬふんじゃった / 猫踏んじゃった"
  pure-white studio multi-clone fisheye rhythm video for any user-uploaded subject
  (pet, person, anime character, plush toy, or object) in a single shot using
  Seedance 2.5 Video-Edit / Omni-Reference mode. Bundles the exact 12.24s 1080x1920
  60fps reference video template (with original synced BGM embedded), strict
  pre-flight guards (requiring reference video attachment, 12s duration, and original
  BGM lock), concise Edit-Mode subject-replacement prompts, and mandatory duration/
  visual/BGM QA checks. Use this skill whenever the user uploads a subject image and
  wants to recreate or clone the "幺幺踏んじゃった" / "いぬふんじゃった" / "猫踏んじゃった" video.
---

# Funjatta Subject Clone (`幺幺踏んじゃった` · Seedance 2.5 逐帧视频编辑复刻)

Replicate the bundled **12.24s · 9:16 (1080×1920) · 60fps** `"幺幺踏んじゃった / いぬふんじゃった"` video for **any uploaded subject** in **one single Seedance 2.5 Video-Edit / Omni-Reference call**.

## Bundled Assets

- **Reference video template (`12.24s`, `1080×1920`, `60fps`, `9:16`, original BGM embedded):** [`assets/reference_template.mp4`](./assets/reference_template.mp4)
- **Surgical Edit-Mode prompt templates & QA beat sheet:** [`references/storyboard-and-prompts.md`](./references/storyboard-and-prompts.md)

---

## Hard Pre-Flight Requirements (NEVER Violate)

Before calling **Seedance 2.5**, verify ALL 4 mandatory constraints. Violating any of them causes Seedance to generate an unrelated 5–7s video with invented BGM and generic clone layouts:

1. **MUST Attach `assets/reference_template.mp4` as the Video Reference / Video-Edit Input:**
   - Resolve the exact path to [`assets/reference_template.mp4`](./assets/reference_template.mp4) (`~12.16 MB`, `12.24s`) and pass it explicitly into Seedance 2.5's **reference video / base video** parameter (tagged as `@视频1` / `视频1` / `@Video1`).
   - **NEVER** call Image-to-Video with only the user's subject photo + text prompt. If your available Seedance tool does **not** have a video input parameter, **STOP immediately and inform the user** — do not silently generate a fake I2V video.
2. **MUST Explicitly Set `duration = 12` (or `auto` / Match Source `12.24s`) and `aspect_ratio = 9:16`:**
   - **NEVER** leave duration at the model's default (`5s` / `7s`). Do **not** split into segments — generate the full `12s` clip in one shot.
3. **MUST Use Short, Surgical Video-Edit Prompt Syntax (DO NOT Re-Describe Scenes!):**
   - Use **Edit / Replace** phrasing (`编辑@视频1，仅将@视频1中的所有狸花猫逐帧替换为@图片1中的...，100%完整保留@视频1的...`).
   - **NEVER** paste long beat-by-beat scene descriptions into the prompt. Re-describing poses or shots pushes Seedance out of strict Video-Edit mode into loose re-generation, breaking clone positions, datamosh transitions, and rhythm.
   - Avoid negative trigger phrases (such as listing `"不要猫耳、猫爪、猫尾"`) — describe the target subject's real anatomy positively instead.
4. **MUST Lock the Original BGM & Audio Track from `@视频1`:**
   - Enable original audio / audio sync in your Seedance 2.5 tool (`keep_original_audio` / `keep_audio` / `generate_audio = true` bound to `@视频1`), AND explicitly state in the prompt: **`100%完整保留@视频1的原始背景音乐和原声，保持原BGM完全不变`** (never ask Seedance to "create beat-synced music").

---

## Step-by-Step Workflow

### 1. Inspect & Classify the User's Subject Photo(s)

Inspect every photo the user provided (1–4 angles supported; front + optional side/back views help lock identity during the `5.75s` side profile and `10.32s` rear turnaround):

1. **Classify the subject type:**
   - **`pet`** — cats, dogs, rabbits, hamsters, capybaras, etc.
   - **`human`** — real people or cosplay.
   - **`anime`** — 2D/3D anime or cartoon characters.
   - **`plush`** — plush toys, blind-box figurines, mascots.
   - **`object`** — products, food, or everyday objects.
   - **`auto`** — general fallback.
2. **Write a crisp Visual Identity Anchor (`SubjectDesc`)** in 8–20 words naming unmistakable traits (breed/color markings, hairstyle/outfit, accessories) so Seedance locks the exact subject and discards the photo's original background.
3. **Optional Pre-Isolation (cluttered photos only):** If the uploaded photo contains multiple people/pets or a heavy colorful background, isolate the single target subject cleanly onto white first (if an image-editing tool is available), then pass it to Seedance 2.5.

---

### 2. Build the Concise Edit-Mode Prompt

Select the matching **Chinese Edit-Mode template** (recommended for Seedance 2.5; English equivalents are also provided) from [`references/storyboard-and-prompts.md`](./references/storyboard-and-prompts.md), replace `{VIDEO}` and `{SUBJECT}` with your Seedance 2.5 tool's exact citation syntax (`@视频1` / `@图片1`, `视频1` / `图片1`, or `@Video1` / `@Image1`), and fill `{SUBJECT_DESC}`.

Every prompt stays concise (~70–120 Chinese characters) and locks:
- **What changes:** ONLY replace EVERY tabby cat in `@视频1` (both center hero AND all miniature edge/corner clones) with `@图片1`'s subject, discarding `@图片1`'s original background.
- **What stays 100% unchanged frame-for-frame:** `@视频1`'s pure-white studio backdrop, lighting, wide-angle fisheye lens zooms, every movement timing, all edge-clone positions & pop-in timings, datamosh pixel-glitch transitions, and **exact original BGM & audio**.

---

### 3. Call Seedance 2.5 Once (Single-Shot Full 12s Edit)

Invoke **Seedance 2.5** in **one single call** with:
- **Reference / Edit Video:** [`assets/reference_template.mp4`](./assets/reference_template.mp4) *(absolute path)*
- **Reference Image(s):** User's subject photo(s) *(frontal photo first)*
- **Prompt:** Concise Edit-Mode prompt from Step 2
- **Aspect Ratio:** `9:16`
- **Duration:** `12` *(or match source `12.24s`)*
- **Resolution:** `1080p` *(or highest available)*
- **Audio:** Preserve original audio from `@视频1`

---

### 4. Mandatory 3-Gate Verification Before Delivery

NEVER deliver a broken generation blindly. Check all 3 gates on the output MP4:

1. **Duration Gate:** Must be **`11.5s – 12.6s`** (matching `12.24s`). If output is `5s` or `7s`, the `duration` or `reference_template.mp4` binding failed — fix the tool parameters and re-run.
2. **Visual Fidelity Gate:** Spot-check frames against [`references/storyboard-and-prompts.md`](./references/storyboard-and-prompts.md) (`0.5s` upright bounce, `3.0s` asymmetric edge-peeking clones, `5.2s` top-right lens reach, `5.6s`/`6.5s` datamosh glitch, `7.1s` top-center lens slam, `10.4s` rear turnaround, `11.9s` finale close-up):
   - [ ] Choreography, clone entry positions, and datamosh glitches match `reference_template.mp4` (NOT a generic symmetrical ring or invented sequence).
   - [ ] Center hero AND all edge clones match the uploaded subject with zero leftover tabby cat and zero source-background bleed.
3. **BGM Gate:** Confirm the audio is the original Japanese `"いぬふんじゃった"` BGM from `assets/reference_template.mp4` (NOT invented beatbox or unrelated music).
   - If visual choreography & `~12s` duration match `reference_template.mp4` accurately, **but** Seedance altered or re-synthesized the BGM, preserve the generated video frames and copy the original audio track directly from [`assets/reference_template.mp4`](./assets/reference_template.mp4) (no separate audio asset needed).
   - If visual choreography itself drifted from `reference_template.mp4`, confirm `assets/reference_template.mp4` was truly passed into the Seedance video-edit input (not I2V) and regenerate once with the concise Edit-Mode prompt.
