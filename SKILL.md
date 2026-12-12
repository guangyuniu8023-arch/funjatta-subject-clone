---
name: funjatta-subject-clone
description: >-
  Replicates the viral 12.24s 9:16 "幺幺踏んじゃった / いぬふんじゃった / 猫踏んじゃった"
  pure-white studio multi-clone fisheye rhythm video for any user-uploaded subject
  (pet, person, anime character, plush toy, or object). Bundles the exact 1080x1920
  60fps reference video template, lossless original soundtrack, subject-aware
  anti-leakage prompt formulas, multi-tier video-generation execution strategy, and
  QA checklist so the agent can directly invoke its own built-in video generation
  model to swap the subject seamlessly. Use this skill whenever the user uploads a
  subject image and wants to recreate or clone the "幺幺踏んじゃった" / "いぬふんじゃった" /
  "猫踏んじゃった" meme video.
---

# Funjatta Subject Clone (`幺幺踏んじゃった` 主体复刻指南)

Use your **built-in video generation / video editing tool** together with the bundled reference template to perfectly replicate the **12.24s · 9:16 (1080×1920) · 60fps** `"幺幺踏んじゃった / いぬふんじゃった"` pure-white studio multi-clone fisheye rhythm video for **any uploaded subject**.

No external API wrapper script is needed — invoke your own available video generation model directly by following the workflow below.

## Bundled Assets

- **Reference video template (`12.24s`, `1080×1920`, `60fps`, `9:16`):** [`assets/reference_template.mp4`](./assets/reference_template.mp4)
- **Original lossless soundtrack (`12.23s`, `44.1kHz`, `198 kb/s AAC`):** [`assets/reference_audio.m4a`](./assets/reference_audio.m4a)
- **Beat-by-beat storyboard & complete ZH/EN prompt templates:** [`references/storyboard-and-prompts.md`](./references/storyboard-and-prompts.md)

---

## Step-by-Step Generation Workflow

### 1. Inspect & Classify the User's Subject Photo(s)

Before calling the video model, inspect every photo the user provided (1–4 angles supported; front + optional side/rear views greatly improve the `5.75s` side profile and `10.32s` rear turnaround):

1. **Classify the subject type** to prevent anatomy leakage from the original tabby cat:
   - **`pet`** — cats, dogs, rabbits, hamsters, capybaras, etc. (1:1 paw/ear/tail mapping).
   - **`human`** — real people or cosplay (strictly forbid cat ears/paws/fur/tail; map paw lunges to playful hands/arms and hind-leg hops to bouncing on both feet).
   - **`anime`** — 2D/3D anime or cartoon characters (lock original art style, linework, and proportions).
   - **`plush`** — plush toys, blind-box vinyl figurines, mascots (preserve fabric/vinyl texture and bouncy squash-and-stretch physics).
   - **`object`** — products, food, or everyday objects (comedic squash-and-stretch bounce and zoom choreography).
   - **`auto`** — general fallback when the subject spans categories.
2. **Write a crisp Visual Identity Anchor (`SubjectDesc`)** in 8–25 words describing unmistakable visual traits (species/breed or hairstyle, colors/markings, outfit, accessories) so the model locks identity and ignores the photo's original background.
3. **Optional Pre-Isolation (when the photo is cluttered):** If the user's photo has multiple people/pets, heavy occlusion, or a busy colorful background, and you have an image-editing or background-removal tool available, first isolate/crop the single target subject cleanly onto a neutral/pure-white background (preserving 100% of its appearance), then pass that clean reference (or both the original and isolated view) to the video model.

---

### 2. Choose Generation Mode Based on Your Video Model's Capabilities

Inspect the parameters supported by your built-in video generation tool and pick the highest applicable tier:

#### Mode A — Full-Length Reference-to-Video / Video Edit *(Preferred; supports `≥ 12s` video reference + image reference, e.g., Seedance 2.0 Omni-Reference, Kling O3/v3 Omni Edit)*
- **Reference / Base Video:** Pass [`assets/reference_template.mp4`](./assets/reference_template.mp4) as the motion, camera, clone-pop, glitch-transition, and rhythm template.
- **Subject Reference Image(s):** Pass the user's subject photo(s) as `reference_image` / `element` (frontal photo first; additional side/back photos as extra reference angles).
- **Recommended Parameters:**
  - **Aspect ratio:** `9:16` (vertical)
  - **Duration:** `12s` (or `auto` / match source video `12.24s` if supported)
  - **Resolution:** `1080p` (or highest available, minimum `720p`)
  - **Audio:** Enable original/synchronized audio (`keep_audio` / `keep_original_sound` / `generate_audio = true`). If your tool accepts a separate reference audio input, you may also attach [`assets/reference_audio.m4a`](./assets/reference_audio.m4a).

