# Web & Video CLI Ingestion Reference

Quick CLI workflows to fetch clean text from webpages and transcripts from web videos for LLM consumption.

---

## 1. Webpages & Articles

Extract clean body text and markdown while stripping HTML, scripts, ads, and CSS.

### Option A: `trafilatura` (Python - Best readability & text extraction)
* **Install**:
  ```bash
  pip install trafilatura
  ```
* **Usage**:
  ```bash
  # Output clean plain text directly:
  trafilatura -u "https://example.com/article" > /tmp/page.txt

  # Output markdown format:
  trafilatura --markdown -u "https://example.com/article" > /tmp/page.md
  ```

### Option B: `lynx` (System / Homebrew - Lightweight & instant)
* **Install**:
  ```bash
  brew install lynx
  ```
* **Usage**:
  ```bash
  # Dump plain formatted text without link references:
  lynx -dump -nolist "https://example.com/article" > /tmp/page.txt
  ```

---

## 2. YouTube & Web Videos

Extract automated or manual transcripts/subtitles without downloading the video payload.

### `yt-dlp` Subtitle Extraction
* **Install**:
  ```bash
  brew install yt-dlp
  ```
* **Usage**:
  ```bash
  # Download English subtitles/transcript to SRT without media:
  yt-dlp --write-auto-sub --skip-download --sub-lang en --convert-subs srt \
         -o "/tmp/video.%(ext)s" "https://www.youtube.com/watch?v=VIDEO_ID"
  ```
* **Strip Timestamps to Pure Text (Optional)**:
  ```bash
  # Quick grep/sed pipeline to remove SRT index numbers and timestamps:
  sed -E '/^[0-9]+$/d; /-->/d; /^$/d' /tmp/video.en.srt > /tmp/transcript.txt
  ```

---

## 3. Quick One-Line Shell Aliases

Add these to your `~/.zshrc` or `~/.bashrc`:

```bash
# Fetch clean webpage text to /tmp/web.txt
webget() {
  trafilatura -u "$1" > /tmp/web.txt && echo "Saved to /tmp/web.txt"
}

# Fetch YouTube transcript to /tmp/transcript.txt
ytget() {
  yt-dlp --write-auto-sub --skip-download --sub-lang en --convert-subs srt \
         -o "/tmp/yt_temp.%(ext)s" "$1" && \
  sed -E '/^[0-9]+$/d; /-->/d; /^$/d' /tmp/yt_temp.en.srt > /tmp/transcript.txt && \
  rm -f /tmp/yt_temp.* && \
  echo "Saved to /tmp/transcript.txt"
}
```
