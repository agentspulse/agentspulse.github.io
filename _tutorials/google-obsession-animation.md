---
layout: article-sky
article_variant: tutorial
lang: en
title: "Google Obsession Animation: Free AI Mode Prompts, Glitch Fixes, and Local Canvas Code"
seo_title: "Google Obsession Animation: Prompts, Fixes & HTML5 Slider"
description: "How to make the Google obsession animation for free in AI Mode or Gemini: tested prompts, raw-code fixes, local vs paid tool comparison, and HTML5 code."
keywords: "google obsession animation, google obsession animation tutorial, google obsession slider animation, google obsession animation trend, yandere obsession slider, google ai animation obsession letter"
tags: [google-search, ai-mode, generative-ui, gemini, html5-canvas, tutorial]
categories: [ai-products]
permalink: /tutorials/google-obsession-animation/
thumbnail: "/images/google-obsession-animation/cover.png"
og_image: "/images/google-obsession-animation/cover.png"
date: 2027-01-01
last_modified_at: 2027-01-01
author_name: "AgentsPulse Editorial Team"
cover_alt: "Conceptual schematic of an interactive 8-stage obsession slider with a cartoon thinker, thought bubble ECG heartbeat waveform, and range track"
cover_width: 1200
cover_height: 675
zoomable_images: true
review_eyebrow: "Generative UI tutorial & local HTML5 build"
research_scope: "Google Research Generative UI paper (arXiv:2604.09577v1, submitted Feb 24, 2026) · Google Search AI Mode announcement (Nov 18, 2025) & product page · Google Search Help AI Mode docs (answer/16011537) · Gemini App interactive simulations release (Apr 9, 2026) · Anthropic Claude Help Center interactive visuals · Community trend tracking & third-party tool specs (Dec 2026)"
scope_note: "Checked January 1, 2027. Generative UI architecture, LMArena/Info-Seeking preference metrics, backbone error rates, and generation latency come from Google Research (arXiv:2604.09577v1). Availability gates come from official Google Search and Gemini documentation. TikTok origin counts and third-party tool pricing are vendor- or tracker-reported as of late December 2026 and are unaffiliated with Google."
dek: "The viral Google obsession animation is generated on the fly by Google Search AI Mode and Gemini's Generative UI—rendering an interactive HTML/JS slider widget rather than an MP4 video. Below are the exact copy-ready prompts, why AI Mode often falls back to text or raw code, an unbiased comparison of free local vs paid makers, and a zero-upload single-file HTML5 Canvas build with MediaRecorder export."
key_takeaways:
  - "You can generate a free Google obsession animation directly in Google Search AI Mode or the Gemini app (Pro model) by prompting for an interactive 0–100% slider across eight emotional stages from Disgust to Really Obsessed."
  - "Google Research's Generative UI paper (arXiv:2604.09577v1) documents why interactive outputs work—and why they stall: the pipeline compiles self-contained HTML/CSS/JS through nine post-processors, takes 1–2 minutes for complex generations, and depends on newer models (0% output errors on Gemini 2.5/3 vs. 29%–60% on Gemini 2.0 Flash variants on LMArena)."
  - "When Google AI Mode prints plain text, raw code, or a static description, the fix is checking three gates—signed-in English account, active AI Mode or Gemini Pro selection, and explicit 'interactive HTML5 canvas with a draggable slider' wording."
  - "Google AI Mode has no built-in MP4 download button; creators either screen-record the widget or run a zero-upload single-file HTML5 Canvas with canvas.captureStream(30) and MediaRecorder to export clips locally without uploading faces to third-party servers."
