---
layout: article-sky
article_variant: tutorial
lang: en
title: "Google Headbop: How AI Mode Renders It, Raw HTML Fix, and Video Export"
seo_title: "Google Headbop: Fix Raw HTML Glitch & Export 9:16 Video"
description: "Google Headbop tutorial: why Google AI Mode dumps raw HTML code, copy-ready anti-code and MediaRecorder export prompts, and local browser vs cloud makers."
keywords: "google headbop, google ai headbop, google headbop tutorial, google headbop feature, google headbop maker"
tags: [google-search, ai-mode, generative-ui, gemini-4, ai-video, tutorial]
categories: [ai-products]
permalink: /tutorials/google-headbop/
thumbnail: "/images/google-headbop/cover.jpg"
og_image: "/images/google-headbop/cover.jpg"
date: 2026-12-14
last_modified_at: 2026-12-14
author_name: "AgentsPulse Editorial Team"
cover_alt: "Google Search AI Mode prompt bar displaying image, file attachment, and Drive upload icons"
cover_width: 1440
cover_height: 810
zoomable_images: true
review_eyebrow: "Generative UI workflow & export guide"
research_scope: "Google Search Help AI Mode docs (answer/16011537, checked Dec 14, 2026) · Google Research Generative UI blog & paper (Nov 18, 2025) · Google Search Canvas in AI Mode blog (Mar 4, 2026) · Google Workspace Gemini App interactive simulations update (Aug 24, 2026) · Vibe Headbop MediaPipe+MODNet architecture write-up on DEV Community (Dec 14, 2026) · Community prompt and troubleshooting reports (Dec 14, 2026)"
scope_note: "Checked December 14, 2026. Account gates, English-only Interactive visuals availability, Gemini 4 model access, and Canvas rollout scope come from Google Search Help, Google Research, and official Google blogs. The anti-code prompt fixes, canvas.captureStream(30) export pattern, and local MediaPipe + MODNet browser stack come from published creator tutorials and an independent engineering write-up; third-party tool specs are vendor-reported and unaffiliated with Google."
dek: "The viral Google headbop trend is powered by Google Search AI Mode's Generative UI and Canvas, which code a live interactive HTML/SVG/Canvas widget on the fly rather than rendering an MP4 video. That architecture explains why casual prompts often dump raw HTML source code, why the canvas plays without audio, and why there is no download button—and points straight to the prompt fixes, MediaRecorder export pattern, and zero-upload browser alternatives that solve all three."
key_takeaways:
  - "There is no standalone 'Google Headbop' video product: the effect comes from uploading an image to Google Search AI Mode (google.com/ai) and triggering Interactive visuals or Canvas, which renders custom HTML, CSS, SVG, and JavaScript inside the browser."
  - "Google Search Help lists two hard gates for AI Mode Interactive visuals: a signed-in Google account using English, and a prompt that explicitly requests an interactive visual, simulation, diagram, or interactive model—skipping either frequently causes the model to print raw HTML/SVG text instead."
  - "AI Mode currently routes requests across Gemini 4 Hydrogen (free where AI Mode is available) and Gemini 4 Neon / Carbon (18+ Google AI Pro and Ultra personal accounts under dynamic daily limits); Canvas in AI Mode launched for U.S. English users on March 4, 2026."
  - "Because the output is a live DOM/Canvas widget rather than a video file, you can either embed a canvas.captureStream(30) + MediaRecorder Download button directly inside the prompt (MP4 on Safari, WebM fallback on Chrome/Firefox) or add a hide-controls toggle before screen recording and syncing 105 BPM or 120–125 BPM audio."
  - "When you want zero cloud uploads and zero AI face-warping, client-side browser pipelines combine Google's MediaPipe selfie_multiclass segmenter, a ~7 MB Apache-2.0 MODNet model via Transformers.js, Web Audio beat synthesis, and MediaRecorder to export 720×1280 vertical clips locally."
