---
name: arabic-rtl
description: Formats Arabic and Arabizi responses with strict Right-to-Left (RTL) alignment, Bidirectional (BiDi) isolation for English code, quotes, parentheses, and KaTeX math, reversed terminal Arabic repair, and Tunisian Arabizi transliteration.
license: MIT
---

# Arabic RTL, BiDi & Arabizi Helper (`arabic-rtl`)

Use this skill whenever the user communicates in Arabic or Arabizi (Franco-Arab), asks to format Arabic text or documentation with proper Right-to-Left (RTL) alignment, needs to fix reversed or disconnected Arabic characters from a terminal, or wants to transliterate between Arabic script and Arabizi. Works across Antigravity, Claude Code, Codex CLI, Cursor, Gemini CLI, OpenCode, GitHub Copilot, and any Markdown-capable AI agent.

## 1. RTL Markdown & Chat Formatting

When producing Arabic responses, articles, reports, or Markdown artifacts:

1. **RTL Section Containers:**
   Wrap Arabic prose, headings, and lists in:
   ```html
   <div dir="rtl" align="right" style="direction: rtl; text-align: right;">
   ... النص العربي هنا ...
   </div>
   ```

2. **Bidirectional (BiDi) Isolation:**
   - Isolate English words, brand names, file paths, commands, and code tokens with backticks (`` `npm run dev` ``) or `<span dir="ltr">...</span>`.
   - Keep quotes (`""`) and parentheses (`()`) wrapping English tokens inside the isolation container (e.g., `` `"error message"` ``, `` `(API)` ``) so neutral punctuation does not flip across RTL boundaries.
   - Ensure periods, Arabic question marks (`؟`), and colons terminate sentences naturally on the left.

3. **Code Blocks & Terminal Output:**
   - All fenced code blocks must remain strictly Left-to-Right (LTR).
   - In plain-text CLI/terminal streams lacking Arabic BiDi shaping, prefer clean Tunisian Arabizi or English, and write formatted Arabic reports to UTF-8 `.md` files wrapped in `dir="rtl"`.

4. **KaTeX Math, Currency & HTML Widgets:**
   - Place display equations (`$$ ... $$`) on their own lines, or wrap inline math in `<span dir="ltr">...</span>`.
   - Escape literal dollar signs in prose (`\$100`) or wrap shell variables in backticks (`$HOME`).
   - Declare `dir="rtl"` and `text-align: right; direction: rtl;` on root containers of generated HTML widgets and full-page HTML artifacts.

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