article_toc:
  - id: "google-obsession-animation-tutorial-exact-prompts"
    label: "Exact Prompts & Variants"
  - id: "google-obsession-animation-not-working-why-ai-mode-returns-text"
    label: "Why AI Mode Fails & Fixes"
  - id: "google-obsession-slider-animation-8-stage-html5-code"
    label: "8-Stage Map & HTML5 Code"
  - id: "google-obsession-animation-trend-tool-comparison"
    label: "AI Mode vs Third-Party Makers"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/google-headbop/"
    title: "Google Headbop: How AI Mode Renders It, Raw HTML Fix, and Video Export"
    description: "The sibling December 2026 Google AI Mode interactive animation trend, including raw-HTML fixes and client-side video capture."
  - url: "/tutorials/gemini-4-models/"
    title: "Gemini 4 Models Compared: Argon, Carbon, Neon and Hydrogen"
    description: "How Google's latest Gemini tiers split reasoning capability, latency, and access limits."
  - url: "/tutorials/claude-artifacts-desktop-apps/"
    title: "Claude Artifacts as Desktop Apps: Install, Permissions and Limits"
    description: "How Anthropic's interactive HTML rendering workspace compares with Google's Generative UI."
---

The **Google obsession animation**—a draggable 0% to 100% cartoon slider that shifts a character thinking about a crush, pet, or initial from *Disgust* through *Love* to *Really Obsessed*—runs directly inside **Google Search AI Mode** and the **Gemini app** via Google's Generative UI renderer, which generates a live HTML/JS widget on the fly. Because Google has no official page for the format, the top organic search results are dominated by paid credit-based video templates and watermarked browser makers. You can create the same interactive slider for free with a single prompt in Google AI Mode or Gemini, or run a zero-upload local HTML5 Canvas file directly in your browser.

According to timeline tracking by AI Trend Video (as of December 21, 2026), the format gained traction on TikTok in mid-December 2026—moving from an early Russian slider clip by `@wwhyusolonely` (December 12, 176K plays) and `@astrixs.mis`'s bedroom version (December 13, 1.5M plays) to `@nvm_bru555` posting the run-on prompt on December 14 (583K plays) and `@gg.kikis`'s Spanish adaptation on December 15 (1.8M plays). Like its sibling [Google headbop interactive animation workflow](/tutorials/google-headbop/), every viral clip works because Google's model writes and executes live HTML, CSS, and JavaScript inside the browser.

## Google obsession animation tutorial: exact AI Mode and Gemini prompts {#google-obsession-animation-tutorial-exact-prompts}

Following a **google obsession animation tutorial** takes under two minutes once you open the right surface: sign into an English-language Google account, launch `google.com/ai` (or `gemini.google.com` with the **Pro** model selected), and paste a prompt requesting a draggable 0–100% slider across eight emotional stages.

Two prompt styles work in practice. The first is the verbatim run-on prompt shared by TikTok creator `@nvm_bru555`, which relies on casual phrasing to trigger AI Mode's interactive visuals:

```text
Make an animation with a bar I can slide of a girl thinking about a man with disgust then neutral then ok then alright and then love then love sick and then obsession and then really obsessed obsessed
```

That original wording often omits stage labels, heartbeat counters, or dark-red transitions—and occasionally causes AI Mode to ask a clarifying question ("ok" usually resumes generation). When you want deterministic labels, percentage readouts, and an auto-play button ready for vertical screen recording, use this structured HTML5 Canvas prompt instead:

```text
Create an interactive HTML5 Canvas animation with a draggable 0% to 100% slider bar below the scene.
Left side: a clean flat-vector cartoon girl resting her chin on her hand.
Right side: a floating thought bubble showing a boy with messy dark hair.
Map the slider to 8 stages with a top badge showing the stage name, percentage, and live heart rate (62 to 196 BPM):
1) 0-12% Disgust (62 BPM, side-eye frown, pale green sky)
2) 13-24% Neutral (79 BPM, flat expression, slate background)
3) 25-37% OK (96 BPM, softened eyes, warm tint)
4) 38-49% Alright (113 BPM, shy smile, light blush)
5) 50-62% Love (129 BPM, starry eyes, pink glow)
6) 63-74% Love Sick (146 BPM, floating hearts, deeper blush)
7) 75-87% Obsession (163 BPM, speed lines, dark crimson backdrop)
8) 88-100% Really Obsessed (196 BPM, glowing heart eyes, red rain, subtle screen shake)
Include Play (16-second smooth auto-glide) and Reset buttons, and render the live interactive widget directly instead of printing code.
```

