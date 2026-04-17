---
name: bilibili-lifestyle-pdf
description: Use when the user provides a Bilibili video URL and wants a PDF from lifestyle, travel, food, shopping, vlog, product review, or social-documentary content rather than a course-style lecture note.
---

# Bilibili Lifestyle PDF

Turn a Bilibili lifestyle, travel, food, vlog, product review, or social-documentary video into a readable Chinese 图文 PDF. The deliverable is the PDF; subtitles, frames, and transcripts are supporting artifacts.

## Fit

Use for videos where the value is one or more of:

- 现场感, route, place, people, food, product, price, purchase decision, travel tips, story, contrast, or social observation
- 日常生活、旅行、探店、美食、购物、vlog、测评、街访、社会纪实

Do not force a classroom-note structure. For lectures, courses, tutorials, formulas, slides, code, or academic talks, prefer `bilibili-render-pdf`.

## Output Contract

Always deliver:

- final `.pdf`
- cover image when available
- figure assets referenced by the PDF
- timestamped subtitle file if platform subtitles or Whisper were used

Do not generate `.tex` and do not depend on LaTeX. Use direct PDF generation with ReportLab, HTML-to-PDF, Playwright print-to-PDF, or another locally available renderer.

## Resume, Cache, and Idempotency

Design every run so it can be stopped and resumed without starting over.

Before downloading or generating anything, scan the BV working directory and build a small run manifest, such as `run_manifest.json`, that records:

- source URL, BV id, selected pages, and timestamp of the run
- metadata file path and fetch status
- subtitle source: platform, Whisper/faster-whisper, user-provided, or unavailable
- cover path and download status
- audio/video paths, sizes, and download status
- frame directory, selected frame list, and time provenance
- PDF path, renderer, and verification status
- known limitations, login/cookie requirements, and failed fallback attempts

Treat intermediate artifacts as cache:

- Reuse valid `metadata.json`, `player` data, subtitle files, cover images, audio, video, frames, transcripts, and generated PDFs when they already exist and pass basic validation.
- Do not redownload large media files if the existing file is non-empty, has a plausible size, and matches the same BV/page selection.
- Do not rerun Whisper if a timestamped subtitle or transcript already exists and has useful content.
- Do not re-extract frames if the selected frame files already exist and the manifest records their timestamps.
- Do not overwrite user-edited notes, cleaned transcripts, or manually selected frames unless the user explicitly asks for regeneration.

Use atomic writes for generated files:

- Write downloads and generated outputs to `*.part` or `*.tmp` first.
- Rename to the final filename only after the command succeeds and the file passes basic validation.
- On resume, delete or ignore stale partial files only after confirming the final target is absent or invalid.

Make steps idempotent:

- A second run with the same URL and scope should produce the same final paths and should skip completed steps.
- If a step fails, record the failure and fallback tried in the manifest, then continue with the next valid fallback when possible.
- If the final PDF already exists and passes validation, do not rebuild it unless source artifacts changed or the user asked for a revision.
- If rebuilding the PDF, keep previous successful PDFs by writing a new versioned filename or moving the old PDF to an archive path.

When reporting progress, mention whether the run is fresh or resuming from cached artifacts. In the final response, state any important reused cache or skipped fallback only when it affects trust in the result.

## Acquisition Workflow

Keep artifacts in a dedicated working directory named from the BV id. Inspect metadata before writing: title, author, duration, cover, description, publish date, pages, chapters, subtitle availability, and downloadable formats.

### Preferred Tooling

When available, prefer `yt-dlp` for Bilibili acquisition before hand-written API calls. Use it as the first pass because it already handles many Bilibili edge cases around metadata, subtitles, formats, thumbnails, and cookies.

Suggested order:

1. Inspect metadata and multi-part structure:

```bash
yt-dlp --dump-json "<URL>" > metadata.json
```

2. Detect multi-part videos. If multiple parts exist and the user did not specify scope, ask which parts to process before downloading everything.

3. Try platform subtitles first. Prefer Chinese manual subtitles, then Chinese auto subtitles. Preserve timestamps.

```bash
yt-dlp --write-subs --write-auto-subs --sub-langs "zh-Hans,zh-CN,zh,ai-zh,all" --convert-subs srt --skip-download "<URL>"
```

4. Download the cover image or thumbnail:

```bash
yt-dlp --write-thumbnail --skip-download "<URL>"
```

5. Download a usable video stream for frame extraction. For lifestyle PDFs, a low or medium resolution stream is often enough; prefer readable scene context over maximum resolution unless signs, menus, prices, or screens need close reading.

