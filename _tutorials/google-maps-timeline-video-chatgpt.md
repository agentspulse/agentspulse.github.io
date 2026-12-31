---
layout: article-sky
article_variant: research-review
lang: en
title: "Google Maps Timeline Video with ChatGPT: Working Prompts, JSON Formats, and Privacy Fixes"
seo_title: "Google Maps Timeline Video: Working ChatGPT Prompts & Fixes"
description: "How to make a Google Maps Timeline video with ChatGPT: Android vs iOS JSON export, working offline prompts, privacy scrubbing, and browser visualizers."
keywords: "google maps timeline video, how to make google maps timeline video, google maps timeline to travel video, google maps timeline visualizer video, google maps timeline history video"
tags: [chatgpt, prompt-engineering, google-maps, video-workflow, privacy]
categories: [ai-agents]
permalink: /tutorials/google-maps-timeline-video-chatgpt/
thumbnail: "/images/google-maps-timeline-video-chatgpt/cover.png"
og_image: "/images/google-maps-timeline-video-chatgpt/cover.png"
date: 2026-12-31
last_modified_at: 2026-12-31
author_name: "AgentsPulse Editorial Team"
cover_alt: "Diagrammatic illustration of an on-device Google Maps Timeline JSON file passing through a privacy ring into a vertical 9:16 travel animation reel and three preview frames"
cover_width: 1200
cover_height: 675
zoomable_images: true
review_eyebrow: "Practical guide"
research_scope: "OpenAI Help Center (Sora discontinuation, Data Analysis, File Uploads FAQ, Data Controls, checked Dec 2026) · Google Maps Help on-device Timeline export · Android Timeline.json and iOS location-history.json field references · Client-side browser visualizer docs"
dek: "Turning a Google Maps Timeline export into a 9:16 travel video with ChatGPT works only when your prompt respects two constraints: OpenAI discontinued Sora in 2026, so ChatGPT renders frames in an offline Python sandbox, and Android and iOS export incompatible JSON schemas."
key_takeaways:
  - "OpenAI discontinued Sora's web and app experiences on April 26, 2026 and the Sora API on September 24, 2026; ChatGPT builds timeline videos through its Python Data Analysis sandbox or by generating standalone HTML/SVG code."
  - "ChatGPT's Python sandbox has no outbound internet access, which breaks viral prompts that ask for live satellite map tiles or online reverse geocoding."
  - "Android exports an object keyed by semanticSegments with degree-symbol coordinates; iPhone exports a bare JSON array with geo:lat,lng strings and string-encoded numbers."
  - "Raw Android exports include userLocationProfile.frequentPlaces labeled HOME and WORK, and personal ChatGPT accounts enable model-training sharing by default unless disabled in Data controls or run in Temporary Chat."
  - "If you want real street or satellite tiles without uploading GPS history to an AI cloud, browser-local visualizers render H.264 MP4s on your device while contacting map tile servers only for viewed regions."
article_toc:
  - id: "how-to-make-a-google-maps-timeline-video-with-chatgpt"
    label: "How ChatGPT renders it"
  - id: "google-maps-timeline-history-video-formats-android-vs-iphone-json"
    label: "Android vs iPhone JSON"
  - id: "google-maps-timeline-to-travel-video-working-chatgpt-prompts"
    label: "Working ChatGPT prompts"
  - id: "google-maps-timeline-privacy-before-uploading-to-chatgpt"
    label: "Privacy & local scrubber"
  - id: "google-maps-timeline-visualizer-video-vs-chatgpt-prompt-workflow"
    label: "Visualizer vs ChatGPT"
  - id: "google-maps-timeline-video-faq"
    label: "Timeline video FAQ"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/claude-code-video-editing/"
    title: "Claude Code Video Editing with ffmpeg-skill"
    description: "Local FFmpeg rendering pipelines, Reels presets, and verification checks on a Mac."
  - url: "/tutorials/openai-private-inference/"
    title: "OpenAI Private Inference vs ZDR"
    description: "How OpenAI handles data retention, confidential computing, and consumer vs workspace privacy."
  - url: "/tutorials/chatgpt-dotmail/"
    title: "ChatGPT Dotmail Privacy Rules"
    description: "Account-level privacy boundaries and automation controls in personal ChatGPT workspaces."
