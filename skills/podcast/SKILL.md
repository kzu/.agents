---
name: podcast
description: Upload an audio file (.mp3, .m4a or .wav — formats supported by Spotify for podcasts) (plus optional companion .txt notes/transcript) as a new episode to an Azure Blob Storage-backed podcast RSS feed (itunes extensions) using azcopy. Items use TV-series model (season=year, auto episode number within year). Supports creating a brand-new feed or appending to an existing one. Computes duration + enclosure MIME type (for the RSS <enclosure type="...">) via ffprobe + jq (inspects actual container/format of the input file for accuracy), file size, and optional episode artwork via image generation. Use when publishing NotebookLM/TTS audio, adding a podcast episode to blob storage, maintaining an azure-powered feed.xml, etc. Triggers on "podcast upload", "add episode to feed", "publish podcast episode", "/podcast".
---

# Podcast — Azure Blob Storage RSS Episode Uploader

Publish a local audio file as a new episode in an RSS 2.0 + iTunes podcast feed hosted on Azure Blob Storage. The agent chooses how to implement each step (shell, PowerShell, Python, Azure SDK, etc.) as long as the outcomes below are met.

## What success looks like

When finished, all of the following must be true:

1. The audio file is publicly reachable at a stable blob URL under `<base>/<year>/<month>/`.
2. `feed.xml` at `<base>/feed.xml` contains a new `<item>` as the **first** episode (newest on top).
3. The item has correct enclosure metadata: URL, byte length, and MIME type derived from the **actual** audio container (not just the file extension).
4. `itunes:season` equals the publish year; `itunes:episode` is the next sequential number for that year.
5. `itunes:duration` reflects the real audio length in `M:SS` or `MM:SS` form.
6. Channel `lastBuildDate` is updated to the current GMT time.
7. The user receives the enclosure URL, episode/season numbers, feed URL, and publish date used.

## Architecture

**Feed location:** `<base>/feed.xml` where `<base> = <storage-account-url>/<container>/<optional-path>`.

**Media layout:** `<base>/<year>/<month>/<original-filename>` — preserve the source audio filename and extension.

**Episode numbering (TV-series model):**
- `itunes:season` = calendar year of the publish date
- `itunes:episode` = 1 for a new feed; otherwise max existing episode in that season + 1

**Reference feed:** `C:\Code\podcast\feed.xml` shows the expected field list, naming style, and item ordering. Read it when creating a new feed or matching an existing podcast's tone.

## Prerequisites

| Tool | Purpose | Verify | Install (Windows) |
|------|---------|--------|-------------------|
| azcopy | All blob upload/download/list operations | `azcopy --version` | `winget install Microsoft.Azure.AZCopy` |
| ffprobe | Probe actual audio format + duration | `ffprobe -version` | `winget install ffmpeg` |
| jq | Parse ffprobe JSON output | `jq --version` | `winget install jqlang.jq` |

**Auth (run once if needed):** `azcopy login` (add `--tenant-id` if the org requires it). If blob operations fail with auth errors, ask the user to log in.

## Workflow checklist

```
- [ ] Resolve audio file (.mp3 / .m4a / .wav)
- [ ] Collect episode metadata (title, summary, artwork, publish date)
- [ ] Resolve Azure storage account + container/path → compute <base>
- [ ] Determine new feed vs. existing feed (probe <base>/feed.xml)
- [ ] (New feed only) Collect channel metadata
- [ ] Compute duration, enclosure MIME, byte length, season, episode number, URLs
- [ ] (Optional) Generate or locate episode artwork
- [ ] Upload media files to <base>/<year>/<month>/
- [ ] Download or create feed.xml locally, prepend new <item>, update channel dates
- [ ] Upload updated feed.xml (overwrite remote)
- [ ] Report final URLs and episode details
```

---

## Step 1 — Resolve the audio file

**Goal:** Identify a valid local audio file to publish.

- Supported extensions: `.mp3`, `.m4a`, `.wav` (Spotify-compatible podcast formats).
- Ask for the path if not already provided; confirm the file exists.
- A companion `.txt` notes/transcript is **fully optional** at this stage. Do not prompt for it unless the user later wants summary generation from notes (Step 2) or chooses to archive a transcript alongside the audio.

**Outcome:** A confirmed audio path. The original filename (with extension) will be used in blob storage and the enclosure URL.

---

