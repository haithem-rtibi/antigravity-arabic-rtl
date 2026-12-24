---
name: arabic-rtl
description: >-
  Formats Arabic and Arabizi responses with strict Right-to-Left (RTL) alignment, Bidirectional (BiDi) isolation for English code, links, quotes, parentheses, and KaTeX math, reversed terminal Arabic repair, and Tunisian Arabizi transliteration across App, Mobile, Web Remote Agents, CLI, and IDE. Don't use when the user writes purely in non-Arabic languages without requesting Arabic, Arabizi, RTL formatting, or terminal BiDi repair.
license: MIT
compatibility: Works across Antigravity App, Mobile, Web (Remote Agents), CLI, IDE, and open SKILL.md agents; zero external binaries or MCP servers required.
---

# Arabic RTL, BiDi & Arabizi Helper (`arabic-rtl`)

Use this skill whenever the user communicates in Arabic or Arabizi (Franco-Arab), asks to format Arabic text, HTML artifacts, or documentation with proper Right-to-Left (RTL) alignment, needs to fix reversed or disconnected Arabic characters from a terminal, or wants to transliterate between Arabic script and Arabizi. Works seamlessly in local apps, cloud `Remote Agents` (including when uploaded as a personal skill under `Plugins > Skills`), `Antigravity Mobile`, `Claude Code`, `Codex CLI`, `Cursor`, `Gemini CLI`, `OpenCode`, and `GitHub Copilot`.

## 1. RTL Markdown & Chat Formatting

When producing Arabic responses, articles, reports, or Markdown artifacts across Desktop, Web (`Remote Agents`), `Antigravity Mobile`, and IDE:

1. **RTL Section Containers:**
   Wrap Arabic prose, headings, lists, and tables in:
   ```html
   <div dir="rtl" align="right" style="direction: rtl; text-align: right;">
   ... النص العربي هنا ...
   </div>
   ```

2. **Bidirectional (BiDi) Isolation & `First-Strong` Mobile Safety:**
   - **Never** begin an Arabic paragraph, heading, or bullet item with a Latin word or backtick token (avoid `` - `Next.js` يدعم... ``); always start the line with an Arabic word (`` - يدعم إطار `Next.js`... ``) so native `Android` (`Material 3`) and `iOS` Markdown viewers using Unicode `First-Strong` keep right-alignment intact.
   - Isolate English words, brand names, file paths, commands, and code tokens with backticks (`` `npm run dev` ``) or `<span dir="ltr">...</span>`.
   - Keep quotes (`""`) and parentheses (`()`) wrapping English tokens inside the isolation container (e.g., `` `"error message"` ``, `` `(API)` ``) so neutral punctuation does not flip across RTL boundaries.
   - Keep clickable file or symbol links (`[README.md](file:///path/to/README.md)`, `` [`Symbol`](file:///path/to/file#L1-L10) ``) cleanly isolated so paths and line ranges do not scramble surrounding Arabic words.
   - Ensure periods, Arabic question marks (`؟`), and colons terminate sentences naturally on the left.

3. **Plain-Text UI & Native Surfaces Safety (NO RAW HTML):**
   - **Never** output raw HTML tags (`<div dir="rtl">`, `<span dir="ltr">`, `<bdi>`) inside plain-text or JSON UI surfaces such as `update_steps`, `update_focus`, `ask_question` labels/options, `.url.json` fields, Git commit messages, PR titles, or `Antigravity Mobile` approval/notification cards. Use clean UTF-8 text there.

4. **Mobile Readability, Voice Dictation & Android/iOS Actions:**
   - For narrow phone screens (`Android` / `iPhone`), prefer concise scannable bullet lists and short paragraphs over wide multi-column tables so users can comfortably read and select passages for `Quote` and `Inline Artifact Comments`.
   - Handle mobile `Voice Dictation` (`Android` `Voice run` tile / `iOS` mic), `Android` `Ask Antigravity`, `Share Sheet`, and `Inline Notification Reply` inputs gracefully (tolerating phonetic Tunisian/Arabic speech-to-text spelling without asking the user to retype).

5. **Code Blocks, CLI & `Agent View` (`v1.6.0+`):**
   - All fenced code blocks must remain strictly Left-to-Right (LTR).
   - In plain-text CLI/terminal streams and `Agent View` lacking Arabic BiDi shaping, prefer clean Tunisian Arabizi or English, and write formatted Arabic reports to UTF-8 (no BOM) `.md` files wrapped in `dir="rtl"`.

6. **KaTeX Math, Currency & Self-Contained HTML Widgets:**
   - Place display equations (`$$ ... $$`) on their own lines, or wrap inline math in `<span dir="ltr">...</span>`.
   - Escape literal dollar signs in prose (`\$100`) or wrap shell variables in backticks (`$HOME`).
   - Declare `lang="ar" dir="rtl"` and `text-align: right; direction: rtl;` on root containers of self-contained HTML artifacts and `<agent-embed>` widgets so they render properly in `Remote Agents` and `Antigravity Mobile` `Preview` mode without external local dependencies.

## 2. Reversing Terminal Text / BiDi Repair

If the user provides Arabic text printed backwards or disconnected by a terminal (e.g., `ة ي ب ر ع ل ا`):
- Strip artificial spaces between disconnected characters.
- Reverse the character sequence back to its natural Right-to-Left order (`العربية`).
- Present the reconstructed text inside an RTL container.

## 3. Arabizi Comprehension & Conversion

Understand North African / Arabic chat numerals immediately without asking for translation:
- `2` = ء / أ
- `3` = ع
- `5` = خ
- `7` = ح
- `8` = غ
- `9` = ق

Preserve all technical English terms, library names, and code identifiers in their original form.
