---
name: funjatta-subject-clone
description: >-
  Replicates the viral 12.24s 9:16 "幺幺踏んじゃった / いぬふんじゃった / 猫踏んじゃった"
  pure-white studio multi-clone fisheye rhythm video for any user-uploaded subject
  (pet, person, anime character, plush toy, or object). Bundles the exact 1080x1920
  60fps reference video template (with original synced audio embedded), subject-aware
  anti-leakage prompt formulas, direct video-generation workflow, and QA checklist so
  the agent can pass the reference video, user's subject photo(s), and tailored prompt
  directly into its built-in video generation model. Use this skill whenever the user
  uploads a subject image and wants to recreate or clone the "幺幺踏んじゃった" /
  "いぬふんじゃった" / "猫踏んじゃった" meme video.
---

# Funjatta Subject Clone (`幺幺踏んじゃった` 主体复刻指南)

Directly pass **three inputs** into your built-in video generation / video editing tool to replicate the **12.24s · 9:16 (1080×1920) · 60fps** `"幺幺踏んじゃった / いぬふんじゃった"` pure-white studio multi-clone fisheye rhythm video for **any uploaded subject**:

1. **Reference Video:** [`assets/reference_template.mp4`](./assets/reference_template.mp4) *(already contains the original synced soundtrack — no separate audio file needed)*
2. **Subject Photo(s):** The user's uploaded photo(s) *(1–4 angles supported)*
3. **Tailored Prompt:** Subject-aware anti-leakage prompt built from [`references/storyboard-and-prompts.md`](./references/storyboard-and-prompts.md)

No external API script or separate audio track is needed — call your own built-in video model directly.

## Bundled Assets

- **Reference video template (`12.24s`, `1080×1920`, `60fps`, `9:16`, with original audio):** [`assets/reference_template.mp4`](./assets/reference_template.mp4)
- **Beat-by-beat storyboard & complete ZH/EN prompt templates:** [`references/storyboard-and-prompts.md`](./references/storyboard-and-prompts.md)

---

## Step-by-Step Workflow

### 1. Inspect & Classify the User's Subject Photo(s)

Inspect every photo the user provided (front view, plus optional side/rear views for stronger 360° identity during the `5.75s` side profile and `10.32s` rear turnaround):

1. **Classify the subject type** to prevent anatomy leakage from the original tabby cat:
   - **`pet`** — cats, dogs, rabbits, hamsters, capybaras, etc. (1:1 paw/ear/tail mapping).
   - **`human`** — real people or cosplay (strictly forbid cat ears/paws/fur/tail; map paw lunges to playful hands/arms and hind-leg hops to bouncing on both feet).
   - **`anime`** — 2D/3D anime or cartoon characters (lock original art style, linework, and proportions).
   - **`plush`** — plush toys, blind-box vinyl figurines, mascots (preserve fabric/vinyl texture and bouncy squash-and-stretch physics).
   - **`object`** — products, food, or everyday objects (comedic squash-and-stretch bounce and zoom choreography).
   - **`auto`** — general fallback.
2. **Write a concise Visual Identity Anchor (`SubjectDesc`)** in 8–25 words naming unmistakable visual traits (species/breed or hairstyle, colors/markings, outfit, accessories) so the model locks identity tightly and ignores the source photo's background.
3. **Optional Pre-Isolation (cluttered photos only):** If the uploaded photo has multiple people/pets or a very busy background that risks bleeding into the pure-white studio, and you have an image-editing tool available, isolate the single target subject cleanly onto a neutral/white background first, then pass that clean reference (or both) to the video model.

---

### 2. Call Your Built-in Video Generation Model Directly

Pass [`assets/reference_template.mp4`](./assets/reference_template.mp4) + the user's subject photo(s) + your tailored prompt directly to your video generation tool:

#### Primary Path — Single-Shot Full-Length Generation *(supports `≥ 12s` video reference + image reference, e.g., Seedance 2.0 Omni-Reference, Kling O3/v3 Omni Edit)*
- **Reference / Base Video:** [`assets/reference_template.mp4`](./assets/reference_template.mp4)
- **Subject Reference Image(s):** User's uploaded photo(s) *(frontal photo first; additional angles if supplied)*
- **Prompt:** Tailored subject-aware prompt (Step 3)
- **Parameters:**
  - **Aspect ratio:** `9:16` (vertical)
  - **Duration:** `12s` (or `auto` / match source video `12.24s` if supported)
  - **Resolution:** `1080p` (or highest available, minimum `720p`)
  - **Audio:** Keep / synchronize audio directly from the reference video (`keep_audio` / `keep_original_sound` / `generate_audio = true`)