## Step 2 — Collect episode metadata

**Goal:** Gather everything needed for the RSS `<item>`.

### Title (required)
Suggest the audio basename with readable casing/spacing; let the user edit and approve.

### Summary / description (required)
Goes into both `<description>` and `<itunes:summary>`.

- **Default:** Ask the user to paste or type the summary directly.
- **Alternative:** Offer to draft a summary from a `.txt` notes/transcript file.
  - Only if the user accepts: ask for the `.txt` path, read it, generate a concise podcast-style description (limited simple HTML like `<b>` / `<i>` is fine), show the draft, and let the user edit before finalizing.
  - Match the tone of existing episodes in the reference feed when available.

### Episode artwork (optional)
- Check for a sibling `.jpg` or `.png` next to the audio file (same basename); offer to use it.
- If none (or declined): offer AI-generated art from the episode content.
  - Follow the **imagine** skill (`C:\Users\danie\.grok\skills\imagine\SKILL.md`) for prompt craft and tool usage.
  - Square (`1:1`) or widescreen (`16:9`) both work; `1:1` is typical for podcast art.
- If skipped, the item has no per-episode image; players fall back to the channel cover.

### Publish date (default: today)
Accept friendly input ("today", `2026-06-16`, etc.). This date drives:
- `<pubDate>` (RFC 822 GMT string, e.g. `Mon, 15 Jun 2026 20:00:00 GMT`)
- `itunes:season` (year)
- Storage folder `<year>/<month>`

### Optional extras
- Keywords (comma-separated) — draft from title + summary if the user doesn't supply them.
- `<itunes:explicit>` — default `No`.

**Outcome:** Final values for title, summary, publish date, and optionally keywords, explicit flag, and artwork path.

---

## Step 3 — Azure storage destination

**Goal:** Build `<base>` and know whether this is a new or existing feed.

1. **Storage account** — accept a short name (e.g. `kzu`) or full URL; normalize to `https://<account>.blob.core.windows.net`.
2. **Container + path** — e.g. `public/podcast`; trim leading/trailing slashes.
3. **Feed probe** — check whether `<base>/feed.xml` exists in blob storage.

**Outcome:**
- `<base>` URL
- Boolean: new feed vs. append to existing feed

---

## Step 4 — New feed only: channel metadata

**Goal:** Create a valid RSS channel skeleton before adding the first episode.

Collect from the user (use `C:\Code\podcast\feed.xml` as the field checklist and style reference):

| Field | Notes |
|-------|-------|
| `<title>` | Channel name |
| `<description>` / `<itunes:summary>` | Channel blurb |
| `<link>` | Usually the show's website |
| `<language>` | Default `en` |
| `<copyright>`, `<webMaster>`, `<managingEditor>` | |
| `<generator>` | e.g. "Daniel Cazzulino w/NotebookLM + podcast skill" |
| `<itunes:author>`, `<itunes:subtitle>` | |
| `<itunes:owner>` | name + email |
| `<itunes:explicit>` | Default `No` |
| `<itunes:category text="...">` | e.g. `Technology` |
| Channel cover | Full URL for `<itunes:image href="...">` (user uploads `cover.png` separately if desired) |

Set `<docs>` to `<base>/feed.xml`. Set channel date fields to the publish-date GMT string.

**Outcome:** A local `feed.xml` with a complete `<channel>` and no `<item>` elements yet (the next step adds the first item).

---

## Step 5 — Compute technical metadata

**Goal:** Derive the values that must be accurate for podcast clients to play the episode.

### Duration
Use ffprobe on the actual file. Extract total seconds and format as `M:SS` or `MM:SS` (zero-pad seconds). jq is a convenient way to parse ffprobe's JSON output, but any JSON parser works.

### Enclosure MIME type
Inspect the file's **actual** container/format via ffprobe — do not trust the extension alone.

| Detected format | RSS `type` attribute |
|-----------------|----------------------|
| mp3 | `audio/mpeg` |
| mp4 / m4a / mov | `audio/m4a` |
| wav / wave | `audio/wav` |

Fall back to extension-based mapping only if ffprobe returns something unexpected.

### Byte length
File size in bytes for the `<enclosure length="...">` attribute.

### Episode number
- New feed → `1`
- Existing feed → download `feed.xml`, find all items where `itunes:season` matches the publish year, take the highest `itunes:episode`, add 1.

