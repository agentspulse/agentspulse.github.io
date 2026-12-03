---
layout: article-sky
article_variant: research-review
lang: en
title: "Sans AI Font Code Audit: How RMIT's Anti-Scraping Extension Actually Works"
seo_title: "Sans AI Font Audit: Inside RMIT's Extension & 76-Glyph Gap"
description: "Code-level audit of RMIT and TBWA Australia's Sans AI font (Chrome extension v4.5.7): Social vs Web vs PDF modes, 3.69x text inflation, and the 76-glyph gap."
keywords: "sans ai font, sans ai, anti ai font, anti ai text, rmit sans ai chrome extension"
tags: [ai-security, web-scraping, typography, chrome-extension, content-protection]
categories: [ai-security]
permalink: /tutorials/sans-ai-font-architecture-audit/
thumbnail: "/images/sans-ai-font-architecture-audit/cover.png"
og_image: "/images/sans-ai-font-architecture-audit/cover.png"
date: 2026-12-03
last_modified_at: 2026-12-03
author_name: "AgentsPulse Editorial Team"
cover_alt: "Sans AI promotional banner reading 'A font for human beings. Unreadable by machines.' beside the split-glyph S icon"
cover_width: 1280
cover_height: 800
zoomable_images: true
paper_count: 1
research_scope: "Sans AI Chrome Extension v4.5.7 Source & TTF Inspection (Dec 3, 2026) · RMIT Official Launch Page · 2026 Anti-AI Font Comparison"
dek: "Unpacking RMIT and TBWA\\Australia's Sans AI v4.5.7 reveals three distinct obfuscation pipelines—a 100% reversible Unicode scrambler for social posts, randomized PUA TrueType fonts with Bezier jitter for web/PDF, and a shipped 76-character subset that falls short of the 395-character launch claim."
key_takeaways:
  - "Sans AI ships three separate mechanisms inside Chrome extension v4.5.7: Social mode skips the font entirely (Cyrillic homoglyphs + zero-width characters + bidi reversals), Web mode inlines a randomized Private Use Area TrueType font, and PDF mode shuffles glyph draw order while overlaying 60% invisible decoy glyphs."
  - "Running v4.5.7's Social mode on an 86-character sentence expands it 3.69x (to 317 UTF-16 code units), and a three-step deterministic script recovers 100% of the plaintext without needing any key."
  - "Web mode's per-snippet TrueType font randomly splits 35% of Bezier segments and jitters coordinates by ±2 font units to defeat glyph hashing, adding roughly 32.6 KB of inline HTML/Base64 overhead even for a single sentence."
  - "Despite RMIT's launch page advertising 395 characters with Indigenous Australian language support, all three TTF templates bundled in v4.5.7 contain 78 glyphs (76 mapped characters), leaving characters like ŋ and ṉ unobscured on the web and turned into literal '?' in PDFs."
article_toc:
  - id: "sans-ai-font-architecture-social-web-and-pdf-modes-compared"
    label: "Social, Web & PDF Modes"
  - id: "sans-ai-social-mode-reversibility-and-character-limit-overhead"
    label: "Social Mode Reversibility"
  - id: "sans-ai-web-and-pdf-cipher-fonts-pua-remapping-and-decoy-glyphs"
    label: "Web & PDF Cipher Fonts"
  - id: "sans-ai-395-character-claim-vs-76-glyph-extension-reality"
    label: "395-Char Claim vs 76-Glyph Reality"
  - id: "anti-ai-font-comparison-sans-ai-vs-shieldfont-decoy-font-and-ghost-font"
    label: "Sans AI vs Other Anti-AI Fonts"
  - id: "sans-ai-seo-accessibility-and-cms-trade-offs"
    label: "SEO, A11y & CMS Trade-Offs"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/ai-generated-code-copyright/"
    title: "AI-Generated Code Copyright"
    description: "Ownership rules, licensing friction, and where technical boundaries meet copyright law."
  - url: "/tutorials/personal-ai-agents-united-booking-ban/"
    title: "Personal AI Agents and United's Booking Ban"
    description: "How platforms and sites draw enforcement lines against automated browser agents."
  - url: "/tutorials/vercel-agent-browser-vs-playwright/"
    title: "Vercel agent-browser vs Playwright"
    description: "How modern browser agents read rendered pages instead of raw HTML."
---