#### Short-Window Adaptation *(only if your model caps reference video input at `≤ 10s`, e.g., Kling O1)*
- Split [`assets/reference_template.mp4`](./assets/reference_template.mp4) at its exact **I-frame midpoint cut (`6.483s`)** (keeping video + audio in both halves):
  - **Part 1:** `0.000s – 6.483s` (`6.48s`)
  - **Part 2:** `6.483s – 12.240s` (`5.76s`)
- Pass each segment + the same subject photo(s) + the matching Part 1 / Part 2 prompt note from [`references/storyboard-and-prompts.md`](./references/storyboard-and-prompts.md) with original audio preserved, then concatenate Part 1 + Part 2 into the final video.

#### Fallback Note *(if no `reference_video` input is supported)*
- Inform the user that a reference-video-capable model is needed for faithful 1:1 clone/beat replication; if proceeding with image-to-video only, follow the beat-by-beat storyboard in [`references/storyboard-and-prompts.md`](./references/storyboard-and-prompts.md).

---

### 3. Craft the Anti-Leakage Prompt (5 Mandatory Rules)

Pick the matching Chinese or English template from [`references/storyboard-and-prompts.md`](./references/storyboard-and-prompts.md) (Chinese for Seedance / 即梦 / 可灵中文模型; English for English-first models) and replace placeholders (`{VIDEO}`, `{SUBJECT}`, `{EXTRA_REFS}`, `{SUBJECT_DESC}`, `{EXTRA_NOTES}`) using your video tool's exact syntax (e.g., `@Video1`/`@Image1`, `视频1`/`图片1`, `<<<video_1>>>`/`<<<image_1>>>`, or `the reference video`/`@Element1`).

Every prompt must enforce all **5 non-negotiable rules**:
1. **Replace Both Center Hero + ALL Border Clones:** Explicitly command replacing *every* tabby cat instance — both the main center subject AND every miniature clone peeking from the top, bottom, left, and right edges.
2. **Zero Original-Cat Leakage & Natural Anatomy Mapping:** Strictly forbid residual tabby stripes, paws, or tails. For `human` / `anime` / `plush` / `object`, explicitly forbid cat ears, cat paws, animal fur, or a tail — map paw lunges to hands/arms/plush limbs or comedic squash-and-stretch motion.
3. **Pure-White Cyclorama Lock:** Discard the uploaded photo's original background completely and preserve `#FFFFFF` seamless studio backdrop, soft overhead lighting, and subtle floor contact shadows.
4. **Exact Camera, Fisheye & Glitch Lock:** Preserve the overhead fisheye lens perspective, `2.65s` shrink-and-clone reveal, extreme lens-slap close-ups (`5.0s` top-right, `7.0s` top-center, `9.8s` bottom-center), brief datamosh pixel-smear transitions (`5.57s`, `6.48s`, `9.32s`, `10.32s`), `10.32s` rear turnaround, and `11.75s` finale close-up.
5. **Original Rhythm & Audio Lock:** Preserve the exact `"いぬふんじゃった"` audio and beat timing from the reference video.

---

### 4. Visual QA Spot-Check

Before delivering the final video, inspect frames around **`0.5s`, `3.8s`, `5.2s`, `7.1s`, `10.4s`, and `11.9s`** against this checklist:

- [ ] Both the **center hero** and **all edge/corner clones** match the uploaded subject (zero leftover tabby cat).
- [ ] Pure-white studio background stays clean (zero source-photo background bleed).
- [ ] Anatomy matches the subject type (zero stray cat ears/paws/tail on humans, anime characters, toys, or objects).
- [ ] Identity holds coherently through the `10.32s` rear turnaround and `11.75s` finale close-up.
- [ ] Original audio and beat sync remain intact.

If a noticeable defect appears (e.g., border clones still resemble the original tabby cat or source background bled in), tighten the failed constraint (or pre-isolate the subject onto white first) and regenerate once before delivering the final video.