#### Mode B — Short-Window Video Edit *(When video reference input is capped at `≤ 10s`, e.g., Kling O1)*
- Split [`assets/reference_template.mp4`](./assets/reference_template.mp4) at its exact **I-frame midpoint hard cut (`6.483s`)**:
  - **Part 1:** `0.000s – 6.483s` (`6.48s`) — opening bounce, `2.65s` shrink + clone burst, `3.65s` giant fisheye pop-in, `4.65s` top-right reach, glitch #1, side-turn close-up.
  - **Part 2:** `6.483s – 12.240s` (`5.76s`) — tall stand + top-center lens slam, nose-to-lens zoom, chin-rest pose, bottom-center reach, rear turnaround dance, final close-up snap.
- Run two video-edit calls with the **identical subject reference image(s)** and the Part 1 / Part 2 focus prompts from [`references/storyboard-and-prompts.md`](./references/storyboard-and-prompts.md).
- Concatenate Part 1 + Part 2 cleanly and mux [`assets/reference_audio.m4a`](./assets/reference_audio.m4a) onto the stitched video.

#### Mode C — Fallback *(No `reference_video` input supported — Image-to-Video only)*
- Inform the user that a reference-video-capable model delivers much closer 1:1 beat/clone replication.
- If proceeding anyway, use the beat-by-beat storyboard in [`references/storyboard-and-prompts.md`](./references/storyboard-and-prompts.md) to generate pure-white overhead fisheye shots of the subject (opening bounce, shrink + multi-clone reveal, extreme lens-reach close-ups, rear spin, finale pop-in) and cut/sync them to [`assets/reference_audio.m4a`](./assets/reference_audio.m4a).

---

### 3. Build the Prompt (5 Non-Negotiable Rules)

Select the matching Chinese or English template for the subject type from [`references/storyboard-and-prompts.md`](./references/storyboard-and-prompts.md) (use Chinese for Seedance / 即梦 / 可灵中文模型; English for English-first models), replace the media placeholders with your video tool's exact syntax (e.g., `@Video1`/`@Image1`, `视频1`/`图片1`, `<<<video_1>>>`/`<<<image_1>>>`, or `the reference video`/`@Element1`), and make sure **every prompt enforces all 5 rules**:

1. **Full-Cast Replacement (Center + ALL Border Clones):** Explicitly instruct replacing *every* tabby cat instance — both the main center subject AND every miniature clone peeking from the top, bottom, left, and right edges. *(Omitting this causes models to swap only the hero cat while leaving mini tabby cats around the frame edges.)*
2. **Zero Original-Cat Leakage & Natural Anatomy Mapping:** Strictly forbid residual tabby stripes, paws, or tails. For `human` / `anime` / `plush` / `object`, explicitly forbid adding cat ears, cat paws, animal fur, or a tail — map paw lunges to hands/arms/plush limbs or comedic squash-and-stretch bounces.
3. **Pure-White Cyclorama Lock:** Instruct the model to discard the uploaded photo's original background completely and preserve `#FFFFFF` seamless studio backdrop, soft overhead lighting, and subtle floor contact shadows.
4. **Exact Camera, Fisheye & Datamosh Lock:** Preserve the high-angle wide-angle fisheye zooms, `2.65s` shrink-and-clone reveal, extreme lens-slap close-ups (`5.0s` top-right, `7.0s` top-center, `9.8s` bottom-center), brief datamosh pixel-smear glitch transitions (`5.57s`, `6.48s`, `9.32s`, `10.32s`), `10.32s` rear turnaround, and `11.75s` finale close-up.
5. **Beat & Audio Lock:** Preserve the exact `"いぬふんじゃった"` rhythm timing and beat hits.

---

### 4. Audio Beat-Lock & Mandatory Visual QA

1. **Optional Master Audio Sync (Recommended if FFmpeg is available):**
   - Because many models round integer duration to `12.00s` (vs. the original `12.24s`) or slightly degrade audio fidelity during synthesis, if you have shell access to `ffmpeg`, gently tempo-align video PTS to `12.24s` (only when duration differs by `0.08s–1.0s`) and remux the bundled lossless [`assets/reference_audio.m4a`](./assets/reference_audio.m4a) (`-c:a copy -movflags +faststart`) so every cut lands on the exact millisecond of the beat.
2. **Visual QA Spot-Check Before Delivery:**
   - Review the generated video (especially around `0.5s`, `3.8s`, `5.2s`, `7.1s`, `10.4s`, and `11.9s`) against this checklist:
     - [ ] Both the **center hero** and **all edge/corner clones** match the uploaded subject (zero leftover tabby cat).
     - [ ] Background remains **clean pure white** (zero background color/clutter bleed from the source photo).
     - [ ] **Anatomy matches subject type** (zero stray cat ears/paws/tail on humans, anime characters, toys, or objects).
     - [ ] Identity holds coherently across the `10.32s` rear turnaround and `11.75s` finale close-up.
     - [ ] Audio is present and locked to the visual beat hits.
   - If a major defect appears (such as residual tabby clones or cluttered background bleed), tighten the failed constraint (or pre-isolate the subject on a white background first) and regenerate once before delivering the final `.mp4` to the user.
