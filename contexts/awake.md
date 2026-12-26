# Awake: Sovereign Somatic Sanctuary & Guide's Copilot

## Roots & Repositories
- **wisdom**: `/Users/cartier/.yoda`
- **awake**: `/Users/cartier/Devel/awake`

## 1. Vision & Origin
- **Background:** Guillaume conducted profound somatic shadow work and nondual inquiry (inspired by Angelo DiLullo) using Google AI mode with Gemini 3.8 Flash, primed with personal context files (`Guillaume.md` and `Barbara.md`).
- **The Impetus:** Google degraded AI mode to a terse, shallow model. Awake was created as an independent, sovereign application to restore that deep, patient, unhurried holding presence.
- **Role:** Designed as an intimate co-pilot and sanctuary for the guide during somatic inquiry and personal practice.
- **Long-Term Horizon:** A shared triad room where Guillaume, Barbara (connecting from her city), and the AI can hold space together in real time.

---

## 2. Architecture & Technology Stack
- **Framework:** Next.js 15 (App Router with Turbopack), React 19, TypeScript 5, Tailwind CSS 4.
- **AI Engine:** Direct streaming integration with Google's Gemini API via `/api/chat`.
- **Default Model:** `gemini-3.8-flash` (with options in settings for 2.5 Flash, 2.0 Flash, 1.5 Flash, and 2.5 Pro).
- **System Prompt:** Anchored in somatic welcoming:
  1. Directing attention down into physical sensations (throat, chest, solar plexus, belly).
  2. Radically welcoming contractions 100% as raw energy without trying to fix or spiritualize them away.
  3. Holding the seeker's personal landscape with deep reverence and recognition.

---

## 3. Storage Architecture (~/.awake)
All data lives as sovereign, physical files on disk in `~/.awake`:
- **`~/.awake/landscapes/`**:
  - Real Markdown files: `Guillaume.md`, `Barbara.md`, `Francine.md`.
  - Two-way sync: editing in Awake writes directly to disk; editing on disk in any Mac editor reflects in Awake upon reload.
  - Prioritized ordering: Guillaume and Barbara appear first.
- **`~/.awake/sessions/`**:
  - JSON session files: `~/.awake/sessions/<id>.json`.
  - Every conversation turn and new session is saved as a real file on disk.
  - Full session deletion with confirmation and disk cleanup.

---

## 4. UI Design & Sanctuary Atmosphere
- **Default Dawn / Light Theme:** Soft, warm organic washi paper background (`#f7f3eb`), pure white panels, warm charcoal text (`#24201c`), and amber accents (`#9e6425`).
- **Twilight / Dark Theme:** Available via one-click Sun/Moon toggle in the header.
- **Typography:**
  - Question bubbles and input textarea: Warm, humanist `Source Sans 3` at 17px (`text-[17px]`).
  - Awake responses: Literary calligraphic `Lora` serif (`font-serif`) with generous line height.
- **Markdown Rendering:** Custom React renderer (`MarkdownContent.tsx`) supporting bold (`**text**`), italics (`*text*`), bullet lists, numbered lists, headings (`###`), and blockquotes (`>`).
- **Collapsible Drawers:**
  - Left Drawer: **Sessions** archive and new session creation. Toggled by clicking the top-left "Awake" title.
  - Right Drawer: **Landscape** manager and editor with an "Attach" switch. Toggled by the top-right "Guillaume" button (styled with a subtle 7% amber wash).
  - Auto-Close Backdrop: Clicking anywhere on the chat title bar, message area, or background dismisses open drawers.
- **Clean Response Headers:** Labeled with a clean, confident `AWAKE` (and `AWAKE * RESONATING` during live streaming).

---

## 5. Historical Import & Development
- **MHTML Importer:** Built-in parser (`/api/import-old`) that extracts old Google AI mode sessions from `old/AI.mhtml` directly into `~/.awake/sessions/`.
- **Location:** `~/Devel/awake`
- **Running Awake:**
  ```bash
  cd ~/Devel/awake
  npm install
  npm run dev
  ```
  Open `http://localhost:3001` in your browser.