### URLs and identifiers
- **Enclosure URL:** `<base>/<year>/<month>/<audio-filename>`
- **Image URL** (if artwork): `<base>/<year>/<month>/<image-filename>`
- **GUID:** `<yyyy-MM-dd>-<slug>` where slug is the audio basename without extension

**Outcome:** duration, enclosure type, byte length, season, episode number, enclosure URL, optional image URL, and GUID.

---

## Step 6 — Upload media

**Goal:** Put files in blob storage before updating the feed.

Upload to `<base>/<year>/<month>/`:
- Audio file (required) — keep original filename
- `.txt` transcript (only if provided — archive artifact, not referenced in RSS)
- Episode image (only if provided or generated)

Use azcopy or any equivalent blob upload mechanism. Overwrite if the blob already exists.

**Outcome:** All media blobs reachable at their final URLs.

---

## Step 7 — Update feed.xml

**Goal:** Prepend a complete new `<item>` and refresh channel timestamps.

### Item structure
Each new item needs (see reference feed for examples):

- `<title>`, `<description>`, `<guid>`, `<link>`, `<category>`, `<pubDate>`
- `<enclosure url="..." length="..." type="..."/>`
- `<itunes:author>` (inherit from channel), `<itunes:season>`, `<itunes:episode>`, `<itunes:duration>`, `<itunes:explicit>`, `<itunes:subtitle>`, `<itunes:summary>`
- `<itunes:keywords>` and `<itunes:image href="...">` when applicable

### Ordering and namespace
- Insert the new item as the **first** `<item>` under `<channel>` (newest on top).
- Preserve the `xmlns:itunes` namespace on the root `<rss>` element. iTunes child elements must use the correct namespace URI (`http://www.itunes.com/dtds/podcast-1.0.dtd`).

### Channel updates
Set `<lastBuildDate>` to the current GMT time.

**Outcome:** A local feed file ready to upload, with the new episode at the top.

---

## Step 8 — Publish feed.xml

**Goal:** Replace the remote feed atomically.

Upload the updated local feed to `<base>/feed.xml`, overwriting the previous version. Clean up temp files afterward.

---

## Step 9 — Report to the user

Share:
- Enclosure URL (the audio link from the RSS item)
- Season + episode number
- Full feed URL (`<base>/feed.xml`)
- Whether episode artwork was uploaded or generated
- Publish date used

Suggest verifying by opening the feed URL in a browser or refreshing a podcast client.

---

## Examples

**Append to existing feed:** "Upload this NotebookLM episode: `C:\Code\podcast\sentientsun.mp3`"

The agent suggests a title, collects/confirms summary, offers artwork, resolves storage (`kzu` → `public/podcast`), detects an existing feed, assigns the next 2026 episode number, uploads to `.../2026/06/`, prepends the item, and publishes the feed.

**New feed:** "Create a brand new podcast feed from `./pilot.mp3`"

The agent collects full channel metadata, starts at episode 1, creates `feed.xml` on first publish.

---

## Troubleshooting

| Symptom | What to check |
|---------|---------------|
| azcopy not found | Install via winget; ensure PATH includes azcopy. |
| Blob auth/permission errors | User needs `azcopy login`. |
| ffprobe / jq missing | Install ffmpeg (includes ffprobe) and jq. |
| Wrong or missing duration | Re-probe the file; confirm ffprobe JSON parses correctly. |
| Wrong enclosure MIME | Re-check ffprobe `format_name`; prefer container detection over extension. |
| Episode number didn't increment | Verify existing items have `itunes:season` matching the publish year. |
| iTunes elements ignored by players | Ensure `xmlns:itunes` on `<rss>` and correct namespace on child elements. |
| Players show stale feed | Caches can lag; confirm `lastBuildDate` was updated. |
| Generated image path unknown | The image tool response includes the saved local path — use that for upload. |
| Malformed XML after edit | Re-download the remote feed and compare structure; preserve namespaces. |

## Agent freedom

This skill specifies **outcomes**, not implementation. Use whatever tools and languages fit the environment:

- azcopy, Azure CLI, Azure SDK, or REST for blobs
- ffprobe + jq, or any media/metadata library for duration and MIME detection
- DOM-based XML, templating, or string insertion for feed editing — as long as the result is valid RSS with correct namespaces and item ordering

The reference feed at `C:\Code\podcast\feed.xml` is the canonical example of correct output shape.