Unpacking the **Sans AI font** Chrome extension (version **4.5.7**, updated December 2, 2026) exposes a sharp split between what the launch coverage describes and what the code actually executes. Launched in Melbourne on December 2, 2026 by **TBWA\Australia** (listed on the Chrome Web Store as **TBWA\Melbourne**), **RMIT University**, and the **Australian Writers' Guild (AWG)**—with technology partner **dotdotdash** and Helsinki type studio **Public Letters**—Sans AI markets itself as a single "machine resistant font" that keeps text legible to people while scrambling it for LLM crawlers. Inside the 1.77 MiB package, however, the extension runs three completely different obfuscation pipelines for Social, Web, and PDF output, and only two of them load the font at all.

Inspecting the unpacked extension (`background.js`, `pdf.js`, `help.js`, and the three bundled TrueType templates) and executing its core functions locally surfaces three concrete engineering findings missing from the launch announcements: Social mode inflates an 86-character sentence by **3.69×** and reverses losslessly in three deterministic lines of code; Web and PDF modes use genuine per-document Private Use Area cipher fonts with Bezier coordinate jitter and 60% invisible decoy glyphs; and the shipped v4.5.7 templates cover only **76 characters** (78 glyphs total), falling well short of the **395-character** Indigenous Australian language set promoted on RMIT's launch page.

## Sans AI font architecture: Social, Web, and PDF modes compared

**Sans AI** routes text through one of three local pipelines depending on whether the destination accepts plain text, embedded HTML/CSS, or a rebuilt PDF—each with distinct protection strength, payload cost, and failure modes. Confirmed directly from `manifest.json` and `background.js`, all three modes execute client-side on desktop Chrome 116 or newer with six local permissions (`activeTab`, `contextMenus`, `offscreen`, `scripting`, `clipboardWrite`, `storage`), zero remote servers, and no user account.

| Mode | Target Platforms (`destinations.ts`) | Uses Sans AI TTF? | Core Mechanism (v4.5.7 Source) | Measured / Hard Limits | Reversibility Without OCR |
|---|---|---|---|---|---|
| **Social** | LinkedIn, Substack, Medium, X, Facebook, Instagram, Threads, Bluesky, Reddit, Tumblr, beehiiv, Gmail, Outlook | **No** (keeps platform font) | 24 Cyrillic homoglyphs + 1–3 zero-width chars per gap + `LRI+RLO…PDF+PDI` 2–4 char reversals | **3.69×** UTF-16 expansion on 86-char test; hits platform character caps | **100% lossless** in 3 deterministic steps |
| **Web** | WordPress, Ghost, Squarespace, Webflow, Wix, Framer, Shopify, Blogger, Cargo, custom HTML | **Yes** (inline Base64 TTF) | Zero-width + bidi perturbation + random PUA (`U+E000`–`U+F8FF`) cmap + Bezier segment splitting & ±2-unit jitter | **~32.6 KB** HTML (~23.4 KB TTF) for 86-char test; max 100,000 UTF-16 code units | Defeats raw text scraping & glyph-hash lookup; requires rendering/OCR or curve matching |
| **PDF / Word** | Uploaded `.pdf` or `.docx` (exported as `- Sans AI.pdf`) | **Yes** (subset cipher TTF + Courier fallback) | Rebuilds pages via `pdf-lib`; random PUA cmap; shuffles per-page glyph draw order; adds **60%** invisible decoy glyphs | Max **50 MB** / **500 pages**; strips images, bold, italics, headers, footers | Defeats copy-paste & `pdftotext`; vulnerable to PDF-to-image OCR / vision LLMs |