---

Making a **Google Maps Timeline video** with ChatGPT requires working around two technical limits that most viral year-end tutorials skip. OpenAI discontinued Sora's web and mobile apps on April 26, 2026 and shut down the Sora API on September 24, 2026, leaving ChatGPT without a native text-to-video model. When you upload a location-history file and ask for a vertical travel reel, ChatGPT falls back to its sandboxed Python environment (Data Analysis, formerly Code Interpreter) to draw frames with libraries such as Matplotlib or Pillow and encode an MP4, or it writes a single-file HTML animation for your browser.

Because that Python container runs without outbound internet access, copying a trending prompt that asks ChatGPT for "real satellite imagery" and automatic city reverse-geocoding either errors out or produces a blank route line on a plain background. The same prompt also fails silently on iPhones when it assumes Android's `semanticSegments` JSON wrapper. Working around both constraints comes down to picking the right rendering path, matching the exact phone export schema, and scrubbing home coordinates before anything leaves your device; you can browse related coding and media tool workflows on the [AgentsPulse home page](/).

## How to make a Google Maps Timeline video with ChatGPT

Export your phone's Timeline JSON, scrub home coordinates locally, upload the trimmed file to ChatGPT Data Analysis, inspect three preview stills first, and render a 9:16 H.264 MP4 on an offline dark vector canvas—or generate a zero-upload offline HTML animation.

Three execution paths exist in practice, and each places your raw GPS data on a different side of the trust boundary:

<img src="/images/google-maps-timeline-video-chatgpt/timeline-video-pipeline.png" alt="Architecture diagram comparing three Google Maps Timeline video rendering paths: local privacy scrubber feeding ChatGPT offline Python sandbox MP4, zero-upload offline HTML generator, and client-side browser visualizer" width="1600" height="886" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Three ways to turn on-device Google Maps Timeline data into a vertical travel video, showing why live satellite tiles fail inside ChatGPT's offline Python sandbox and where raw coordinates leave your machine. Based on OpenAI Help Center docs and Google Maps Timeline export specs.*

OpenAI's Data Analysis documentation confirms that ChatGPT accepts `.json` files inside a stateful Jupyter environment and iterates on Python scripts to generate downloadable output files. OpenAI's File Uploads FAQ caps individual files at **512 MB** and text-based documents at **2 million tokens**. Multi-year raw location exports easily bloat into tens or hundreds of megabytes of repetitive timestamps, so compressing the file into a `.zip` or filtering it down to a single year (such as January 1 to December 31, 2026) before upload avoids timeouts and container memory limits.

Unlike dedicated generative video models analyzed in our [Muse Video 2 benchmark audit](/tutorials/muse-video-2-benchmark/), ChatGPT's Python container draws deterministic 2D graphics frame by frame. That makes it reliable for accurate distance counters and trip dates, provided you ask for vector geometry and clean typography instead of network-fetched satellite tiles. If you prefer running local FFmpeg pipelines directly from a coding agent on your laptop instead of inside a cloud container, compare this setup with our [local Claude Code video editing walkthrough with ffmpeg-skill](/tutorials/claude-code-video-editing/).

<p><strong>Automating route scripts across models.</strong> If you test the same timeline JSON parser or HTML animation prompt across multiple frontier models rather than staying inside one chat interface, a shared API gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=google-maps-timeline-video-chatgpt"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> provides a single endpoint as an option.</p>

## Google Maps Timeline history video formats: Android vs iPhone JSON

Google Maps Timeline history exports use four incompatible JSON structures depending on whether you exported from Android, iPhone, or legacy Google Takeout, so any ChatGPT prompt that assumes one fixed key such as `semanticSegments` will fail or calculate 0 km on other devices.

Since Google migrated Timeline off its cloud servers and onto individual phones (requiring Google Maps 11.106+ on Android or 6.93+ on iOS, with Android Go unsupported), the old desktop web Timeline is gone. Users who try Google Takeout after migrating receive only a placeholder `Encrypted Backups.txt` file stating that encrypted backups live on Google servers, rather than raw coordinates. You must export directly from the handset that recorded your trips.

