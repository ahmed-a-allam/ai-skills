# AI Agent Skills (`SKILL.md`)

![Total Downloads](https://img.shields.io/github/downloads/ahmed-a-allam/ai-skills/total?label=Total%20Downloads&style=flat-square&color=6b8e23)

Pragmatic, lightweight AI agent skills (`SKILL.md`) that turn complex academic, communication, and productivity workflows into safe, repeatable protocols. Every skill follows one core philosophy: keep the 20% of guardrails that deliver 90% of reliability — zero rule bloat, strict safety boundaries, and clear separation between creative exploration and verification.

## Skills Catalog & Direct Downloads

All skills are packaged as individual **GitHub Releases** so you can download any skill directly as a `.zip` archive.

| Skill | Category | Summary | Direct Download | Downloads |
| :--- | :--- | :--- | :--- | :--- |
| **`academic-email-adviser`** | Academic & Research | Predatory journal triage & evidence-based academic email strategist. | [Download v1.0.0](https://github.com/ahmed-a-allam/ai-skills/releases/download/academic-email-adviser-v1.0.0/academic-email-adviser.zip) | ![Downloads](https://img.shields.io/github/downloads/ahmed-a-allam/ai-skills/academic-email-adviser-v1.0.0/total?label=downloads&style=flat-square) |
| **`obsidian-lecture-map`** | Academic & Research | Bilingual (Arabic/English) lecture & transcript synthesizer for Obsidian. | [Download v1.0.0](https://github.com/ahmed-a-allam/ai-skills/releases/download/obsidian-lecture-map-v1.0.0/obsidian-lecture-map.zip) | ![Downloads](https://img.shields.io/github/downloads/ahmed-a-allam/ai-skills/obsidian-lecture-map-v1.0.0/total?label=downloads&style=flat-square) |
| **`bioinfo-study-notes`** | Academic & Research | Bioinformatics lecture & RNA-seq codebase study guide builder. | [Download v1.0.0](https://github.com/ahmed-a-allam/ai-skills/releases/download/bioinfo-study-notes-v1.0.0/bioinfo-study-notes.zip) | ![Downloads](https://img.shields.io/github/downloads/ahmed-a-allam/ai-skills/bioinfo-study-notes-v1.0.0/total?label=downloads&style=flat-square) |
| **`gmail-eisenhower-triage`** | Email & Productivity | Safe, label-only Gmail inbox sorter using two-pass Eisenhower triage. | [Download v1.0.0](https://github.com/ahmed-a-allam/ai-skills/releases/download/gmail-eisenhower-triage-v1.0.0/gmail-eisenhower-triage.zip) | ![Downloads](https://img.shields.io/github/downloads/ahmed-a-allam/ai-skills/gmail-eisenhower-triage-v1.0.0/total?label=downloads&style=flat-square) |
| **`chat-to-obsidian`** | Digital Minimalism | Drains long AI chats into durable Obsidian notes across 5 specialized modes. | [Download v1.0.0](https://github.com/ahmed-a-allam/ai-skills/releases/download/chat-to-obsidian-v1.0.0/chat-to-obsidian.zip) | ![Downloads](https://img.shields.io/github/downloads/ahmed-a-allam/ai-skills/chat-to-obsidian-v1.0.0/total?label=downloads&style=flat-square) |
| **`life-coach`** | Personal Productivity | Energy-aware daily triage (Eisenhower × 4-level Energy/Health) & GROW coaching. | [Download v1.0.0](https://github.com/ahmed-a-allam/ai-skills/releases/download/life-coach-v1.0.0/life-coach.zip) | ![Downloads](https://img.shields.io/github/downloads/ahmed-a-allam/ai-skills/life-coach-v1.0.0/total?label=downloads&style=flat-square) |
| **`arabic-editor`** | Writing & Editing | Dual-layer Arabic copy editor separating strict proofreading from optional style polish. | [Download v1.0.0](https://github.com/ahmed-a-allam/ai-skills/releases/download/arabic-editor-v1.0.0/arabic-editor.zip) | ![Downloads](https://img.shields.io/github/downloads/ahmed-a-allam/ai-skills/arabic-editor-v1.0.0/total?label=downloads&style=flat-square) |
| **`windows-lean-tune`** | System & Windows | Zero-harm Windows C: cache cleaner, Downloads offloader, and startup trimmer with auto `undo.ps1` rollback. | [Download v1.0.0](https://github.com/ahmed-a-allam/ai-skills/releases/download/windows-lean-tune-v1.0.0/windows-lean-tune.zip) | ![Downloads](https://img.shields.io/github/downloads/ahmed-a-allam/ai-skills/windows-lean-tune-v1.0.0/total?label=downloads&style=flat-square) |

---

## Philosophy & Functionality

### Academic & Research Productivity

#### `academic-email-adviser` · *Predatory Journal Triage & Academic Email Strategist*
- **Philosophy:** Be an intellectually honest, evidence-based adviser — never a cheerleader. Journal quality, invitation authenticity, field relevance, and cost are **four separate questions**.
- **Functionality:** Verifies journals, ISSNs, and current Scopus/WoS quartiles via live web search; inspects email headers safely without clicking suspicious links; separates free-publication filters from Q1–Q4 peer-review invites; and drafts concise, natural English academic emails (with private context cleanly decoupled).

#### `obsidian-lecture-map` · *Bilingual Lecture & Transcript Synthesizer*
- **Philosophy:** Preserve the speaker's authentic voice and mental models in permanent notes with zero fabricated quotes.
- **Functionality:** Converts raw Arabic or bilingual lecture/video transcripts into structured Obsidian notes with Callout blocks, comparison tables, and quote-verification safety.

#### `bioinfo-study-notes` · *Bioinformatics Lecture & Code Study Guide Builder*
- **Philosophy:** Bridge biological intuition with exact computational mechanics without silently hallucinating missing details.
- **Functionality:** Synthesizes bioinformatics/genomics lectures (`deep` or `overview`) and RNA-seq codebases into structured Obsidian study guides, explicitly marking external gaps with `[AI-FILL]` seams.

### Digital Minimalism, Email & Systems

#### `gmail-eisenhower-triage` · *Safe Label-Only Gmail Inbox Sorter*
- **Philosophy:** Inbox automation should eliminate mental clutter with **zero destructive or outbound risk** — labels only, never delete or send.
- **Functionality:** Runs a two-pass classification (deadline urgency first, then importance) via the Gmail CLI, previews results in Dry-Run mode, and organizes emails into `Eisenhower (Confirmations)` plus nested `Q1`–`Q4` labels.

#### `chat-to-obsidian` · *Digital Minimalism Chat Drainer*
- **Philosophy:** Long AI chats are temporary scratchpads; extract only durable knowledge before deleting them.
- **Functionality:** Drains external or legacy AI chats into Obsidian across 5 specialized modes (`Ideas`, `Tech`, `Thesis Anti-Regression`, `Creative [AUTHOR]`, and `Near-Lossless`).

#### `life-coach` · *Energy-Aware Daily Triage & GROW Coaching*
- **Philosophy:** Sustainable productivity matches tasks to real human energy and health — never pushing toxic productivity on low-energy or sick days.
- **Functionality:** Combines brain-dump triage with an Eisenhower × 4-level Energy/Health matrix (`High / Medium / Low / Sick = Habit-Preservation Only`) plus gentle GROW coaching and 2–10 minute Kaizen micro-actions.

#### `arabic-editor` · *Dual-Layer Arabic Copy Editor*
- **Philosophy:** Fix language without hijacking the author's voice, rhythm, or dialect.
- **Functionality:** Separates strict zero-style-change linguistic proofreading (Part 1) from optional literary and structural suggestions (Part 2).

#### `windows-lean-tune` · *Zero-Harm Windows C: Cache & Background Optimizer*
- **Philosophy:** Never touch personal files or core OS services — run Read-Only Audit first, generate an `undo.ps1` rollback script before any change, and only touch explicitly approved items.
- **Functionality:** Frees `C:` space by clearing regenerable caches, safely offloads `Downloads` to a secondary partition with verified copy-then-recycle migration, trims approved startup apps, and prints a clean Before/After summary.

---

## Installation

1. Download the desired skill `.zip` from the table above (or the [Releases](https://github.com/ahmed-a-allam/ai-skills/releases) page).
2. Extract the folder into your agent's skills directory (e.g., `~/.gemini/config/skills/<skill-name>/SKILL.md` or `.agents/skills/<skill-name>/SKILL.md`).
3. Invoke the skill via `/<skill-name>` or natural language.
