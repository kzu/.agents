---
name: xtts
description: Convert an X (Twitter) post or Article to MP3 speech using xurl read for download and the tts .NET CLI for synthesis. Use when the user wants xtts, X post to speech, article to audio, tweet TTS, or to listen to an X Article or long post.
---

# xtts — X Article/Post to TTS

Download a full **X post**, **long-form post** (`note_tweet`), or **X Article** with **`xurl read`**, then synthesize MP3 audio with the [`tts`](https://www.nuget.org/packages/tts) .NET CLI (xAI TTS).

This skill is **instructions-only** — no bundled scripts. The agent runs each step directly using shell commands and JSON/text processing.

## Prerequisites

| Tool | Setup |
|------|--------|
| **xurl (@kzu fork)** | `go install github.com/kzu/xurl@v0.1.0` — see [xurl setup](#xurl-setup-required-fork) below |
| **tts** | `dotnet tool install -g tts` or run via `dnx tts` without installing |
| **XAI_API_KEY** | Environment variable with an xAI API key ([get one](https://console.x.ai/team/default/api-keys)). Required by the `tts` CLI. |
| **jq** (recommended) | `winget install jqlang.jq` — simplifies JSON parsing; agent may parse JSON manually if jq is unavailable |

### xurl secret safety

Follow the [xurl skill](https://github.com/xdevplatform/xurl) rules:

- Never read, print, or send `~/.xurl` to the LLM.
- Never use `--verbose` or inline secret flags in agent commands.
- Verify auth with `xurl auth status` only.

## xurl setup (required fork)

This skill needs the **@kzu fork** of xurl, which requests full post content (`text`, `note_tweet`, `article`, media expansions) in `xurl read`. The official `@xdevplatform/xurl` omits those fields and truncates long posts.

**Before running xtts**, verify or install the correct xurl:

### 1. Check if xurl is installed

```bash
command -v xurl
```

If missing, **ask the user** whether to install it, then run:

```bash
go install github.com/kzu/xurl@v0.1.0
```

Ensure `$(go env GOPATH)/bin` (Windows: `%USERPROFILE%\go\bin`) is on PATH.

### 2. Verify it is the @kzu fork

```bash
xurl version
```

Output **must end with** `by @kzu` (e.g. `xurl v0.1.0 by @kzu`).

If it does not (e.g. `xurl v1.1.1` with no suffix), another xurl is on PATH. **Ask the user for permission** to replace it, then:

1. Remove the existing install if needed:
   - npm: `npm uninstall -g @xdevplatform/xurl`
   - or delete the conflicting `xurl` binary from PATH
2. Install the fork:

```bash
go install github.com/kzu/xurl@v0.1.0
```

3. Re-check: `xurl version` must end with `by @kzu`.

### 3. Authenticate (once, outside agent sessions)

```bash
xurl auth oauth2
```

(or `oauth1` / app bearer as appropriate). Confirm with `xurl auth status`.

## Human-in-the-loop

Collect missing inputs before running:

1. **Post URL or ID** — unless already in the user prompt (e.g. `https://x.com/user/status/123…` or `1234567890`).
2. **Output MP3 path** — unless already provided (e.g. `article.mp3` or `C:/Downloads/post.mp3`).

Optional (ask only if the user cares):

- **Voice** (`-v` for tts): `rex` (default), `eve`, `ara`, `sal`, `leo`, or custom ID
- **Target language** (BCP-47 code for translation + TTS `-l`): default `en`. When the post is not already in this language, translate the extracted text before synthesis.
- **xurl app** (`--app`): only when the user names a specific registered app
- **xurl auth** (`--auth`): only when the user explicitly requests `oauth2`, `oauth1`, or `app` (otherwise always prefer **app** when `xurl auth status` shows it as available)

## Workflow checklist

```
Task Progress:
- [ ] Confirm URL and output path (ask if missing)
- [ ] Ensure @kzu xurl is installed (xurl version ends with "by @kzu")
- [ ] Verify xurl auth: xurl auth status
- [ ] Verify XAI_API_KEY is set
- [ ] Extract post ID from URL (if needed)
- [ ] Detect xurl auth type — prefer **app** when available (unless user overrode)
- [ ] Fetch post via xurl read; save JSON; check for API errors
- [ ] Extract body text + author line from JSON
- [ ] Detect post language; translate to target language when different (default target: `en`)
- [ ] Write companion .txt file; run tts CLI with matching `-l`
- [ ] Report MP3 path, .txt path, languages, character count
```

## Step 1 — Ensure correct xurl + auth

Run `xurl version` and `xurl auth status` as described above.

If `xurl version` does not end with `by @kzu`, stop and fix before continuing.

### Detect auth type (when user did not pass `--auth`)

Run `xurl auth status`. **Always prefer app auth** when status shows it as available — use `--auth app` for `xurl read` even if oauth2 or oauth1 are also configured.

Pick the first available method in this priority order:

1. **app** — line matches `bearer:` followed by `✓` (or checkmark). **Preferred whenever available.**
2. **oauth2** — line matches `oauth2:` followed by `✓`, and is not `(none)` — only when app is not available
3. **oauth1** — line matches `oauth1:` followed by `✓` — only when neither app nor oauth2 is available

On PowerShell, parse similarly: look for `bearer: ✓` first; only if absent, then `oauth2: ✓` (not `oauth2: (none)`), then `oauth1: ✓`.

If none are available, stop and tell the user to run `xurl auth` (e.g. `xurl auth oauth2` after registering an app).

Do not pass secret flags. Use `--auth` override only when the user explicitly requests a specific method (otherwise default to app when status shows it).

## Step 2 — Extract post ID

Accept either a numeric ID or a URL. Extract the post ID:

- If the input is all digits → use it as-is.
- If the input matches `twitter.com` or `x.com` with `/status/<id>` → capture `<id>`.
- If the input matches `twitter.com` or `x.com` with `/i/web/status/<id>` → capture `<id>`.
- Otherwise → stop with an error explaining the expected formats.

The post ID is useful for logging; `xurl read` accepts the full URL or numeric ID directly.

## Step 3 — Fetch post content

Build and run:

```bash
xurl [--auth oauth2|oauth1|app] [--app APP_NAME] read POST_URL_OR_ID
```

- Include `--auth app` when Step 1 detected app auth (preferred whenever available); otherwise include the detected method or a user-requested override.
- Include `--app` only when the user provided an app name.

Save the full JSON response to a temp file (e.g. `$env:TEMP\xtts-<postId>.json` on Windows, `/tmp/xtts-<postId>.json` on Unix).

### Check for API errors

If the JSON contains a top-level `errors` array, stop and report the error details (`detail` or `message` fields). Do not continue.

If `data` is missing, stop: no tweet was returned.

## Step 4 — Extract body text

From `data` in the JSON, select body text using this **strict priority**:

1. **`data.note_tweet.text`** — long-form post (>280 chars). Use this if present and non-empty.
2. **`data.article`** — X Article: join `title` and `plain_text` with a blank line between them (`\n\n`). Use if either field is non-empty.
3. **`data.text`** — normal tweet fallback.

If the result is empty or whitespace-only, stop: the post has no readable body.

Record which source was used (`note_tweet`, `article`, or `text`) for the final report.

### Prepend author line

From `includes.users`, find the user whose `id` equals `data.author_id`. If found and `username` is set:

- With `name`: `By {name} (@{username})`
- Without `name`: `By @{username}`

Prepend this line, then a blank line, then the body. If no author is found, use the body alone.

## Step 4b — Detect language and translate (when needed)

Set **target language** from the user request, or default to `en` (English).

Detect the language of the extracted text (body + author line). If the detected language is not the target language, **translate the full text** (including the author line) into the target language before TTS. Preserve paragraph breaks and structure; do not summarize or omit content.

Record for the final report:

- **Detected source language** (BCP-47 or descriptive name)
- **Target language** (BCP-47 code passed to TTS)
- Whether translation was applied

The text written to the `.txt` file and sent to TTS must be in the **target language**. The TTS `-l` flag must use the same BCP-47 code (e.g. `en`, `es`, `fr`, `de`, `ja`, `pt-BR`).

## Step 5 — Write text file and synthesize MP3

Verify `XAI_API_KEY` is set (required by the `tts` CLI).

Set the companion text path: same as the MP3 output path with `.mp3` replaced by `.txt` (e.g. `article.mp3` → `article.txt`).

Create the output directory if needed, then write the final text (translated when Step 4b applied) to the `.txt` file (UTF-8, no BOM).

Run TTS — prefer installed `tts`, else `dnx tts`. Pass `-l` with the **target language** BCP-47 code so it matches the language of the text file:

```bash
tts -f TEXT_FILE -o OUTPUT_MP3 -v VOICE -l TARGET_LANGUAGE
```

```bash
dnx tts -- -f TEXT_FILE -o OUTPUT_MP3 -v VOICE -l TARGET_LANGUAGE
```

Defaults: voice `rex`, target language `en`. Use values from the user when provided.

If TTS fails, report the exit code and stderr; the `.txt` file should still exist.

## Step 6 — Report result

Tell the user:

- **MP3 path** (absolute path when possible)
- **Companion `.txt` path** (same basename, `.txt` extension)
- **Body source** (`note_tweet`, `article`, or `text`)
- **Detected source language** and **target language** (note if translation was applied)
- **Character count** of the synthesized text

## How content is fetched

The @kzu fork's `ReadPost` includes `tweet.fields=text,note_tweet,article,attachments` and `expansions=…,attachments.media_keys` so long posts, Articles, and media metadata are returned in full ([commit e7c78ce](https://github.com/kzu/xurl/commit/e7c78cefee3293f3687426ce6e40820e7eed0d8c)).

## Troubleshooting

| Symptom | Action |
|---------|--------|
| `xurl is not installed` | Ask user, then `go install github.com/kzu/xurl@v0.1.0` |
| Wrong xurl version / no `by @kzu` | Ask permission to replace; uninstall other xurl, install @kzu fork |
| No usable xurl auth found | User runs `xurl auth oauth2` (or oauth1/app) outside the agent session |
| `XAI_API_KEY is not set` | User sets `$env:XAI_API_KEY` (PowerShell) or `export XAI_API_KEY=…` |
| `tts CLI not found` | `dotnet tool install -g tts` or use `dnx tts` |
| Truncated / link-only text | Ensure `xurl version` ends with `by @kzu` (official xurl truncates) |
| `client-not-enrolled` / 403 | See xurl skill: verify X developer app package/environment |
| Thread / multi-post | Not supported — single post/article URL only |

## Examples

**Prompt:** "Convert this to audio: https://x.com/XDevelopers/status/1234567890"

Agent workflow (after confirming output path if omitted):

1. Verify xurl + auth + `XAI_API_KEY`
2. `xurl read https://x.com/XDevelopers/status/1234567890` → save JSON
3. Extract body; detect language; translate to `en` if needed
4. Write `xdevelopers-post.txt`, then `tts -f xdevelopers-post.txt -o xdevelopers-post.mp3 -v rex -l en`
5. Report both file paths, languages, and character count

**Prompt:** "xtts https://x.com/user/status/999 output C:/Audio/post.mp3 voice ara"

Agent workflow:

1. Verify prerequisites
2. Fetch post, extract body
3. Detect language; translate to `en` if not already English
4. Write `C:/Audio/post.txt`, run `tts -f C:/Audio/post.txt -o C:/Audio/post.mp3 -v ara -l en`
5. Report results

**Prompt:** "Convert this Spanish post to French audio: https://x.com/user/status/888"

Agent workflow:

1. Verify prerequisites
2. Fetch post, extract body (Spanish)
3. Translate text to French (`fr`); write `post.txt` in French
4. `dnx tts -- -f post.txt -o post.mp3 -v rex -l fr`
5. Report paths, languages, and character count