### Exporting on Android and iPhone

- **Android (system Settings, not inside Maps):** Open phone **Settings → Location → Location services → Timeline → Export Timeline data → Continue → Save**. Most devices save the file to Downloads as `Timeline.json` (localized filenames such as `Vos trajets.json` appear on non-English devices).
- **iPhone and iPad (inside Google Maps):** Open **Google Maps → profile picture → Settings → Location & Privacy** (labeled **Personal content** on older builds) **→ Export Timeline data → Save to Files**. Avoid the two delete buttons immediately below the export control. iOS commonly names the file `location-history.json`.

### Four JSON schemas your ChatGPT prompt must handle

Third-party parser documentation maintained by Time-Mile, TimelineMap, and Dawarich shows why a single-platform parser breaks when users share prompts across Android and iOS:

| Export format | Source | Root structure | Coordinate encoding | Numeric & privacy quirks |
|---|---|---|---|---|
| **Android on-device** (`Timeline.json`) | Phone System Settings | JSON object with `semanticSegments`, `rawSignals`, `userLocationProfile` | Degree strings: `"35.6586°, 139.7454°"` | `distanceMeters` is numeric; `userLocationProfile.frequentPlaces` explicitly tags `HOME` and `WORK` |
| **iOS on-device** (`location-history.json`) | Google Maps iOS app | Bare JSON array `[ ... ]` (no wrapper key) | Geo URIs: `"geo:37.375163,-122.046013"` | Distance and probability fields are encoded as strings; must cast to `float()` |
| **Legacy Takeout** (`Records.json`) | `takeout.google.com` (pre-migration) | JSON object with `locations` array | Integers (`latitudeE7` / `longitudeE7`, divide by `1e7`) | Raw GPS pings only; files often exceed 100–500 MB and lack trip labels |
| **Legacy Semantic** (`YYYY_MONTH.json`) | `takeout.google.com` (monthly folder) | JSON object with `timelineObjects` array | E7 integers inside `placeVisit` / `activitySegment` | Summary points only; drops fine-grained driving/walking breadcrumbs |

Notice two practical traps in that table. First, an iPhone export has no top-level `semanticSegments` key—your ChatGPT script must inspect whether the JSON root is a `list` or a `dict` before iterating. Second, iOS encodes coordinates with a `geo:` prefix and stores numbers as strings, while Android appends degree symbols (`°`) and spaces. Instructing ChatGPT to inspect the first three records and print a schema summary before rendering eliminates most silent zero-trip errors.

## Google Maps Timeline to travel video: working ChatGPT prompts

Use a two-stage Python Data Analysis prompt (schema inspection plus three preview stills before rendering an offline dark vector MP4) for real GPS files, or a zero-upload HTML prompt when you only want to share city names and dates.

Both prompts below replace vague viral phrasing ("real satellite imagery", "cinematic 3D map") with constraints that match what ChatGPT can reliably execute. As we found in our [prompting trade-offs guide for frontier coding models](/tutorials/prompting-claude-opus-5-6/), specifying explicit schema checks and staged verification cuts silent retries dramatically.

### Prompt 1: ChatGPT Data Analysis MP4 prompt (offline vector canvas)

Upload your **trimmed** 2026 JSON (or ZIP) first, then paste this prompt. It forces ChatGPT to detect Android vs. iOS schemas, skip network calls, drop GPS teleport glitches, and show three preview images before spending container CPU on full MP4 encoding:

```text
Use the Python tool to process the uploaded Google Maps Timeline file and build a 9:16 vertical travel recap video for 2026.

STAGE 1 — INSPECT & VERIFY (run first, stop before rendering video):
1. Detect root schema automatically:
   - Android on-device: root dict with "semanticSegments" and coordinates formatted like "35.6586°, 139.7454°"
   - iOS on-device: bare root JSON array with coordinates formatted like "geo:37.375163,-122.046013" and string-encoded numbers
   - Legacy Takeout: "timelineObjects" or "locations" with latitudeE7 / longitudeE7
2. Filter to 2026-01-01 through 2026-12-31. Ignore GPS jumps implying speeds > 1,000 km/h.
3. Privacy mask: find the highest-frequency stay cluster (or use my provided home center) and drop every point within 5 km of it. Keep only trips that travel > 50 km away from that home cluster.
4. Print a verification table: detected schema, total valid trips, total distance (km), bounding box, and date range.
5. Render 3 static preview PNG frames (start, midpoint, final full-year zoom-out) at 1080x1920 on an offline dark cartographic canvas (#0B1020 background, subtle lat/lon grid, glowing route lines, moving white marker, top live km counter + month label, bottom progress bar). Do NOT attempt to download external satellite tiles or call online geocoding APIs.

STAGE 2 — RENDER MP4 (run only after I approve the 3 preview stills):
- Export 1080x1920 (9:16), 24 fps, 25–30 seconds, H.264 MP4 (yuv420p) with a 4-second final zoom-out showing all 2026 routes together.
- Provide a direct download link for the final MP4 and the Python script.
```

Why the two-stage split matters: ChatGPT's Python container times out if idle (~20 minutes) and can exhaust execution time if it renders 900+ frames at 30 fps before discovering that your iOS timestamps parsed incorrectly. Rendering at **24 fps for 25–30 seconds** cuts frame count by 20% compared to 30 fps while staying smooth for Instagram Reels and YouTube Shorts. Just as [OpenAI's 1,819-scientist ChatGPT study found a 32% correction rate on analytical outputs](/tutorials/chatgpt-for-academic-researchers/), checking the trip summary table before rendering catches inflated mileage from airport Wi-Fi jumps or timezone boundary bugs.

### Prompt 2: Zero-upload ChatGPT prompt (single offline HTML file)

If you do not want your raw coordinates leaving your device at all, keep `Timeline.json` off ChatGPT. List 3–12 major stops and approximate distances yourself, and ask ChatGPT for a single offline HTML file that plays in any phone or desktop browser:

```text
Create a single, self-contained offline HTML file (inline SVG, CSS, and JavaScript—zero external libraries, zero network requests, no API keys) that plays a 28-second vertical 9:16 travel timeline animation for these 2026 trips:

1. Tokyo -> Kyoto (Jan 14, 460 km)
2. Kyoto -> Osaka (Jan 18, 55 km)
3. Tokyo -> Seoul (May 3, 1,160 km)
4. Seoul -> Busan (May 7, 325 km)
5. Tokyo -> Sapporo (Oct 11, 830 km)

Visual rules:
- Deep slate background (#0F172A), clean light-blue curved route arcs, glowing moving dot, and high-contrast city labels that never overlap.
- Top HUD: animated cumulative km counter + current month/year.
- Timing: 0–24s draw each leg smoothly in chronological order; 24–28s zoom out slightly and hold the complete route with total distance and city count.
- Controls below the 9:16 frame: Play, Pause, Replay, and a "Hide Controls (for screen recording)" toggle.
```

Open the downloaded `.html` file in Safari or Chrome, toggle controls off, and capture a 28-second screen recording (or convert it locally with FFmpeg). No location history ever touches a third-party server.

## Google Maps Timeline privacy before uploading to ChatGPT

Uploading an unedited `Timeline.json` to ChatGPT exposes your exact home address, workplace, daily schedule, and Wi-Fi/GPS trails—and asking ChatGPT inside the prompt to "hide my home" only masks pixels *after* the raw coordinates have already been transmitted to cloud servers.

Two official facts from OpenAI's Help Center govern what happens to uploaded files:

- **Default model-training opt-in on personal accounts:** On personal ChatGPT Free, Plus, and Pro workspaces, **Improve the model for everyone** is enabled by default. Prompts and uploaded files can be used to train models unless you switch that toggle off under **Settings → Data controls**. (ChatGPT Business, Enterprise, Edu, and the API Platform opt out of training by default.)
- **Temporary Chat retention window:** Starting a **Temporary Chat** keeps the conversation out of your chat history, disables memory updates, and excludes the upload from model training, though OpenAI states it may retain a copy for up to 30 days for safety monitoring. For deeper context on how consumer settings compare to enterprise isolation, see our analysis of [OpenAI Private Inference vs ZDR](/tutorials/openai-private-inference/) and [ChatGPT personal workspace privacy controls](/tutorials/chatgpt-dotmail/).