<img src="/images/sans-ai-font-architecture-audit/sans-ai-people-vs-scrapers.png" alt="Sans AI comparison showing readable sentence for people versus scrambled string copied by scrapers" width="1280" height="800" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Official Chrome Web Store graphic illustrating the separation between rendered glyphs and copied character codes. Source: [Sans AI Chrome Web Store listing](https://chromewebstore.google.com/detail/sans-ai/deppnpihfgjhhfenghjjnjojemlhlnaj).*

The extension automatically detects the active tab's hostname against a hardcoded 26-rule list in `destinations.ts`, defaulting unrecognized URLs to Social mode. That routing choice matters because the headline promise ("only your document's unique copy of the font can turn it back into the right shape") applies strictly to **Web** and **PDF**, not to the social and newsletter platforms where most writers post daily.

## Sans AI Social mode: reversibility and character-limit overhead

Sans AI's Social mode skips the custom typeface altogether and generates **anti AI text** by rewriting Unicode strings in `core/perturbation.js`, expanding text 3.69× on our test sentence while remaining 100% reversible with a three-step script. When you highlight copy on Substack, LinkedIn, Medium, or X and click *Obscure with Sans AI*, `perturb()` runs three deterministic passes:

1. **Cyrillic homoglyph substitution (`CODEPOINTS`):** Maps 24 visually identical Latin letters—10 lowercase (`a, c, e, i, j, o, p, s, x, y`) and 14 uppercase (`A, B, C, E, H, I, J, M, O, P, S, T, V, X`)—to fixed Cyrillic code points (for example, `a` → `U+0430`, `e` → `U+0435`).
2. **Zero-width filler injection (`ZERO_WIDTH`):** Inserts **1 to 3** invisible formatting characters chosen randomly from five code points (`U+200C`, `U+200D`, `U+2060`, `U+2063`, `U+034F`) between every adjacent pair of simple characters.
3. **Bidirectional chunk reversal:** Groups swappable characters into chunks of **2 to 4** characters, reverses their logical storage order, and wraps each chunk in `LRI` (`U+2066`) + `RLO` (`U+202E`) … `PDF` (`U+202C`) + `PDI` (`U+2069`) so the browser renders the characters visually left-to-right while raw string extraction reads scrambled segments.

Executing v4.5.7's `perturb()` locally on an 86-character English test sentence (`Sans AI protects human writing from passive AI scrapers, including Yolŋu Matha (2026).`) produces **317 UTF-16 code units**—a **3.69×** expansion. That overhead directly affects platforms with strict length caps, a side effect Sans AI's built-in help (`help.js`) confirms, alongside small visible gaps on Facebook where certain invisible characters render as tiny spaces.

Because Social mode relies on public Unicode control characters and a fixed 24-character Cyrillic lookup table, any crawler running a three-step normalizer—(1) reverse substrings inside `\u2066\u202E...\u202C\u2069`, (2) strip the five zero-width code points, and (3) map the 24 Cyrillic homoglyphs back to ASCII—recovers **100% of the original sentence** with zero error. Sans AI's built-in documentation acknowledges this boundary: *"Social is the lighter option: it scrambles what a scraper copies, but a determined scraper could unscramble it."* As of v4.5.7, the extension's help file lists LinkedIn, Substack, Gmail, and Facebook as tested, while X, Threads, Medium, and Bluesky remain explicitly marked *"Not yet tested."*

## Sans AI Web and PDF cipher fonts: PUA remapping and decoy glyphs

Web and PDF modes deliver the substantive technical defense behind the **Sans AI font**: both synthesize a randomized TrueType font in-browser so that underlying code points carry no fixed linguistic meaning, then layer geometric and structural noise to resist automated reverse-engineering.

### How Web mode builds per-snippet TrueType cipher fonts

In `core/cipher-font.js` and `core/conversion.js`, Web mode first applies zero-width and bidirectional perturbation (`homoglyphs: false`), then allocates random code points from the Unicode **Private Use Area (PUA, `U+E000`–`U+F8FF`, 6,400 slots)** for each supported character. Instead of shipping a static remapped font that a scraper could fingerprint by hashing individual glyph outlines, `varyContour()` mutates the geometry of every glyph on every generation:

- **Randomized Bezier subdivision:** Each curve or line segment has a **35%** chance (`SPLIT_CHANCE = 0.35`) of being split at its midpoint, changing point counts and curve representations without altering the visible letterform.
- **Coordinate jitter:** Every outline point receives a random integer offset of **±2 font units** (`JITTER = 2` on a 1,000-UPM grid), and contour starting points and glyph IDs are shuffled.
- **Inline Base64 delivery:** The resulting `.ttf` is Base64-encoded directly into a `<style>@font-face</style>` block wrapped around `<div class="SansAI…">`.

On our 86-character test sentence, Web mode generated a **23,408-byte** custom TrueType font and a **32,564-byte** HTML snippet—roughly **32.6 KB** of inline CSS and font data for a single sentence (single-block input is capped at **100,000** UTF-16 code units). An optional Advanced setting lets frequent publishers reuse a deterministic 24-character Base32 **Font key** so one hosted `.ttf` file serves multiple posts, though `help.js` explicitly warns that anyone who obtains that key can unscramble every piece of text encoded under it.

### How PDF and Word conversion adds shuffled draw order and invisible decoys

Dragging a `.pdf` or `.docx` file (up to **50 MB** and **500 pages**) into the PDF tab triggers a more aggressive pipeline in `core/pdf.js`. The extension extracts text positions using PDF.js (or parses `.docx` XML directly), then constructs a brand-new PDF via `pdf-lib` and `fontkit` with a subsetted cipher font and `StandardFonts.Courier` fallback.

<img src="/images/sans-ai-font-architecture-audit/sans-ai-pdf-converter.png" alt="Sans AI PDF and Word converter workflow showing Pilot - Sans AI.pdf saved locally" width="1280" height="800" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Sans AI's local PDF and Word converter rebuilds text runs into a new PDF designed to preserve Courier screenplay pagination. Source: [Sans AI Chrome Web Store listing](https://chromewebstore.google.com/detail/sans-ai/deppnpihfgjhhfenghjjnjojemlhlnaj).*

Rather than writing characters left-to-right in reading order, `protectPdf()` emits every character with its exact coordinate matrix, **shuffles the entire page's glyph array** before writing PDF operators, and injects an **invisible decoy glyph** (`TextRenderingMode.Invisible`) at the same coordinates with **60% probability** (`order(5) < 3`). In James Bentley's December 2, 2026 hands-on test for *PC Gamer*, copying text out of a Sans AI PDF and pasting it into ChatGPT failed to decode the passage. The trade-off is steep for non-text layouts: the converter discards all images, lines, highlighting, bold/italic styling, headers, and footers.

## Sans AI 395-character claim vs 76-glyph extension reality

The shipped **Sans AI** v4.5.7 Chrome extension covers only **76 mapped characters** (78 glyphs total), leaving out the **395-character** Indigenous Australian language set promoted on RMIT's launch page and in launch coverage across *Campaign Brief*, *Mi3*, *The Stable*, and *ArtsHub*. Those announcements highlight two typographic features designed by Public Letters (Eino Korkala and Daniel Coull): Courier-compatible horizontal spacing for screenplays, and support for **Pitjantjatjara**, **Yankunytjatjara**, and **Yolŋu Matha**.

Inspecting the actual binary font tables (`maxp`, `head`, `hhea`, `hmtx`) of all three template files inside the Chrome Web Store v4.5.7 package (`cipher-template.ttf` at 11,880 B, `cipher-template-italic.ttf` at 13,256 B, and `cipher-template-sans.ttf` at 10,096 B) confirms the spacing claim but contradicts the character-set claim for this shipped release:

- **Courier metric match — verified:** Every glyph in all three templates has an advance width of **600 units on a 1,000-UPM grid** (0.6 em, matching standard Courier), preserving screenplay line counts and page breaks.
- **Shipped glyph count — 78 glyphs (76 mapped characters):** `FONT_CHARACTERS` in `background.js` and `pdf.js` contains exactly **76 characters** (`.notdef` + space + `A–Z`, `a–z`, `0–9`, nine basic ASCII punctuation marks `! " ' , - . : ; ?`, the em-dash `—`, and curly quotes `‘ ’ “ ”`). Even if Public Letters designed a broader 395-character master font, that master set is not bundled inside Chrome extension v4.5.7.
- **Indigenous language characters and common symbols — missing from v4.5.7:** Characters required by Yolŋu Matha, Pitjantjatjara, and Yankunytjatjara—including `ŋ` (`U+014B`), `ṉ` (`U+1E49`), `ḻ` (`U+1E3B`), `ṟ` (`U+1E5F`), `ṯ` (`U+1E6F`), and `ä` (`U+00E4`)—as well as parentheses, brackets, `@`, `#`, `$`, `%`, `&`, and `/` are absent from `FONT_CHARACTERS`.

That omission produces two distinct failure behaviors verified directly in the extension code:

1. **Web mode leaks unsupported characters in plaintext:** `encodeText()` falls back to the raw input character (`aliasFor(segment, map) ?? segment`). In our 86-character test sentence containing `Yolŋu Matha (2026)`, 71 characters were substituted into PUA slots while **3 characters (`ŋ`, `(`, `)`) passed through unobscured in plaintext**.
2. **PDF mode corrupts non-WinAnsi Indigenous characters into `?`:** `protectPdf()` routes unsupported glyphs to `StandardFonts.Courier`, which only encodes the WinAnsi (Latin-1 subset) character set, replacing any character outside `fallbackSet` with a literal question mark (`fallbackSet.has(cp) ? character : "?"`). Code points such as `ŋ` (`U+014B`) and `ṉ/ḻ/ṟ/ṯ` (`U+1E49–U+1E6F`) sit outside WinAnsi and turn into `?` in the exported PDF. Tellingly, `pdf.js` itself prints a post-conversion notice: *"character(s) the font doesn't cover yet (accents, brackets, symbols) stay readable."*

<img src="/images/sans-ai-font-architecture-audit/sans-ai-how-it-works.jpg" alt="RMIT Sans AI visual specimen showing monospaced text lines with scrambled character positions" width="1920" height="939" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*RMIT University's visual specimen of the Public Letters monospaced Sans AI typeface. The Courier-width grid (600/1000 UPM) is verified in v4.5.7, while the bundled template subset currently stops at 76 characters. Source: [RMIT University Sans AI page](https://www.rmit.edu.au/about/schools-colleges/media-and-communication/industry/sans-ai).*

## Anti-AI font comparison: Sans AI vs ShieldFont, Decoy Font, and Ghost Font

**Sans AI** enters a crowded 2026 wave of **anti AI font** experiments—following **ShieldFont** (Seneda & Abrucio with PlayType, July 2026), **Ghost Font** (MixFont, July 2026), and **Decoy Font** (MixFont, September 2026)—and prioritizes normal-looking static typography over optical illusions. Comparing the four approaches clarifies what Sans AI improves and what no font-layer defense can solve:

| Project (2026) | Visual Presentation | Obfuscation Mechanism | Blocks Passive Text Scrapers? | Resists Vision LLM / OCR? | Primary Human Usability Cost |
|---|---|---|---|---|---|
| **Sans AI (v4.5.7)** | Standard static monospaced text (Courier width) | Social: Unicode homoglyph/ZW/bidi; Web & PDF: random PUA TTF + Bezier jitter + 60% PDF decoys | Web & PDF: Yes; Social: trivially reversible | **No** (RMIT explicitly notes image OCR reads it) | Breaks Ctrl+F, copy-paste, translation, screen readers, body SEO; 76-char limit in v4.5.7 |
| **ShieldFont** (Jul 2026) | Static typeface with hidden decoy layer | Scrambled underlying text / `aria-hidden` decoys + interactive "uncover" puzzle for accessibility | Partially (uncover path ships decode key) | **No** | Search indexes decoy words (SEO loss); extra friction for assistive tech |
| **Decoy Font** (Sep 2026) | Dual-layer blurred hybrid image (two messages stacked) | Visual optical illusion (e.g., crisp "Sorry Robot" over blurred "Happy Human") | Only as graphic/display text | Partially resists basic OCR; fragile against multimodal models | Unusable for long-form articles, books, or screenplays |
| **Ghost Font** (Jul 2026) | Animated moving dots over shifting static | Persistence-of-vision motion inside video format | Yes (not plain text) | Harder for single-frame OCR; vulnerable to multi-frame vision models | Requires video playback; causes eye strain; impossible to print or archive as PDF |

Compared with Ghost Font and Decoy Font, Sans AI is far more practical for reading long documents—especially PDF screenplays sent for human review where static pagination matters. However, because it keeps text crisp and visually standard, it offers zero protection once a crawler renders pages in a headless browser and runs OCR or passes screenshots to a multimodal model. Modern browser agents increasingly operate on rendered views and DOM snapshots rather than naive `curl` HTML pulls—a shift we benchmarked in [Vercel agent-browser vs Playwright](/tutorials/vercel-agent-browser-vs-playwright/) and analyzed in [personal AI agents and United's booking ban](/tutorials/personal-ai-agents-united-booking-ban/).

## Sans AI SEO, accessibility, and CMS trade-offs

Using the **Sans AI font** on a public website removes scrambled body copy from search indexing, breaks screen readers and Ctrl+F, and triggers HTML stripping in newsroom CMS editors. Developer Andrew Yaros mapped these systemic costs in his August 2026 Hacker News critique (*"Anti-AI fonts are useless and harmful"*, ~170 points and 128 comments), and Sans AI's own documentation confirms each of them:

- **Search engines cannot index scrambled body copy:** Sans AI's `help.js` tells publishers directly that *"the scrambled body will not be searched the same way, so keep titles and summaries in normal text."* Obscuring an entire blog post or research essay removes your body text from Google and Bing keyword indexing, cutting off organic reader discovery alongside AI crawlers.
- **Screen readers, Ctrl+F, copy-paste, and translation break:** Because Web and PDF modes store Private Use Area code points (and Social mode injects reversed Cyrillic/zero-width noise), browser find-on-page, automatic translation, quoting, and screen readers fail on obscured blocks. Sans AI's built-in help advises: *"Where accessibility matters, offer a plain version too."* That advice exposes the core paradox of font DRM: publishing an accessible plaintext twin on the same page hands scrapers the exact unscrambled text you tried to hide, while omitting it locks out disabled readers.
- **Many CMS editors strip the embed snippet:** Web mode relies on an inline `<style>@font-face</style>` tag containing a Base64 font blob. In *PC Gamer*'s December 2, 2026 test, pasting the embed block into a production newsroom CMS failed because the editor stripped raw HTML/style tags. Even on WordPress, `help.js` warns that switching an HTML block back to Visual mode deletes the font and turns the post into blank boxes.
- **Zero retroactive protection:** RMIT's FAQ confirms that updating previously published pages does not remove copies already harvested into training corpora or web archives.

### When Sans AI makes practical sense—and when it does not

For **private or semi-private distribution of plain-text manuscripts and screenplays** (such as sending a `.pdf` draft to collaborators or festivals), Sans AI's local PDF converter provides a low-friction speed bump against casual copy-paste into chatbots—provided your script uses only the 76 basic characters covered in v4.5.7 and does not rely on Indigenous diacritics, brackets, formatting, or embedded images.

For **public journalism, blogs, technical documentation, and social posts**, the cost-benefit ratio flips quickly. Social mode adds 3.69× character bloat for obfuscation any scraper can undo in three lines of code; Web mode sacrifices SEO, accessibility, and ~32+ KB per snippet without blocking headless-browser OCR. Creators seeking durable leverage over unauthorized scraping are better served pairing legal/policy frameworks—similar to the ownership boundaries we examined in [AI-generated code copyright](/tutorials/ai-generated-code-copyright/), [AI-generated content disclosure on Steam](/tutorials/ai-generated-content-steam/), and [how AI propaganda and slopaganda reshape online text](/tutorials/slopaganda/)—with authentication walls, rate limiting, and selective gating rather than scrambling public HTML. Where strict confidentiality is required for AI workflows themselves, server-side isolation such as [OpenAI Private Inference vs ZDR](/tutorials/openai-private-inference/) and [AI agent internal access security boundaries](/tutorials/ai-agent-internal-access-security-boundary/) addresses the data boundary directly without breaking human readability.

## References

1. RMIT University, *Sans AI: The Machine Resistant Font*, [rmit.edu.au/about/schools-colleges/media-and-communication/industry/sans-ai](https://www.rmit.edu.au/about/schools-colleges/media-and-communication/industry/sans-ai) (checked December 3, 2026).
2. TBWA\Melbourne, *Sans AI Chrome Extension (v4.5.7)*, Chrome Web Store, [chromewebstore.google.com/detail/sans-ai/deppnpihfgjhhfenghjjnjojemlhlnaj](https://chromewebstore.google.com/detail/sans-ai/deppnpihfgjhhfenghjjnjojemlhlnaj) (updated December 2, 2026; CRX source & TTF tables audited December 3, 2026).
3. James Bentley, *Read This PDF to Prove You're a Human Being* (PC Gamer hands-on test), [tech.yahoo.com](https://tech.yahoo.com/cybersecurity/articles/read-pdf-prove-youre-human-172211518.html) (December 2, 2026).
4. Ricki Green, *TBWA\Australia Launches 'Sans AI' Font With RMIT University and the Australian Writers' Guild*, Campaign Brief, [campaignbrief.com](https://campaignbrief.com/tbwaaustralia-launches-sans-ai-font-with-rmit-and-the-australian-writers-guild-to-protect-human-creativity-from-ai-crawlers/) (December 2, 2026).
5. Christian Thorsberg, *Designers and Computer Scientists Create New Decoy Fonts That Humans Can Read but A.I. Bots Cannot*, Smithsonian Magazine, [smithsonianmag.com](https://www.smithsonianmag.com/smart-news/designers-and-computer-scientists-create-new-decoy-fonts-that-humans-can-read-and-ai-bots-cannot-180989470/) (September 11, 2026).
