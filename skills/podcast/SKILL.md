---
name: podcast
description: Upload an audio file (.mp3, .m4a or .wav — formats supported by Spotify for podcasts) (plus optional companion .txt notes/transcript) as a new episode to an Azure Blob Storage-backed podcast RSS feed (itunes extensions) using azcopy. Items use TV-series model (season=year, auto episode number within year). Supports creating a brand-new feed or appending to an existing one. Computes duration + enclosure MIME type (for the RSS <enclosure type="...">) via ffprobe + jq (inspects actual container/format of the input file for accuracy), file size, and optional episode artwork via image generation. Use when publishing NotebookLM/TTS audio, adding a podcast episode to blob storage, maintaining an azure-powered feed.xml, etc. Triggers on "podcast upload", "add episode to feed", "publish podcast episode", "/podcast".
---

# Podcast — Azure Blob Storage RSS Episode Uploader (v1)

This skill uploads a local audio file (.mp3, .m4a or .wav — the formats supported by Spotify) as a new podcast episode into an RSS 2.0 + iTunes feed hosted on Azure Blob Storage. A companion `.txt` notes/transcript is fully optional and is only used if you choose to generate the episode summary/description from its contents (it can also be archived alongside the audio). It uses only `azcopy`, `ffprobe`, `jq`, and PowerShell for all work (instructions-only, no helper scripts). ffprobe is used to inspect the input file's actual format/container and determine the correct RSS <enclosure type="..."> MIME (audio/mpeg, audio/m4a, or audio/wav).

Episodes are organized like a TV series:
- `itunes:season` = the year of the publish date
- `itunes:episode` = sequential number within that year (computed automatically by inspecting the feed)
- Media is stored under `<containerPath>/<year>/<month>/`

The feed file itself lives at `<base>/feed.xml`.

## Prerequisites

| Tool      | Verify command                  | Install on Windows (pwsh)                          | Notes |
|-----------|---------------------------------|----------------------------------------------------|-------|
| azcopy    | `azcopy --version`              | `winget install Microsoft.Azure.AZCopy`            | Required for all blob operations. |
| ffprobe   | `ffprobe -version`              | `winget install ffmpeg`                            | Part of ffmpeg; needed for duration. |
| jq        | `jq --version`                  | `winget install jqlang.jq`                         | Used to extract `.format.duration` from ffprobe JSON. |
| PowerShell | `$PSVersionTable.PSVersion`   | Usually pre-installed (7+ recommended)             | Used for XML manipulation, date math, file size, etc. |

**Critical auth step (run once outside the agent if needed):**

```powershell
azcopy login
# or azcopy login --tenant-id <your-tenant> if required by your org
```

If `azcopy list` later fails with auth/permission errors, tell the user to run the login command.

## High-level Workflow (use as checklist)

```
Task Progress:
- [ ] Resolve audio file path (.mp3/.m4a/.wav); .txt only if generating summary from it (otherwise fully optional)
- [ ] Collect episode metadata (title, summary, artwork choice, publish date)
- [ ] Ask for + normalize Azure storage account + container/path
- [ ] Probe existence of feed.xml with `azcopy list`
- [ ] (New feed only) Collect full channel metadata using feed.xml template as reference
- [ ] Compute duration + enclosure MIME type (ffprobe + jq on actual file format/container), byte length, slug, season/year, month, episode number
- [ ] (Optional) Generate episode artwork via image_gen (follow imagine skill guidelines)
- [ ] Upload audio file (plus .txt + image only if provided) via azcopy into <base>/<year>/<month>/
- [ ] Download (or create skeleton for new) feed.xml to a temp file
- [ ] Insert the new <item> at the top of the channel (newest first), update channel dates
- [ ] Upload the updated feed.xml (overwrites remote)
- [ ] Report success + final URLs
```

## Step 1 — Resolve the audio file