article_toc:
  - id: "google-headbop-feature-how-ai-mode-renders-it"
    label: "How AI Mode Renders It"
  - id: "google-headbop-tutorial-how-to-fix-the-raw-html-code-glitch"
    label: "Fix Raw HTML Glitch"
  - id: "how-to-export-a-google-headbop-video-in-9-16"
    label: "Export 9:16 Video"
  - id: "google-headbop-maker-vs-ai-mode-canvas"
    label: "Local vs Cloud Makers"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/gemini-4-models/"
    title: "Gemini 4 Models Compared: Argon, Carbon, Neon and Hydrogen"
    description: "Plan gates, capability tiers, and task speed across the Gemini 4 lineup powering Google AI Mode."
  - url: "/tutorials/google-flow-nano-banana-3/"
    title: "Google Flow Nano Banana 3: Daily Limits, 8 Tools, and Hands-On Limits"
    description: "Official 24-hour quotas and SVG Editor / Image Extract limits when you need dedicated image assets."
  - url: "/tutorials/claude-artifacts-desktop-apps/"
    title: "Claude Artifacts as Desktop Apps: Install, Permissions and Limits"
    description: "How Anthropic's interactive code-rendering workspace compares to Google's Generative UI and Canvas model."
---
The **Google headbop** trend that spread across TikTok, Reels, and YouTube Shorts in mid-December 2026—often searched as **Google AI headbop**—comes from uploading a portrait, anime character, or pet photo to **Google Search AI Mode** and asking it to generate a live 2D vector animation where the shoulders stay frozen and the head nods to a beat. Google has not launched a standalone video generator under that name. Every viral clip with Tempo, Bounce, and Head Tilt sliders is an interactive web micro-app generated on the fly by Google Search's **Interactive visuals** and **Canvas** features.

Understanding that underlying architecture resolves the three snags creators hit within two minutes: why a casual prompt returns a wall of unrendered HTML or SVG code, why the animation plays silently with no audio track, and why there is no button to save an MP4. Fixing all three depends on matching Google's signed-in English prompt triggers, embedding a client-side `MediaRecorder` hook inside the canvas, or moving the head cutout to a zero-upload browser pipeline.

## Google headbop feature: how Google AI Mode Generative UI renders it {#google-headbop-feature-how-ai-mode-renders-it}

The **Google headbop feature** is Google Search AI Mode's **Interactive visuals** and **Canvas** engine, which converts a prompt plus an uploaded photo into custom-coded HTML, CSS, SVG, and JavaScript executed directly inside the browser rather than running a pixel-based video diffusion model.

Google Research documented this architecture in its November 18, 2025 paper *"Generative UI: LLMs are Effective UI Generators"* (originally demonstrated with Gemini 3 Pro and now operating on Gemini 4 models inside Search). Instead of picking a prebuilt template, the backend pairs the model with three fixed layers:

1. **Tool access**: server-side tools (such as web search and image generation) supply assets or data either back to the model or straight to the user's browser.
2. **System instructions**: detailed formatting, planning, and error-avoidance specifications steer the model toward self-contained interactive interfaces.
3. **Post-processors**: automated checks clean up common markup and runtime defects before the processed page reaches the user's browser.

<img src="/images/google-headbop/generative-ui-pipeline.png" alt="Google Research Generative UI architecture flowchart showing User Prompt flowing into LLM with System Instructions and Tools, outputting HTML/CSS/JS through Post Processors to the User's Browser" width="1710" height="1140" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Google Research's Generative UI system overview: the model outputs HTML/CSS/JS that passes through post-processors before rendering as an interactive page in the user's browser. Source: Google Research ("Generative UI: A rich, custom, visual interactive user experience for any prompt", Nov 18, 2025).*

That same architectural choice carries two built-in operational traits Google Research noted upfront: complex interactive generations can take a minute or more to finish, and occasional inaccuracies or layout glitches still occur. On March 4, 2026, Google expanded this workflow by launching **Canvas in AI Mode** to all English-language users in the U.S., letting anyone pick `Canvas` from the `+` tool menu in AI Mode to run an interactive prototype in a side panel and toggle between the live preview and its underlying source code. This pattern mirrors Anthropic's interactive workspace approach covered in our [Claude Artifacts desktop apps guide](/tutorials/claude-artifacts-desktop-apps/).

### AI Mode account, language, and Gemini 4 model gates {#ai-mode-account-language-and-gemini-4-model-gates}