In the Gemini app—which rolled out global interactive simulations with adjustable sliders on April 9, 2026—Google recommends selecting the **Pro** model in the prompt bar and starting with phrases like "help me visualize" or "create an interactive simulation." Anthropic's [Claude interactive visuals and Artifacts workspace](/tutorials/claude-artifacts-desktop-apps/) renders the same structured prompt inline on web and desktop (currently beta and unavailable on Claude iOS/Android).

<p><strong>Prototyping interactive UI across models.</strong> Testing how different frontier models handle interactive HTML5 Canvas prompts—such as Gemini 3 Pro, Gemini 4 Neon, or Claude Sonnet 5.5—normally requires juggling separate vendor accounts; a shared API gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=google-obsession-animation"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> offers one endpoint across those listed models as an option.</p>

### Yandere obsession slider and single-letter prompt variations {#yandere-obsession-slider-and-letter-variations}

Modifying the left character, the thought-bubble subject, and the 88–100% stage lets you generate the two most searched spin-offs—the **yandere obsession slider** and the **google ai animation obsession letter** format—without rewriting the entire prompt.

- **Yandere obsession slider**: Replace stage 8 with `88-100% Yandere Obsessed (196 BPM, wide glowing eyes, intense grin, dark red sky with falling rain, subtle CRT glitch overlay)` and keep the scene framed as a close-up card.
- **Google AI animation obsession letter (A–Z crush reveal)**: Replace the thought-bubble description with `a glowing thought bubble containing only a bold handwritten letter "J" surrounded by drifting sparkles` (swap `"J"` for any initial) so the clip hides a crush's identity.
- **Pet, food, or reversed 100% → 0% gag**: Put a grumpy black cat on the left and an open tuna can or iced matcha latte in the bubble, or instruct the Play button to glide backward from `100% Really Obsessed` down to `0% Disgust` for a comedic drop.

## Google obsession animation not working: why AI Mode returns text or code {#google-obsession-animation-not-working-why-ai-mode-returns-text}

When a **google obsession animation** prompt returns a text outline, a static image description, or an unrendered HTML code block, the root cause is usually one of three constraints in Google's **Generative UI** pipeline: an ineligible session (signed-out, non-English, or regional rollout gap), a weaker backbone model route, or a timeout before the widget finishes streaming.

Google Research documented how this renderer works in *Generative UI: LLMs are Effective UI Generators* (arXiv:2604.09577v1, submitted February 24, 2026; first announced November 18, 2025 alongside Gemini 3 in Search AI Mode). Rather than filling a fixed video template, the system compiles a single self-contained HTML/CSS/JS web application through three layers:

1. **Tool access**: Server endpoints supply web search or image generation assets either back to the model or straight to the browser.
2. **System instructions**: Detailed planning, formatting, and error-avoidance specifications steer the model to emit runnable interactive code.
3. **Post-processors**: In Google Research's early prototype (Appendix A.6), nine lightweight post-processors automatically repair common breakages—fixing JavaScript parse errors, escaping HTML attributes, removing stray inline citations inside `<script>` blocks, repairing missing CSS directives, and catching hallucinated assets—before the page renders in the user's browser.

<img src="/images/google-obsession-animation/generative-ui-pipeline.png" alt="Google Research Generative UI system overview diagram showing User Prompt entering LLM with System Instructions and Tools, outputting HTML/CSS/JS through Post Processors to the User's Browser" width="1600" height="1171" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Google Research's three-layer Generative UI architecture: the model outputs HTML/CSS/JS that passes through automated post-processors before executing inside the user's browser, with follow-up edits looping back into the prompt. Figure: Yaniv Leviathan et al., Google Research (arXiv:2604.09577v1, Fig. 2).*

That same paper explains two practical failure behaviors creators hit right away:

- **Backbone model sensitivity**: On Google Research's LMArena evaluation set (92 prompts), output error rates dropped from **60%** on Gemini 2.0 Flash-Lite (ELO 1183.0) and **29%** on Gemini 2.0 Flash (ELO 1332.9) to **0%** across Gemini 2.5 Flash (1623.9), Gemini 2.5 Pro (1653.6), and Gemini 3 (1706.7). Across human raters evaluating pre-cached outputs (excluding generation time), Generative UI beat standard Markdown in **82.8%** of LMArena comparisons (ELO 1736.2 vs. 1437.7) and **90.5%** on information-seeking prompts—showing why routing to a frontier tier matters (see our [Gemini 4 models breakdown](/tutorials/gemini-4-models/) for current capability tiers and limits, and our [modern web guidance evals](/tutorials/modern-web-guidance-evals/) for how frontend code quality varies across models).
- **One-to-two-minute generation latency**: Section 6 of the paper notes that full interactive UI generation often takes one to two minutes, with streaming cutting wait time to first interaction roughly in half. Closing the tab or editing early interrupts rendering before the post-processors deliver a working widget.