1. Ask the user for the local audio file path (supported extensions: `.mp3`, `.m4a`, `.wav`) if it is not already clear from the prompt (e.g. `sentientsun.mp3`, `episode.m4a`, `C:\Audio\my-episode.wav`). Validate that the extension is one of the supported audio formats for Spotify podcasts.

2. Do **not** auto-resolve or prompt for a companion `.txt` at this stage. A `.txt` notes/transcript file is completely optional:
   - It is **only required** if the user later chooses the "generate a draft summary from the .txt content" option in Step 2.
   - It can also be provided purely for archiving alongside the audio (it will never appear in the RSS feed).

   Initialize:
   ```powershell
   $audio = ".\sentientsun.mp3"   # resolved from user (or .m4a / .wav)
   $txt = $null
   ```

If a `.txt` ends up being provided later (in the summary generation flow), it will be uploaded in Step 6 as a source/archive artifact only. The original audio filename (with its extension) is always preserved in storage and the enclosure URL.

## Step 2 — Collect episode item details (interactive)

Ask the user for (or derive + confirm):

- **Title** (`<title>` and used for slug suggestions): Suggest the audio file basename (without extension) with nice casing/spaces. User edits/approves. Required.
- **Summary / description text** (goes into both `<description>` and `<itunes:summary>`):
  - Primary option: Ask the user to paste or type the full summary text directly (recommended in most cases).
  - Alternative: Offer "Would you like to generate a draft summary from a .txt notes/transcript file?"
    - If the user says yes:
      - If `$txt` is `$null` or the file no longer exists on disk, ask for the `.txt` path now:
        ```powershell
        $txt = Read-Host "Path to .txt notes/transcript for summary generation (or leave empty to cancel)"
        if ($txt -and -not (Test-Path $txt)) { Write-Warning "txt not found"; $txt = $null }
        ```
      - If a valid `$txt` is now available:
        - Read its full contents: `$notes = Get-Content $txt -Raw`
        - Generate a high-quality, concise paragraph (or short multi-paragraph) summary suitable for a podcast description. Match the tone/style of any existing episodes in a reference feed if available. You may include limited simple HTML such as `<b>` or `<i>` for emphasis. Incorporate the episode title + key points/excerpts from the .txt.
        - Show the generated draft to the user and let them review + edit it (store the final result in `$summary`).
    - If the user declines (or provides no .txt), ask them to paste the summary manually into `$summary`.
  - The summary is required (do not leave it empty).
- **Episode artwork** (`<itunes:image>`):
  - Look for a sibling `.jpg` or `.png` next to the audio file (same basename). Offer to use it.
  - If none (or user declines), ask: "Generate a new episode image from the content using image generation?"
    - If yes: Follow the **imagine** skill guidance exactly (load `C:\Users\danie\.grok\skills\imagine\SKILL.md` if you need the full rules).
      - Craft a strong, positive 2–5 sentence prompt that captures the *essence of the episode's topic* (use the title + summary; also key excerpts from the .txt if one was supplied for summary generation).
      - Call the `image_gen` tool (or `image_edit` only if you have a reference) with a suitable `aspect_ratio` (commonly `1:1` for square podcast art or `16:9`).
      - The tool response will give you the local path to the generated image file. Record it as `$episodeImage`.
    - Otherwise the item will simply not have a per-episode image (players will fall back to the channel cover).
