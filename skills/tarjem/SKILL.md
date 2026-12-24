---
name: tarjem
description: >-
  Contextual inline and chat translator (/tarjem) for code comments, docs, quoted text, words, and sentences into Modern Standard Arabic or Tunisian Arabizi with strict RTL formatting and preserved code identifiers. Don't use when translating solely between non-Arabic language pairs where neither Arabic nor Tunisian Arabizi is requested.
license: MIT
compatibility: Works across Antigravity App, Mobile (Quote, Ask Antigravity, Share & /tarjem), Web (Remote Agents), CLI, IDE (Ctrl+I / Cmd+I), and open SKILL.md agents.
---

# Contextual Arabic & Arabizi Translator (`/tarjem`)

Use this skill whenever the user invokes `/tarjem`, `/translate`, asks to translate a phrase, sentence, comment, or code snippet into Arabic or Tunisian Arabizi, quotes a passage or shares selected text via `Ask Antigravity` / `Quote` on `Antigravity Mobile` (`Android` / `iOS`) or `Remote Agents` with `/tarjem`, or triggers an inline command (<kbd>Ctrl</kbd>+<kbd>I</kbd> / <kbd>Cmd</kbd>+<kbd>I</kbd>) on selected text in an editor.

## 1. Inline Command (`Ctrl+I` / `Cmd+I`) Mode

When invoked inline on selected text in an editor file:
- **Direct & Concise**: Output the translation immediately without conversational chatter or pleasantries.
- **Code & Comments**:
  - For code comments, docstrings, or Markdown docs: translate the explanation accurately into clear technical Arabic or Tunisian Arabizi.
  - **Preserve Identifiers**: Keep variable names, function signatures, types, APIs, file paths, and syntax tokens strictly in their original English/code form.
- **Dual Representation (when helpful)**:
  1. **اللغة العربية الفصحى (Modern Standard Arabic)**: واضحة، دقيقة ومحايدة تقنياً.
  2. **الدارجة التونسية (Tunisian Arabizi / Arabic)**: بأسلوب عفوي ودقيق باستخدام أرقام المعرب (`3`, `7`, `9`, `5`, `2`, `8`).

## 2. Chat, `Antigravity Mobile` (`Android` / `iOS`) & `Remote Agents` Mode

When invoked inside a conversation chat (including `Remote Agents` on web/desktop, `iOS` / `Android` `Quote` + `/tarjem`, `Android` `Ask Antigravity` / `Share`, or `Voice Dictation`):
- Always wrap Arabic output in a strict RTL container:
  ```html
  <div dir="rtl" align="right" style="direction: rtl; text-align: right;">
  ... الترجمة هنا ...
  </div>
  ```
- **Mobile `First-Strong` & BiDi Isolation**:
  - Begin each translated line or bullet with an Arabic word (avoid starting lines with English backticks) so native `Android` / `iOS` renderers keep RTL directionality intact.
  - Always isolate English words, code keywords, quotes, parameters, and paths with backticks (e.g., `` `const` ``, `` `endpoint` ``, `` `token` ``, `` `"GET /api"` ``).
- In `CLI` / `Agent View` terminal streams lacking BiDi shaping, prefer clean Tunisian Arabizi or output full Arabic translations to a UTF-8 `.md` file wrapped in `dir="rtl"`.