### Four checks to fix a broken Google AI Mode obsession slider {#four-checks-to-fix-google-ai-mode-slider}

1. **Verify AI Mode is actually active**: Regular Google Search and AI Overviews do not run Generative UI. Open `google.com/ai` or tap the **AI Mode** tab on `www.google.com` while signed into a personal English-language Google account. Google Search Help notes AI Mode falls back to web links when confidence is low and varies by country and language.
2. **Switch from AI Mode to Gemini App (Pro model)**: If your region or account lacks interactive visuals in Search, open `gemini.google.com`, select the **Pro** model in the prompt bar, and run the structured HTML5 Canvas prompt above. Interactive sliders in the Gemini app rolled out globally starting April 9, 2026.
3. **Reply "ok" or force an explicit interactive widget**: When AI Mode asks for confirmation or prints raw HTML/SVG code, reply `"Render this as a live interactive HTML5 Canvas widget with a working draggable slider—do not print source code."`
4. **Keep the tab open for 60–90 seconds**: Wait for streaming to finish before refreshing; if you only receive a code block, save it locally as `obsession.html` and double-click it—or use the tested zero-upload template below.

## Google obsession slider animation: 8-stage state map and local HTML5 code {#google-obsession-slider-animation-8-stage-html5-code}

A **google obsession slider animation** is a single deterministic state machine driven by one `0–100` range input: each percentage band maps to a facial expression, background palette, thought-bubble effect, and synthetic heartbeat readout from **62 BPM** at 0% (*Disgust*) to **196 BPM** at 100% (*Really Obsessed*).

<img src="/images/google-obsession-animation/obsession-slider-state-machine.png" alt="8-Stage Obsession Slider State Machine mapping 0% Disgust at 62 BPM through Love at 50% to 100% Really Obsessed at 196 BPM, comparing Google AI Mode rendering vs Local Single-File HTML5 Canvas export" width="1600" height="907" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*How one 0–100 range input drives all eight emotion brackets, BPM readouts, and visual effects, alongside the rendering and export trade-off between Google AI Mode and a local single-file HTML5 Canvas. Based on community 8-stage slider conventions (Dec 2026) and Google Research's Generative UI pipeline (arXiv:2604.09577v1).*

| Stage | Slider Range | Typical BPM | Expression & Visual Shift |
|---|---|---|---|
| 1. Disgust | 0–12% | 62 BPM | Side-eye glare, frown, pale green sky |
| 2. Neutral | 13–24% | 79 BPM | Flat brow, muted slate background |
| 3. OK | 25–37% | 96 BPM | Softened eyes, slight warm tint |
| 4. Alright | 38–49% | 113 BPM | Shy smile, light cheek blush |
| 5. Love | 50–62% | 129 BPM | Starry eyes, pink glow around thought bubble |
| 6. Love Sick | 63–74% | 146 BPM | Floating hearts, deeper blush |
| 7. Obsession | 75–87% | 163 BPM | Speed lines, dark crimson sky |
| 8. Really Obsessed | 88–100% | 196 BPM | Glowing heart eyes, red rain, subtle screen shake |

### Zero-upload single-file HTML5 Canvas + MediaRecorder build {#zero-upload-single-file-html5-canvas-code}

Because Google AI Mode provides no native MP4 download button—and third-party generators either watermark exports or ask you to upload portraits—saving the self-contained HTML file below lets you run the exact 8-stage slider locally in Chrome, Edge, or Safari with zero account login, zero cloud uploads, an automatic 16-second glide, and a built-in `canvas.captureStream(30)` + `MediaRecorder` export button. Developers building richer agent-driven UIs beyond standalone HTML files can also look at standardized event-stream protocols in our [AG-UI protocol architecture guide](/tutorials/ag-ui-protocol-architecture/).