- **Publish/entry date** (default = today's date):
  - Ask once. Accept a friendly string such as "today", "2026-06-16", or a full date.
  - Parse it in PowerShell and use it for `pubDate`, season, and the `<year>/<month>` folder.

  ```powershell
  $dateInput = Read-Host "Publish date (default: today)"
  if ([string]::IsNullOrWhiteSpace($dateInput)) { $dateInput = (Get-Date).ToString("yyyy-MM-dd") }
  $pubDate = [DateTime]::Parse($dateInput).ToUniversalTime()
  $year  = $pubDate.ToString("yyyy")
  $month = $pubDate.ToString("MM")
  $pubDateStr = $pubDate.ToString("ddd, dd MMM yyyy HH:mm:ss 'GMT'")
  ```

Also optionally ask for:
- Keywords (comma-separated) or let the agent draft a list from title+summary and let the user edit.
- `<itunes:explicit>` (default `No`).

Derive:
- `$slug = [IO.Path]::GetFileNameWithoutExtension($audio)`
- Enclosure URL and image URL will be built after the storage base + year/month are known.

## Step 3 — Azure storage destination

1. Ask for the account:

   ```powershell
   $acct = Read-Host "Storage account name or full URL (e.g. kzu or https://kzu.blob.core.windows.net)"
   if (-not $acct.StartsWith("http", "OrdinalIgnoreCase")) {
       $acct = "https://$acct.blob.core.windows.net"
   }
   $acct = $acct.TrimEnd('/')
   ```

2. Ask for container + optional path (can contain `/`):

   ```powershell
   $containerPath = Read-Host "Container/path (e.g. public/podcast or mycontainer/episodes)"
   $containerPath = $containerPath.Trim('/')
   $base = "$acct/$containerPath"
   ```

3. Probe whether we are creating a brand-new feed:

   ```powershell
   Write-Host "Checking for existing feed at $base/feed.xml ..."
   $listOut = azcopy list "$base/feed.xml" 2>&1 | Out-String
   $isNewFeed = ($LASTEXITCODE -ne 0) -or ($listOut -match 'does not exist|blob does not exist|File not found')
   if ($isNewFeed) { "→ Creating a NEW feed" } else { "→ Updating EXISTING feed" }
   ```

## Step 4 — New feed only: collect channel metadata

Use the reference file `C:\Code\podcast\feed.xml` (or the structure below) as the exact template for what fields are required.

Ask the user for each (provide the values from the reference as examples/defaults):

- `<title>` (channel)
- `<description>` / `<itunes:summary>`
- `<link>` (usually your site)
- `<language>` (default `en`)
- `<copyright>`
- `<webMaster>`
- `<generator>` (default something like "Daniel Cazzulino w/NotebookLM + podcast skill")
- `<managingEditor>`
- `<itunes:author>`
- `<itunes:subtitle>`
- `<itunes:owner>` (name + email)
- `<itunes:explicit>` (default `No`)
- `<itunes:category text="..." />` (e.g. `Technology`)
- Channel cover: full URL for `<itunes:image href="...">` (e.g. `$base/cover.png`). The user is responsible for uploading a `cover.png` (or jpg) to that location if they want a channel image.

If the reference file is readable, you may read it and use its channel skeleton as a starting point, stripping the existing `<item>` elements.

**Minimal starter skeleton** (use when you cannot read the reference):

```xml
<rss xmlns:itunes="http://www.itunes.com/dtds/podcast-1.0.dtd" version="2.0">
  <channel>
    <title>__TITLE__</title>
    <description>__DESCRIPTION__</description>
    <link>__LINK__</link>
    <language>en</language>
    <copyright>__COPYRIGHT__</copyright>
    <pubDate>__PUBDATE__</pubDate>
    <lastBuildDate>__PUBDATE__</lastBuildDate>
    <docs>__BASE__/feed.xml</docs>
    <webMaster>__WEBMASTER__</webMaster>
    <generator>__GENERATOR__</generator>
    <managingEditor>__MANAGINGEDITOR__</managingEditor>
    <itunes:author>__ITUNES_AUTHOR__</itunes:author>
    <itunes:subtitle>__ITUNES_SUBTITLE__</itunes:subtitle>
    <itunes:summary>__DESCRIPTION__</itunes:summary>
    <itunes:owner>
      <itunes:name>__OWNER_NAME__</itunes:name>
      <itunes:email>__OWNER_EMAIL__</itunes:email>
    </itunes:owner>
    <itunes:explicit>No</itunes:explicit>
    <itunes:image href="__CHANNEL_IMAGE__" />
    <itunes:category text="Technology" />
  </channel>
</rss>
```

Replace the `__PLACEHOLDERS__` with the values you collected, set both date fields to the GMT string for the publish date, write the result to a temp file, then proceed to the "add the episode item" step below (the insert logic will create the first `<item>`).

## Step 5 — Compute duration + enclosure type (via ffprobe), size, episode number, and final URLs

1. Duration (MM:SS) + enclosure MIME type using ffprobe + jq. This inspects the *actual* container/format reported by the file (more reliable than trusting the filename extension alone). Works for MP3, M4A/AAC (in MP4 container), and WAV:

   ```powershell
   $probeJson = ffprobe -v quiet -print_format json -show_format $audio
   $durationJson = $probeJson | jq -r '.format.duration'
   $duration = $durationJson | jq -r '
     tonumber
     | . as $s
     | ($s / 60 | floor) as $m
     | ($s % 60 | floor) as $sec
     | "\($m):\($sec | tostring | if length -eq 1 then "0" + . else . end)"
   '
   Write-Host "Duration: $duration"

   $formatName = $probeJson | jq -r '.format.format_name'
   $enclosureType = switch -regex ($formatName.ToLower()) {
       'mp3'          { 'audio/mpeg' }
       'mp4|m4a|mov'  { 'audio/m4a' }
       'wav|wave'     { 'audio/wav' }
       default {
           # Fallback to extension if ffprobe format_name is unexpected
           $ext = [IO.Path]::GetExtension($audio).ToLower()
           switch ($ext) {
               '.mp3' { 'audio/mpeg' }
               '.m4a' { 'audio/m4a' }
               '.wav' { 'audio/wav' }
               default { 'audio/mpeg' }
           }
       }
   }
   Write-Host "Detected format_name from ffprobe: $formatName ; using enclosure type: $enclosureType"
   ```

2. File length in bytes:

   ```powershell
   $length = (Get-Item $audio).Length
   ```

3. Episode number:

   - If `$isNewFeed`: `$episode = 1`
   - Else (existing feed):

     ```powershell
     $tempFeed = Join-Path $env:TEMP "podcast-feed-$(New-Guid).xml"
     azcopy copy "$base/feed.xml" $tempFeed

     [xml]$xml = Get-Content $tempFeed -Raw
     $ns = New-Object System.Xml.XmlNamespaceManager($xml.NameTable)
     $ns.AddNamespace("itunes", "http://www.itunes.com/dtds/podcast-1.0.dtd")

     $seasonNodes = $xml.SelectNodes("//item[itunes:season='$year']", $ns)
     $max = 0
     foreach ($item in $seasonNodes) {
         $epNode = $item.SelectSingleNode("itunes:episode", $ns)
         if ($epNode) { $max = [Math]::Max($max, [int]$epNode.InnerText) }
     }
     $episode = $max + 1
     Write-Host "Assigned episode #$episode for season $year"
     ```

4. Final remote locations (after we know year/month):

   ```powershell
   $yearMonthDir = "$year/$month"
   $remoteDir    = "$base/$yearMonthDir"
   $audioName    = Split-Path $audio -Leaf
   $enclosureUrl = "$remoteDir/$audioName"
   $imageUrl     = $null
   if ($episodeImage) {
       $imgName = Split-Path $episodeImage -Leaf
       $imageUrl = "$remoteDir/$imgName"
   }
   $guid = "$($pubDate.ToString('yyyy-MM-dd'))-$slug"
   ```

## Step 6 — Upload the media files

```powershell
azcopy copy $audio "$remoteDir/$audioName" --overwrite=true
if ($txt) {
    $txtName = Split-Path $txt -Leaf
    azcopy copy $txt "$remoteDir/$txtName" --overwrite=true
}
if ($episodeImage) {
    azcopy copy $episodeImage "$remoteDir/$(Split-Path $episodeImage -Leaf)" --overwrite=true
}
```

## Step 7 — Download (or use skeleton) feed.xml and insert the new item

Always end up with a local `$tempFeed` that contains the full RSS with the new item added as the **first** `<item>` (newest on top, matching the reference feed).

### For an existing feed
You already downloaded it in the episode-number step. Keep using `$tempFeed`.

### For a brand new feed
You wrote the channel skeleton to `$tempFeed` in Step 4.

### Add / prepend the `<item>` (works for both new and update)

Use this PowerShell pattern (copy and adapt):

```powershell
[xml]$xml = Get-Content $tempFeed -Raw
$ns = New-Object System.Xml.XmlNamespaceManager($xml.NameTable)
$ns.AddNamespace("itunes", "http://www.itunes.com/dtds/podcast-1.0.dtd")

$channel = $xml.rss.channel

# Build the new item
$item = $xml.CreateElement("item")

$el = $xml.CreateElement("title");               $el.InnerText = $title;               $item.AppendChild($el) | Out-Null
$el = $xml.CreateElement("description");         $el.InnerText = $summary;             $item.AppendChild($el) | Out-Null
$el = $xml.CreateElement("guid");                $el.InnerText = $guid;                $item.AppendChild($el) | Out-Null
$el = $xml.CreateElement("link");                $el.InnerText = $channel.link;        $item.AppendChild($el) | Out-Null   # or ask for per-item link

# Use the enclosure type determined earlier via ffprobe (inspects the file's actual format/container)
$enc = $xml.CreateElement("enclosure")
$enc.SetAttribute("url", $enclosureUrl)
$enc.SetAttribute("length", $length)
$enc.SetAttribute("type", $enclosureType)
$item.AppendChild($enc) | Out-Null

$el = $xml.CreateElement("category");            $el.InnerText = "Technology";         $item.AppendChild($el) | Out-Null
$el = $xml.CreateElement("pubDate");             $el.InnerText = $pubDateStr;          $item.AppendChild($el) | Out-Null

$el = $xml.CreateElement("itunes", "author", "http://www.itunes.com/dtds/podcast-1.0.dtd"); $el.InnerText = $channel.'itunes:author'.InnerText; $item.AppendChild($el) | Out-Null
$el = $xml.CreateElement("itunes", "season", "http://www.itunes.com/dtds/podcast-1.0.dtd"); $el.InnerText = $year; $item.AppendChild($el) | Out-Null
$el = $xml.CreateElement("itunes", "episode", "http://www.itunes.com/dtds/podcast-1.0.dtd"); $el.InnerText = $episode; $item.AppendChild($el) | Out-Null
$el = $xml.CreateElement("itunes", "duration", "http://www.itunes.com/dtds/podcast-1.0.dtd"); $el.InnerText = $duration; $item.AppendChild($el) | Out-Null
$el = $xml.CreateElement("itunes", "explicit", "http://www.itunes.com/dtds/podcast-1.0.dtd"); $el.InnerText = "No"; $item.AppendChild($el) | Out-Null
$el = $xml.CreateElement("itunes", "subtitle", "http://www.itunes.com/dtds/podcast-1.0.dtd"); $el.InnerText = ""; $item.AppendChild($el) | Out-Null
$el = $xml.CreateElement("itunes", "summary", "http://www.itunes.com/dtds/podcast-1.0.dtd"); $el.InnerText = $summary; $item.AppendChild($el) | Out-Null

if ($keywords) {
    $el = $xml.CreateElement("itunes", "keywords", "http://www.itunes.com/dtds/podcast-1.0.dtd"); $el.InnerText = $keywords; $item.AppendChild($el) | Out-Null
}

if ($imageUrl) {
    $img = $xml.CreateElement("itunes", "image", "http://www.itunes.com/dtds/podcast-1.0.dtd")
    $img.SetAttribute("href", $imageUrl)
    $item.AppendChild($img) | Out-Null
}

# Insert as the very first item (newest first)
if ($channel.item -and $channel.item.Count -gt 0) {
    $channel.InsertBefore($item, $channel.item[0]) | Out-Null
} else {
    $channel.AppendChild($item) | Out-Null
}

# Update channel timestamps
$nowStr = (Get-Date).ToUniversalTime().ToString("ddd, dd MMM yyyy HH:mm:ss 'GMT'")
$channel.lastBuildDate = $nowStr
# Optionally also set channel pubDate = $nowStr or leave it

$xml.Save($tempFeed)
Write-Host "Updated feed written to $tempFeed"
```

## Step 8 — Upload the updated feed.xml

```powershell
azcopy copy $tempFeed "$base/feed.xml" --overwrite=true
```

You may delete the temp file afterwards.

## Step 9 — Report results to the user

Show:
- The final enclosure URL (the one that goes in the RSS)
- The episode number + season
- The full feed URL: `$base/feed.xml`
- Whether an image was generated/uploaded
- The exact publish date used

Suggest the user can immediately verify by opening `$base/feed.xml` in a browser or podcast client.

## Examples

**User:** "Upload this NotebookLM episode: C:\Code\podcast\sentientsun.mp3"

Agent will:
- Suggest title "SpaceX & the Sentient Sun"
- Ask for/confirm summary (offer to generate a draft only if user supplies a .txt notes file)
- Offer image generation (can incorporate .txt excerpts if a .txt was used)
- Ask storage account ("kzu") → normalizes to https://kzu.blob.core.windows.net
- Ask container/path ("public/podcast")
- Probe, see existing feed → compute next episode for 2026
- Upload audio (and .txt + image only if they were provided) to .../2026/06/
- Download, insert new item at top with correct itunes:season/episode/duration/image, upload feed back

**User (new feed):** "Create a brand new podcast feed from this audio: ./pilot.mp3"

Agent collects full channel metadata, starts with episode 1, creates the feed.xml on first upload.

## Troubleshooting

| Symptom                              | Likely cause / fix |
|--------------------------------------|--------------------|
| `azcopy` command not found           | Run the winget install or add azcopy to PATH. |
| `azcopy list` / copy fails with auth | Run `azcopy login` (outside this session if secrets are involved). |
| `ffprobe` not found                  | `winget install ffmpeg` (includes ffprobe). |
| `jq` errors on duration              | Use the exact one-liner shown in Step 5. Make sure ffprobe JSON is valid. |
| Episode numbers not increasing       | The SelectNodes logic only looks at items that already have an `itunes:season` matching the year. Check the downloaded feed manually. |
| itunes: elements missing namespace   | Always use the 3-argument `CreateElement("itunes", "localName", $nsUri)` pattern + XmlNamespaceManager shown above. |
| Feed looks good locally but players have old version | Some caches are aggressive; the `lastBuildDate` is updated on every publish. |
| Generated image path unknown         | After calling `image_gen`, the tool response in this environment includes the saved file path. Use that path for azcopy. |
| XML is malformed after edit          | Re-download the remote feed and compare. The DOM approach above preserves the original namespace declaration. |

## Notes for this first version

- Pure instructions — the agent executes every `azcopy`, `ffprobe | jq`, and PowerShell XML step directly.
- The reference `C:\Code\podcast\feed.xml` is used only as a template for field list and style when creating a new feed.
- Per-episode images are optional but recommended; the skill knows how to drive image generation via the imagine guidelines when the user chooses that path.
- Future improvements can add channel cover upload, better slug sanitization, automatic keyword extraction, dry-run mode, etc.

Run the skill with a prompt that mentions an audio file with a supported extension (`.mp3`, `.m4a` or `.wav`) plus "podcast" and follow the checklist above.