Even with training disabled, uploading a multi-year raw export is unnecessary. Run this short local Python scrubber on your laptop first—it strips Android's `rawSignals` and `userLocationProfile` (which explicitly contains `HOME`/`WORK` coordinates), filters to 2026, and removes points within a 5 km radius of your home coordinates before anything leaves your machine:

```python
import json, math, re, sys

HOME_LAT, HOME_LNG = 35.6812, 139.7671  # Replace with your approximate home center
MASK_KM = 5.0
YEAR = "2026"

def parse_latlng(val):
    if not isinstance(val, str):
        return None
    if val.startswith("geo:"):
        lat, lng = val[4:].split(",")[:2]
        return float(lat), float(lng)
    nums = re.findall(r"-?\d+\.\d+", val)
    return (float(nums[0]), float(nums[1])) if len(nums) >= 2 else None

def haversine_km(a, b):
    r = 6371.0
    lat1, lon1, lat2, lon2 = map(math.radians, (*a, *b))
    dlat, dlon = lat2 - lat1, lon2 - lon1
    h = math.sin(dlat / 2) ** 2 + math.cos(lat1) * math.cos(lat2) * math.sin(dlon / 2) ** 2
    return 2 * r * math.asin(math.sqrt(h))

with open(sys.argv[1], "r", encoding="utf-8") as f:
    raw = json.load(f)

segments = raw.get("semanticSegments", []) if isinstance(raw, dict) else raw
cleaned = []
for seg in segments:
    if not str(seg.get("startTime", "")).startswith(YEAR):
        continue
    entry = {"startTime": seg.get("startTime"), "endTime": seg.get("endTime")}
    visit = seg.get("visit", {}).get("topCandidate", {})
    v_pt = parse_latlng(visit.get("placeLocation", {}).get("latLng") or visit.get("placeLocation"))
    if v_pt:
        if haversine_km(v_pt, (HOME_LAT, HOME_LNG)) < MASK_KM:
            continue
        entry["visit"] = {"latLng": f"{v_pt[0]:.3f},{v_pt[1]:.3f}"}
    act = seg.get("activity")
    if isinstance(act, dict):
        s_pt = parse_latlng((act.get("start") or {}).get("latLng") if isinstance(act.get("start"), dict) else act.get("start"))
        e_pt = parse_latlng((act.get("end") or {}).get("latLng") if isinstance(act.get("end"), dict) else act.get("end"))
        if (s_pt and haversine_km(s_pt, (HOME_LAT, HOME_LNG)) < MASK_KM) or (e_pt and haversine_km(e_pt, (HOME_LAT, HOME_LNG)) < MASK_KM):
            continue
        entry["activity"] = {
            "start": f"{s_pt[0]:.3f},{s_pt[1]:.3f}" if s_pt else None,
            "end": f"{e_pt[0]:.3f},{e_pt[1]:.3f}" if e_pt else None,
            "distanceMeters": act.get("distanceMeters"),
        }
    if "visit" in entry or "activity" in entry:
        cleaned.append(entry)

with open("timeline-2026-scrubbed.json", "w", encoding="utf-8") as out:
    json.dump({"semanticSegments": cleaned}, out)
print(f"Saved {len(cleaned)} scrubbed 2026 segments to timeline-2026-scrubbed.json")
```

Rounding coordinates to 3 decimal places (~110 m precision) and stripping `rawSignals` typically shrinks a 30–50 MB export to a few hundred kilobytes, making ChatGPT uploads fast while removing street-level home fingerprints.

## Google Maps Timeline visualizer video vs ChatGPT prompt workflow

Pick a client-side **Google Maps Timeline visualizer** for real OSM or CARTO map tiles and zero-upload MP4 export in under two minutes; pick **ChatGPT** for custom Python styling, bespoke trip filters, or standalone offline HTML animations.