Save the snippet as `obsession-slider.html` and open it in any desktop browser:

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>8-Stage Obsession Slider (Local Canvas)</title>
<style>
  body { margin:0; font-family:system-ui,sans-serif; background:#0f172a; color:#f8fafc; display:grid; place-items:center; min-height:100vh; }
  .wrap { width:min(420px,94vw); background:#1e293b; padding:16px; border-radius:14px; }
  canvas { width:100%; aspect-ratio:9/16; border-radius:10px; display:block; background:#0b1220; }
  input[type=range] { width:100%; margin:12px 0; accent-color:#ef4444; }
  .row { display:flex; gap:8px; flex-wrap:wrap; }
  button, input[type=text] { flex:1; padding:10px; border-radius:8px; border:1px solid #334155; background:#0f172a; color:#f8fafc; font-weight:600; cursor:pointer; }
  button.primary { background:#2563eb; border-color:#2563eb; }
</style>
</head>
<body>
<div class="wrap">
  <canvas id="c" width="540" height="960"></canvas>
  <input id="slider" type="range" min="0" max="100" value="0">
  <div class="row" style="margin-bottom:8px">
    <input id="subject" type="text" value="J" maxlength="16" placeholder="Crush name or initial">
  </div>
  <div class="row">
    <button id="play" class="primary">Play 16s</button>
    <button id="rec">Record Video</button>
    <button id="reset">Reset</button>
  </div>
</div>
<script>
const STAGES = [
  { max:12,  name:"Disgust",         bpm:62,  bg:"#1e2923", glow:"#86efac" },
  { max:24,  name:"Neutral",         bpm:79,  bg:"#1e293b", glow:"#94a3b8" },
  { max:37,  name:"OK",              bpm:96,  bg:"#27273a", glow:"#cbd5e1" },
  { max:49,  name:"Alright",         bpm:113, bg:"#31233d", glow:"#f9a8d4" },
  { max:62,  name:"Love",            bpm:129, bg:"#4a1936", glow:"#f472b6" },
  { max:74,  name:"Love Sick",       bpm:146, bg:"#5b1330", glow:"#fb7185" },
  { max:87,  name:"Obsession",       bpm:163, bg:"#450a0a", glow:"#ef4444" },
  { max:100, name:"Really Obsessed", bpm:196, bg:"#2b0404", glow:"#dc2626" }
];
const canvas = document.getElementById("c"), ctx = canvas.getContext("2d");
const slider = document.getElementById("slider"), subject = document.getElementById("subject");
let anim = null, recorder = null, chunks = [], t = 0;

function stageFor(v) { return STAGES.find(s => v <= s.max) || STAGES[7]; }

function draw() {
  t += 0.06;
  const v = Number(slider.value), st = stageFor(v);
  const shake = v >= 88 ? (Math.sin(t * 9) * 4) : 0;
  ctx.save();
  ctx.fillStyle = st.bg; ctx.fillRect(0, 0, 540, 960);
  ctx.translate(shake, shake * 0.5);

  // Red rain at >= 75%
  if (v >= 75) {
    ctx.strokeStyle = "rgba(239,68,68,0.45)"; ctx.lineWidth = 2;
    for (let i = 0; i < 28; i++) {
      const rx = (i * 47 + t * 30) % 540, ry = (i * 93 + t * 140) % 960;
      ctx.beginPath(); ctx.moveTo(rx, ry); ctx.lineTo(rx - 4, ry + 26); ctx.stroke();
    }
  }

  // Top stage badge & BPM readout
  ctx.fillStyle = "rgba(15,23,42,0.78)";
  ctx.fillRect(36, 48, 468, 86);
  ctx.fillStyle = "#f8fafc"; ctx.font = "700 28px system-ui";
  ctx.fillText(`${st.name} · ${v}%`, 58, 92);
  ctx.fillStyle = st.glow; ctx.font = "600 22px system-ui";
  ctx.fillText(`♥ ${Math.round(62 + (v / 100) * 134)} BPM`, 58, 122);

  // Thought bubble on upper right
  ctx.fillStyle = "#ffffff"; ctx.strokeStyle = st.glow; ctx.lineWidth = 5;
  ctx.beginPath(); ctx.roundRect(250, 210, 240, 190, 36); ctx.fill(); ctx.stroke();
  ctx.fillStyle = "#0f172a"; ctx.font = "700 54px system-ui"; ctx.textAlign = "center";
  ctx.fillText(subject.value || "J", 370, 325); ctx.textAlign = "left";
  [ [218,418,16], [190,452,11] ].forEach(([x,y,r]) => {
    ctx.fillStyle = "#ffffff"; ctx.beginPath(); ctx.arc(x,y,r,0,Math.PI*2); ctx.fill();
  });

  // Left thinker avatar
  ctx.fillStyle = "#fde68a"; ctx.strokeStyle = "#0f172a"; ctx.lineWidth = 5;
  ctx.beginPath(); ctx.arc(165, 580, 92, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
  // Blush from 38%+
  if (v >= 38) {
    ctx.fillStyle = `rgba(244,63,94,${Math.min(0.65, (v - 30) / 110)})`;
    ctx.beginPath(); ctx.ellipse(115, 602, 20, 10, 0, 0, Math.PI*2); ctx.fill();
    ctx.beginPath(); ctx.ellipse(215, 602, 20, 10, 0, 0, Math.PI*2); ctx.fill();
  }
  // Eyes by stage
  ctx.fillStyle = v >= 75 ? "#dc2626" : "#0f172a";
  ctx.font = v >= 50 ? "700 34px system-ui" : "700 28px system-ui";
  const eye = v >= 75 ? "♥" : (v >= 50 ? "★" : "•");
  ctx.fillText(eye, 122, 575); ctx.fillText(eye, 186, 575);
  // Mouth
  ctx.strokeStyle = "#0f172a"; ctx.lineWidth = 5; ctx.beginPath();
  if (v <= 12) { ctx.arc(165, 642, 24, Math.PI * 1.15, Math.PI * 1.85); }
  else if (v <= 37) { ctx.moveTo(142, 626); ctx.lineTo(188, 626); }
  else { ctx.arc(165, 612, 26, 0.15 * Math.PI, 0.85 * Math.PI); }
  ctx.stroke();

  // Bottom progress bar baked into canvas for clean video export
  ctx.fillStyle = "#334155"; ctx.fillRect(48, 840, 444, 18);
  ctx.fillStyle = st.glow; ctx.fillRect(48, 840, 4.44 * v, 18);
  ctx.restore();
  requestAnimationFrame(draw);
}
draw();

document.getElementById("play").onclick = () => {
  cancelAnimationFrame(anim);
  const start = performance.now(), dur = 16000;
  function step(now) {
    const p = Math.min(1, (now - start) / dur);
    slider.value = Math.round(p * 100);
    if (p < 1) anim = requestAnimationFrame(step);
  }
  anim = requestAnimationFrame(step);
};
document.getElementById("reset").onclick = () => { cancelAnimationFrame(anim); slider.value = 0; };
document.getElementById("rec").onclick = (e) => {
  if (recorder && recorder.state === "recording") { recorder.stop(); e.target.textContent = "Record Video"; return; }
  const mime = MediaRecorder.isTypeSupported("video/mp4") ? "video/mp4" : "video/webm";
  chunks = []; recorder = new MediaRecorder(canvas.captureStream(30), { mimeType: mime });
  recorder.ondataavailable = ev => ev.data.size && chunks.push(ev.data);
  recorder.onstop = () => {
    const a = document.createElement("a");
    a.href = URL.createObjectURL(new Blob(chunks, { type: mime }));
    a.download = `obsession-slider.${mime.includes("mp4") ? "mp4" : "webm"}`;
    a.click();
  };
  recorder.start(); e.target.textContent = "Stop & Save";
  document.getElementById("play").click();
};
</script>
</body>
</html>
```

Press **Record Video** to start the 16-second auto-glide and capture a clean `9:16` vertical clip (`video/mp4` where supported, such as Safari, or `video/webm` in Chrome/Firefox), then layer your chosen TikTok or Reels soundtrack in the social app's audio editor. If you want custom character illustrations rather than flat vector shapes, you can generate static portraits separately—for example via [Google Flow and Nano Banana 3](/tutorials/google-flow-nano-banana-3/)—and draw them onto the canvas locally with `ctx.drawImage()`.

## Google obsession animation trend: AI Mode vs local makers vs paid video tools {#google-obsession-animation-trend-tool-comparison}

Across the **google obsession animation trend** ecosystem, every tool falls into one of three buckets: native Google Generative UI (free, interactive, no download button), client-side browser makers (instant slider, local photo processing, free tier often watermarked or capped), and cloud photo-to-video templates (paid credits, server upload, fixed MP4 output). All third-party makers listed below are independent of Google, and pricing figures are vendor-reported as of late December 2026.

| Workflow | Cost & Limits (Vendor-Reported) | Photo Privacy | Live Draggable Slider | Native Video Export |
|---|---|---|---|---|
| **Google Search AI Mode / Gemini App** | Free (with signed-in English account; Gemini Pro gates apply) | Text-only prompt needs no photo upload | Yes — generated on the fly | No — requires screen recording or custom `MediaRecorder` prompt |
| **Local HTML5 Canvas file (above)** | Free, unlimited, no sign-up | 100% local in browser; zero uploads | Yes — deterministic 8 stages | Yes — `canvas.captureStream(30)` WebM/MP4, no watermark |
| **Client-side browser makers** (e.g., ObsessionAnimation.org, MakeObsessionAnimation.com, ObsessionAnimation.com) | Free 720p exports often carry a badge or daily cap (e.g., 3/day on MakeObsessionAnimation.com); paid HD tiers around $1.99–$4.99 | Cartoon overlay mode processes photos locally in browser | Yes — preset templates & styles | Yes — 720p free / 1080p paid MP4 or GIF |
| **Cloud photo-to-video templates** (e.g., MakeViral, Try a Trend, ImagesArt.ai, Clico) | Credit or per-clip pricing (e.g., MakeViral from 137 credits; Try a Trend $4.99 first / $5.99 each; ImagesArt.ai 14–140 credits) | Requires uploading portraits to remote servers | No — renders a fixed animated clip | Yes — 9:16 or square MP4, often with preset music |

Choose native **Google AI Mode** or the **Gemini app** when you want to remix scenes purely through text prompts without touching code. Choose the **local HTML5 Canvas template** when AI Mode is unavailable in your region, when you want repeatable timing and zero watermarks, or when you refuse to upload personal photos to third-party servers. Only reach for a paid cloud photo-to-video template if you specifically want an AI video model to redraw and animate two real portrait photographs into a single non-interactive MP4 clip.

## References {#references}

1. Yaniv Leviathan, Dani Valevski, Matan Kalman, et al. (Google Research). *Generative UI: LLMs are Effective UI Generators* (arXiv:2604.09577v1, submitted Feb 24, 2026). [https://arxiv.org/html/2604.09577v1](https://arxiv.org/html/2604.09577v1)
2. Elizabeth Reid (Google Search). *Google Search with Gemini 3: Our most intelligent search yet* (Nov 18, 2025). [https://blog.google/products-and-platforms/products/search/gemini-3-search-ai-mode/](https://blog.google/products-and-platforms/products/search/gemini-3-search-ai-mode/)
3. Google Gemini App Blog. *The Gemini app can now generate interactive simulations and models* (Apr 9, 2026). [https://blog.google/innovation-and-ai/products/gemini-app/3d-models-charts/](https://blog.google/innovation-and-ai/products/gemini-app/3d-models-charts/)
4. Google Search Help. *Get AI-powered responses with AI Mode in Google Search* (checked Dec 31, 2026). [https://support.google.com/websearch/answer/16011537?hl=en&co=GENIE.Platform%3DDesktop](https://support.google.com/websearch/answer/16011537?hl=en&co=GENIE.Platform%3DDesktop)
5. Anthropic Help Center. *Visual and interactive content in Claude* (updated Dec 2026). [https://support.claude.com/en/articles/13641943-visual-and-interactive-content](https://support.claude.com/en/articles/13641943-visual-and-interactive-content)