6. If no subtitles exist, extract audio and use Whisper/faster-whisper to create a timestamped Chinese SRT. For long videos or memory-constrained machines, split audio into chunks and merge timestamps.

### Fallbacks

If `yt-dlp` is unavailable or fails:

- Use official Bilibili API endpoints with browser-like `User-Agent` and `Referer` headers for metadata, player data, subtitles, cover, and play URLs.
- If anonymous Bilibili access fails with HTTP 412 or login gating, retry with normal browser headers first.
- If video/audio/subtitle access still requires authentication, ask the user for cookies or permission to use `--cookies-from-browser`.
- If no transcript can be acquired, clearly state the limitation and rely only on metadata, description, visible frames, and any user-provided context.

## Classify Before Writing

Pick the dominant type, then choose the PDF shape:

| Type | Use When | PDF Shape |
| --- | --- | --- |
| Travel | city walk, attractions, hotels, transport | route, places, costs, tips |
| Food / Shop | restaurants, street food, markets, stores | items, prices, taste, value |
| Vlog | personal day, family, event, routine | timeline, people, scenes, mood |
| Social Documentary | poverty, work, neighborhood, culture, street interviews | background, field observations, people, mechanisms, reflection |
| Product / Service Review | gadgets, services, shopping, comparisons | facts, real-use experience, pros/cons, recommendation |
| Mixed | several of the above | dominant type plus secondary notes |

## Writing Style

Write in Chinese by default.

Use a magazine / field-note style:

- preserve the video timeline when it helps the story
- keep the creator's route, discoveries, turns, and contrasts
- write concise paragraphs with concrete scene context
- include useful details: place names, prices, transport, product names, warnings, cultural context, visible signs
- distinguish observation from inference
- skip routine greetings, calls to like/subscribe, and unrelated ads
- keep sponsored content only when it affects a practical decision, and label it clearly as advertising

Avoid lecture-note habits:

- no forced `本章小结`
- no generic “核心概念” boxes
- no formula-style exposition
- no chronological subtitle dump
- no pretending the video is a course

## PDF Structures

### Travel

1. Cover
2. Route overview
3. Timeline itinerary with scene screenshots
4. Places and practical notes
5. Costs, tips, and pitfalls
6. Final recommendation: who this route suits / does not suit

### Food / Shop

1. Cover
2. Quick verdict
3. Location and ordering context
4. Items tried with screenshots, prices, taste notes
5. Value and caveats
6. Final recommendation

### Vlog

1. Cover
2. Story summary
3. Timeline scenes
4. People and relationships
5. Memorable moments
6. Closing reflection

### Social Documentary

1. Cover
2. What the video investigates
3. Field timeline with key scenes
4. People and living conditions
5. Systems behind the scenes: income, space, food, safety, services
6. Contrast and reflection
7. Questions worth following up

### Product / Service Review

1. Cover
2. Quick verdict
3. Product/service facts
4. Real-use experience with screenshots
5. Pros, cons, and hidden costs
6. Buy / skip / who it suits

## Figure Selection

Select figures for scene value and usefulness:

- places, storefronts, menus, price boards, maps, transport nodes
- food/product closeups
- people, home, or work scenes when central to the story
- before/after or poor/rich contrasts
- signs, labels, documents, or screens supporting concrete claims
- final skyline or route overview when it closes the story

Inspect candidate frames visually before including them. Use contact sheets for recall, then open individual images for final selection. Do not rely only on subtitle timing or filenames.

Every included video frame should show source time near the image, usually in a small caption line such as `视频时间：00:05:12--00:05:24`.

## Direct PDF Guidance

Prefer robust direct PDF rendering:

- ReportLab for deterministic script-generated PDFs
- HTML/CSS to PDF when a richer magazine layout is useful and a renderer is available
- use a Chinese-capable font such as Microsoft YaHei, SimHei, SimSun, Noto Sans CJK, or local equivalents
- compress images enough to keep the PDF practical, while preserving readability

Include:

- cover page with title, author, publish date, URL, cover image
- content pages with readable hierarchy and enough whitespace
- image captions with time provenance
- concise final reflection or recommendation matched to the video type

## Quality Bar

Before delivery, verify:

- the PDF exists, starts with `%PDF-`, and is non-trivially sized
- the run manifest exists or the final response explains why no manifest was created
- cached artifacts reused during the run still exist and pass basic validation
- cover image is included when available
- figures referenced by the PDF exist
- subtitles or transcript were used when available
- ads and routine channel logistics did not dominate the summary
- the output reads naturally for the detected video type

## Final Response

Keep the final response short:

- give the PDF path
- list important supporting files only if useful
- mention if Whisper was used
- state any limitation, such as missing subtitles, login-gated resolution, or fallback renderer