| Criterion | ChatGPT Data Analysis (MP4) | ChatGPT Zero-Upload (HTML) | Client-Side Browser Visualizer (e.g., MahlerLab, Roamlapse) |
|---|---|---|---|
| **Raw JSON leaves device?** | Yes (unless scrubbed locally first) | No (manual city list only) | No — parsed and rendered in local browser |
| **Real map / satellite tiles** | No (offline Python sandbox) | No (inline SVG/vector map) | Yes (requests OSM / CARTO / OpenFreeMap tiles for viewed bounds) |
| **Android & iOS schema handling** | Requires explicit parser instructions in prompt | N/A | Auto-detects `Timeline.json`, `location-history.json`, and legacy Takeout |
| **Visual customization** | High (any Python/Matplotlib layout, custom HUD) | High (full CSS/SVG control) | Preset themes (dark, paper, 3D globe, portrait/landscape) |
| **Watermark & cost** | Free / Plus limits; no watermark | Free; no watermark | Open-source tools like MahlerLab Timeline Visualizer export free H.264 MP4 with no watermark |
| **Best for** | Stylized data stories, custom trip filters, Python scripts | Quick shareable recaps with strict zero-GPS privacy | Fast, accurate real-map 2026 travel reels |

Browser-local visualizers still have one network boundary: although your `Timeline.json` never uploads to the tool's server, fetching map tiles sends the bounding box of viewed regions and your IP address to the underlying tile provider (such as OpenStreetMap, CARTO, or OpenFreeMap). That remains a far narrower exposure than uploading a full JSON containing `HOME`/`WORK` tags and raw timestamps to a cloud AI chat, and for most users trying to make a real-map 2026 recap reel, a local browser visualizer delivers better visual polish in less time than fighting ChatGPT's offline Python container.

## Google Maps Timeline video FAQ

### Can ChatGPT generate a Google Maps Timeline video directly with real satellite maps?

No. OpenAI discontinued Sora's web/app on April 26, 2026 and its API on September 24, 2026, so ChatGPT does not render timeline clips with a native video model. It uses its sandboxed Python Data Analysis container, which has no outbound internet access and therefore cannot fetch live satellite tiles. Use a dark offline vector canvas in ChatGPT, or switch to a browser-local Timeline Visualizer if you need real map tiles.

### Why did my Google Takeout export only contain Encrypted Backups.txt?

After Google moved Timeline storage from Google servers onto individual phones, Google Takeout stopped exporting full location history for migrated accounts and outputs an `Encrypted Backups.txt` stub instead. Export directly from the phone that recorded your trips: **Settings → Location → Location services → Timeline → Export Timeline data** on Android, or **Google Maps → Profile → Settings → Location & Privacy → Export Timeline data** on iPhone.

### Why does ChatGPT say it found zero trips in my iPhone Timeline export?

Most viral prompts assume Android's `Timeline.json` schema, which wraps trips inside a top-level `"semanticSegments"` object with degree-symbol coordinates (`"35.65°, 139.74°"`). iPhone's `location-history.json` is a bare JSON array with `"geo:lat,lng"` strings and string-encoded numbers. Add Stage 1 schema detection (as in Prompt 1 above) so ChatGPT checks whether the root is a list or a dictionary before parsing.

## References

1. OpenAI Help Center, *What to know about the Sora discontinuation* (updated Dec 2026): [https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation)
2. OpenAI Help Center, *Data analysis with ChatGPT* & *File Uploads FAQ* (updated Dec 2026): [https://help.openai.com/en/articles/8437071-data-analysis-with-chatgpt](https://help.openai.com/en/articles/8437071-data-analysis-with-chatgpt)
3. OpenAI Help Center, *Data controls in ChatGPT* & *How OpenAI handles data in consumer services* (updated Dec 2026): [https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt](https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt)
4. Google Maps Help, *Manage your Google Maps Timeline* (Android & iOS on-device storage and backup): [https://support.google.com/maps/answer/6258979](https://support.google.com/maps/answer/6258979)
5. Time-Mile & TimelineMap.app, *Google Maps Timeline.json format: field reference* (updated Oct 2026): [https://time-mile.com/guides/timeline-json-format/](https://time-mile.com/guides/timeline-json-format/)