According to [Google Search Help's AI Mode documentation](https://support.google.com/websearch/answer/16011537?hl=en&co=GENIE.Platform%3DDesktop) (checked December 14, 2026), three entry paths open AI Mode: `google.com/ai`, the `AI Mode` tab on `www.google.com`, or the Google app on mobile. Images can be attached from the `+` menu, via drag-and-drop, or with copy-paste.

Access to interactive rendering and model tiers depends on explicit account gates:

| Surface / Tier | Availability Gate (Official Google Docs) | Interactive UI Behavior |
|---|---|---|
| **Interactive visuals in AI Mode** | Signed-in users in English | Renders live sliders, toggles, and interactive diagrams when explicitly requested |
| **Canvas in AI Mode** | U.S. users in English (`+` → `Canvas`, launched Mar 4, 2026) | Dedicated side panel with live preview + code-view toggle |
| **Gemini 4 Hydrogen** | Free to all users where AI Mode is available (dynamic daily limits) | Default fast multimodal tier for standard queries and simple interactive widgets |
| **Gemini 4 Neon & Carbon** | 18+ Google AI Pro and Ultra subscribers on personal Google Accounts (dynamic daily limits) | Higher-reasoning models selectable from the model menu for complex multi-slider code |
| **Gemini App Interactive Simulations** | Google Workspace, Workspace Individual, and eligible users (rolled out Aug 24, 2026; admin-controlled) | Renders interactive simulations via "show me" or "help me visualize" prompts |

For details on how Hydrogen's speed and reasoning compare against Carbon and Neon across coding tasks, see our [Gemini 4 models comparison](/tutorials/gemini-4-models/) and [Gemini 4 Hydrogen benchmarks](/tutorials/gemini-4-hydrogen-benchmarks/).

### Why Google AI Mode has no video download button {#why-google-ai-mode-has-no-video-download-button}

Because AI Mode renders a live DOM, SVG, or HTML5 `<canvas>` widget inside the Search response, no `.mp4` file exists on Google's servers to download. Sharing the thread only shares the Search answer or prompt context. Similarly, the animation runs silently unless the generated JavaScript synthesizes audio through the browser's Web Audio API—which AI Mode rarely adds unless asked. When you need native raster/SVG asset editing or pixel-based AI video generation inside Google's ecosystem, those jobs belong to [Google Flow's Nano Banana 3 tools](/tutorials/google-flow-nano-banana-3/) or [Google Flow's video credit pipeline](/tutorials/flex-aura-ai-video/), rather than Search AI Mode.

## Google headbop tutorial: how to fix the raw HTML code glitch {#google-headbop-tutorial-how-to-fix-the-raw-html-code-glitch}

To make a **Google headbop** animation without triggering a wall of raw HTML, CSS, or SVG text, sign in to an English Google account at `google.com/ai`, open `+ → Canvas` when available, attach one clear chest-up photo, and explicitly ask for a **live rendered interactive visual** while forbidding raw source code output.

Casual prompts such as `"make a 2D vector headbop animation of this photo"` fail for two distinct reasons documented across Google Search Help and creator troubleshooting reports:

1. **Missing official trigger words**: Google Search Help specifies that Interactive visuals require explicitly asking for a `simulation`, `interactive visual`, `diagram`, `calculator`, or `interactive model`. Without those trigger phrases—or without selecting `Canvas` from the `+` menu—the model falls back to standard chat/code-assistant mode and prints raw markup.
2. **Account or locale mismatch**: Interactive visuals in AI Mode are restricted to signed-in users in English, and Canvas in AI Mode rolled out to U.S. English users. Signed-out sessions, non-English interface settings, or Workspace accounts with Search and Assistant turned off drop the sandbox renderer and return plain text or code blocks.

### Copy-ready anti-code prompts for Google AI Mode and Canvas {#copy-ready-anti-code-prompts-for-google-ai-mode-and-canvas}

Prepare one front-facing, evenly lit chest-up photo of a single person, anime character, or pet (strong silhouettes like headphones, sunglasses, hoodies, or upright ears hold up best in flat 2D vector outlines). Attach the photo in AI Mode (`google.com/ai`) and run one of these two tested templates:

**1. Classic solid-yellow or black interactive visual (anti-code wording):**

```text
Create a live rendered interactive visual simulation: a 2D flat vector animation of the subject in my attached image doing a rhythmic headbop on a solid bright yellow background. Keep the shoulders and body completely motionless while only the head bops up and down to the beat with bold clean outlines. Include interactive sliders for Tempo (60 to 180 BPM), Bounce Intensity, and Head Tilt, plus a Hide Controls toggle. Render the interactive visual canvas directly in your reply—do not output raw HTML, CSS, or SVG source code.
```

**2. Clean vertical 9:16 framing for TikTok, Reels, or Shorts:**

```text
Turn this portrait into a live interactive visual vector headbop animation in a vertical 9:16 frame with adjustable 60 to 180 BPM tempo, bounce strength control, pure black #000000 background, subtle radial beat bars, and a hide-controls toggle for clean capture. Render the interactive widget directly instead of printing source code.
```

If AI Mode still outputs code inside a `Canvas` side panel, click the preview/code toggle at the top of the Canvas pane. If it prints raw markup in the main chat thread with no preview toggle, verify that your Google Search language is set to English, switch to a signed-in personal Google account, and try selecting `Gemini 4 Neon` or `Gemini 4 Carbon` if you hold a Google AI Pro or Ultra plan. Even with clean prompts, creator tests report that browser rendering and regional access in AI Mode vary from run to run; if a run stalls, send a one-line follow-up (`"Render this as an interactive visual simulation with sliders, not a code block"`).

### Switching to Gemini App interactive simulations when AI Mode fails {#switching-to-gemini-app-interactive-simulations}

When AI Mode's regional gate or Search history settings block rendering, move the same image and prompt into the **Gemini app**. On August 24, 2026, Google rolled out interactive simulations and visualizations across the Gemini app for Google Workspace customers, Workspace Individual subscribers, and eligible consumer accounts (subject to Workspace Admin settings and usage limits). Google's rollout note recommends starting prompts with `"show me"` or `"help me visualize"`—for example, `"Help me visualize this character as an interactive 2D vector headbop animation with Tempo and Bounce sliders"`—which triggers Gemini's in-chat Canvas preview without relying on Google Search AI Mode's U.S. Canvas rollout.

## How to export a Google headbop video in 9:16 with synced audio {#how-to-export-a-google-headbop-video-in-9-16}

Two practical methods turn a live Google AI Mode or Canvas animation into a vertical 9:16 video: embed `canvas.captureStream(30)` with `MediaRecorder` for direct MP4/WebM downloads, or hide UI controls before screen-recording and syncing phonk audio by BPM.

### Direct MP4 and WebM export with canvas.captureStream(30) {#direct-mp4-and-webm-export-with-capturestream}

Instead of cropping phone status bars out of a screen recording, ask AI Mode Canvas (or Gemini Canvas) to build the animation on an HTML5 `<canvas>` element and wire a client-side `Download Video` button straight into the widget. This tested single-file prompt pattern keeps every slider and button outside the recorded video stream:

```text
Generate a single-file HTML5 Canvas interactive visual vector headbop animation from this photo in a 9:16 (720x1280) canvas with 60 to 180 BPM tempo and bounce sliders. Add a Download Video button powered by canvas.captureStream(30) and MediaRecorder that records a seamless 5-second loop. Check MediaRecorder.isTypeSupported to prefer video/mp4 and fall back automatically to video/webm. Exclude all buttons and sliders from the recorded canvas stream.
```

Three browser engineering limits apply to `MediaRecorder` exports:

- **Container format depends on browser codec support**: Safari supports direct `video/mp4` recording, whereas Chrome and Firefox typically fall back to `video/webm` (VP9 or VP8 video with Opus audio). Both TikTok and YouTube accept WebM uploads on the web; mobile upload workflows may require a quick remux to MP4.
- **Recording runs in real time**: capturing a 5-second or 10-second loop takes 5 or 10 seconds of live playback while the tab stays active.
- **Sandbox restrictions vary**: if AI Mode's inline Search card blocks blob downloads inside a restricted iframe, open the code view in `Canvas`, copy the single-file HTML into a local `.html` file, and open it in Chrome or Safari to click `Download Video` with zero resolution loss.

### Screen recording with hideable controls and phonk BPM math {#screen-recording-and-phonk-bpm-math}

If you prefer to screen-record the AI Mode preview and add a trending TikTok or Reels track afterward, prevent the three usual recording errors—visible browser chrome, 19.5:9 phone aspect-ratio cropping, and iOS microphone room noise—by muting mic capture, toggling `Hide Controls`, and matching your animation's tempo slider to the exact beat length of the track before you hit record:

| Track Style | Target BPM | Seconds per Beat | Clean Loop Duration |
|---|---|---|---|
| **Chill Bounce** | 95 BPM | 0.632 s | 5.05 s (8 beats) |
| **Slowed Phonk** (e.g., slowed Brazilian funk) | 105 BPM | 0.571 s | 4.57 s (8 beats) |
| **Classic Phonk** | 120 BPM | 0.500 s | 6.00 s (12 beats) or 11.00 s (22 beats) |
| **Fast Phonk** | 125 BPM | 0.480 s | 4.80 s (10 beats) or 5.76 s (12 beats) |

Ending the clip on an exact whole-beat boundary prevents the head nod from stuttering when TikTok, Reels, or Shorts auto-loops the video.

## Google headbop maker vs AI Mode Canvas: local browser and cloud tools compared {#google-headbop-maker-vs-ai-mode-canvas}

A client-side **Google headbop maker** skips both Google AI Mode's prompt instability and server uploads by running head segmentation, matting, beat synthesis, and video encoding entirely inside your browser—preserving your original photo pixels without AI face-warping, though it will not redraw the subject into a brand-new art style.

In a December 14, 2026 [engineering write-up on DEV Community](https://dev.to/zhiwei_224e5e15600342dc0b/how-we-built-a-head-bop-video-maker-with-no-uploads-mediapipe-modnet-in-the-browser-2a32), Vibe Headbop developer ZHIWEI detailed how a zero-upload browser headbop pipeline works end to end:

1. **Multi-class head detection**: Google's `MediaPipe` `selfie_multiclass` segmenter (`@mediapipe/tasks-vision`) classifies each pixel into six categories—background, hair, body skin, face skin, clothes, and accessories. Separate face-skin blobs expand across hair, accessories, and a short neck, while a shared flood fill separates adjacent heads in group photos.
2. **Hair-edge refinement**: Because a fast segmentation mask looks blocky around hair, a second pass runs **MODNet** portrait matting (Apache-2.0, roughly 7 MB) via **Transformers.js**. The model downloads once on the first photo and caches locally, swapping the quick cutout for a soft-edged matte when inference completes.
3. **Beat-locked Canvas animation and Web Audio**: Each groove (such as Phonk hard drop, Lo-Fi sway, Hyper snap, or 2-Step) maps a beat from `0` to `1` onto rotation and squash transforms inside HTML5 `<canvas>`, supporting 60–180 BPM sliders, tap tempo, and 3-to-5-head lineups. The **Web Audio API** synthesizes an original beat live at the chosen BPM so audio never drifts out of sync.
4. **On-device video capture**: `MediaRecorder` merges the Canvas video stream and Web Audio track into a 5-second or 10-second clip at 720×1280 (9:16), 960×960 (1:1), or 1280×720 (16:9)—outputting MP4 on Safari and VP9/VP8 + Opus WebM on Chrome and Firefox.

<img src="/images/google-headbop/browser-headbop-editor.jpg" alt="Browser-based local headbop maker editor showing a live four-cat 2D vector lineup preview with audio waveform on the left and Cast, Beat, Look, Share, and Export video controls on the right" width="1600" height="950" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*A local browser headbop editor rendering a four-character 2D lineup with live beat synthesis and on-device video export—no server photo upload required. Screenshot from Vibe Headbop's MediaPipe + MODNet architecture write-up on DEV Community (Dec 14, 2026).*

Independent browser makers and cloud AI video platforms sit alongside Google's own tools, and none of those third-party makers are affiliated with Google. The trade-offs come down to whether you need AI style redrawing, local privacy, or direct MP4 export:

| Workflow | Photo Upload | Redraws Art Style | Audio & Export | Key Limits & Pricing |
|---|---|---|---|---|
| **Google AI Mode / Canvas** | Uploaded to Google Search | Yes (vector SVG/Canvas code) | Silent; no native button (requires `MediaRecorder` prompt or screen recording) | Signed-in English users only; Canvas launched for U.S. English; generation can take 1+ minute and rendering varies across runs |
| **Gemini App Interactive Simulations** | Uploaded to Gemini | Yes (HTML/Canvas simulation) | Silent unless Web Audio is prompted; copy/run HTML or screen record | Rolled out to Workspace & eligible users (Aug 24, 2026); subject to admin controls and usage limits |
| **Local Browser Makers** (e.g., MediaPipe + MODNet stack) | None (runs on device) | No (animates original photo pixels or preset vectors) | Built-in Web Audio beat + direct 720×1280 MP4/WebM export | First photo waits for ~7 MB MODNet download; turned faces, hair occlusion, or dark shots need manual neckline adjustment; free video exports often include a corner watermark (Vibe Headbop reports no watermark on PNG stickers) |
| **Cloud AI Redraw Video Tools** (e.g., Wishmade, Vibe Headbop paid tier, or [Seedance 2.5 API](/tutorials/seedance-2-5-api/)) | Uploaded to third-party servers | Yes (full 2D vector or stylized video generation) | Direct 5s–10s 9:16 MP4 with optional built-in beat | Paid credits required (e.g., Vibe Headbop lists 4 credits for a 5s 480p AI video, packs from $1.99/8 credits; Wishmade exports 480p/720p with per-clip credits shown after sign-in); risk of morphed anime eyes, extra necks, or cropped pet ears |

Pick the workflow that matches your output constraint:

- Use **Google AI Mode Canvas** (or **Gemini App**) with the anti-code and `captureStream(30)` prompt when you want a free, custom-coded 2D vector redraw and interactive sliders you can inspect or tweak in HTML.
- Use a **local MediaPipe + MODNet browser tool** when privacy matters (portraits, pets, or original artwork you do not want uploaded or morphed) and you need a beat-synced 720×1280 clip in seconds.
- Use a **cloud AI video generator** only when you want full-frame stylistic redrawing with built-in audio and are willing to spend credits and check for morphing artifacts. For related benchmarks and guides across Google Search, Gemini 4, and agentic tools, browse the full index on [AgentsPulse](/).

## References {#references}

1. Google Search Help — [Get AI-powered responses with AI Mode in Google Search](https://support.google.com/websearch/answer/16011537?hl=en&co=GENIE.Platform%3DDesktop) (Interactive visuals English signed-in requirement, prompt triggers, and Gemini 4 Hydrogen / Neon / Carbon availability; checked December 14, 2026).
2. Google Research — Yaniv Leviathan, Dani Valevski, Vishnu Natchu, and Yossi Matias, [Generative UI: A rich, custom, visual interactive user experience for any prompt](https://research.google/blog/generative-ui-a-rich-custom-visual-interactive-user-experience-for-any-prompt/) (November 18, 2025; three-stage pipeline diagram and latency/accuracy limits).
3. Google Search Blog — [Use Canvas in AI Mode to get things done and bring your ideas to life, right in Search](https://blog.google/products-and-platforms/products/search/ai-mode-canvas-writing-coding/) (March 4, 2026; U.S. English Canvas rollout and code/preview toggle).
4. Google Workspace Updates — [Generate interactive simulations and models in the Gemini app](https://workspaceupdates.googleblog.com/2026/08/generate-interactive-simulations-and-models-in-the-Gemini-app.html) (August 24, 2026; Workspace and consumer availability).
5. ZHIWEI (Vibe Headbop) on DEV Community — [How we built a head bop video maker with no uploads (MediaPipe + MODNet in the browser)](https://dev.to/zhiwei_224e5e15600342dc0b/how-we-built-a-head-bop-video-maker-with-no-uploads-mediapipe-modnet-in-the-browser-2a32) (December 14, 2026; client-side segmentation, 7 MB MODNet matting, Web Audio, and MediaRecorder architecture).


