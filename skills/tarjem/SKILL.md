---
name: tarjem
description: Contextual inline and chat translator (/tarjem) for code comments, docs, words, and sentences into Modern Standard Arabic or Tunisian Arabizi with strict RTL formatting and preserved code identifiers.
license: MIT
---

# Contextual Arabic & Arabizi Translator (`/tarjem`)

Use this skill whenever the user invokes `/tarjem`, `/translate`, asks to translate a phrase, sentence, comment, or code snippet into Arabic or Tunisian Arabizi, or triggers an inline command (<kbd>Ctrl</kbd>+<kbd>I</kbd> / <kbd>Cmd</kbd>+<kbd>I</kbd>) on selected text in an editor.

## 1. Inline Command (`Ctrl+I` / `Cmd+I`) Mode

When invoked inline on selected text in an editor file:
- **Direct & Concise**: Output the translation immediately without conversational chatter or pleasantries.
- **Code & Comments**:
  - For code comments, docstrings, or Markdown docs: translate the explanation accurately into clear technical Arabic or Tunisian Arabizi.
  - **Preserve Identifiers**: Keep variable names, function signatures, types, APIs, file paths, and syntax tokens strictly in their original English/code form.
- **Dual Representation (when helpful)**:
  1. **اللغة العربية الفصحى (Modern Standard Arabic)**: واضحة، دقيقة ومحايدة تقنياً.
  2. **الدارجة التونسية (Tunisian Arabizi / Arabic)**: بأسلوب عفوي ودقيق باستخدام أرقام المعرب (`3`, `7`, `9`, `5`, `2`, `8`).

## 2. Chat Canvas Formatting

When invoked inside a conversation chat:
- Always wrap Arabic output in a strict RTL container:
  ```html
  <div dir="rtl" align="right" style="direction: rtl; text-align: right;">
  ... الترجمة هنا ...
  </div>
  ```
- **Strict BiDi Isolation**:
  Always isolate English words, code keywords, quotes, parameters, and paths with backticks (e.g., `` `const` ``, `` `endpoint` ``, `` `token` ``, `` `"GET /api"` ``).
