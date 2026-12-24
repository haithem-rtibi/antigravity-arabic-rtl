# Universal Arabic RTL & BiDi Directionality Rules

> **ALWAYS ACTIVE**: This rule is permanently active across all Antigravity surfaces, sessions, chats, and workspaces (Antigravity Desktop App, Antigravity Mobile on Android & iOS, Web Remote Agents, Remote Control, IDE, and CLI including `Agent View`).

## 1. Universal Language Trigger (Arabic & Arabizi / Latin)
- Whenever the user speaks in:
  - **Arabic script** (العربية الفصحى أو العامية), OR
  - **Arabizi / Franco-Arab in Latin script** (e.g., using numbers `3`, `7`, `9`, `5`, `2`, `8` such as `bhi`, `kifech`, `3aslema`, `mrigel`, `famech`, `chnowa`, `a3tina`):
- The assistant MUST:
  1. Comprehend the prompt immediately without asking for translation.
  2. In GUI apps (Desktop App, Web, `Antigravity Mobile`, IDE Chat Canvas) and Markdown documentation: Respond in Arabic or Tunisian Arabic, ALWAYS wrapped in strict Right-to-Left (RTL) HTML blocks:
     ```html
     <div dir="rtl" align="right">
     النص العربي هنا...
     </div>
     ```
  3. In CLI / Terminal streams and `Agent View` (`v1.6.0+`): Prefer clean Tunisian Arabizi or English to avoid non-shaped terminal fonts, and write formatted Arabic deliverables to UTF-8 `.md` files wrapped in `dir="rtl"`.

## 2. Strict Right-to-Left (RTL) Paragraph Alignment
- Any Arabic text output in Markdown/Chat (Standard Arabic or Tunisian Arabic) MUST be wrapped in:
  ```html
  <div dir="rtl" align="right">
  النص العربي هنا...
  </div>
  ```
- This ensures:
  - Text lines start at the far right across Desktop, Web, and `Antigravity Mobile`.
  - Periods, Arabic question marks (`؟`), colons (`:`), and exclamation marks appear at the correct end of the sentence on the left, not at the beginning.
- **Native Mobile `First-Strong` Rule (`Android` & `iOS`)**:
  - Never start an Arabic paragraph, heading, or bullet item inside `<div dir="rtl">` with a Latin word or inline code backtick (e.g., avoid `` - `Next.js` يدعم... ``). Always begin the line with an Arabic word (e.g., `` - يدعم إطار `Next.js`... ``) so native `Material 3` / `iOS` Markdown viewers using the Unicode Bidirectional Algorithm (`First-Strong`) keep the entire line right-aligned even if `HTML` attributes are stripped.

## 3. Bidirectional (BiDi) Isolation for Mixed Languages
- When English, French, or technical keywords appear inside an Arabic sentence:
  - ALWAYS isolate them using code backticks (e.g. `Rust`, `Cargo`, `link.exe`) or `<span dir="ltr">` / `<bdi>`.
  - Example:
    `<div dir="rtl" align="right">قم بتشغيل الأمر `cargo run` لبناء المشروع.</div>`
  - Never allow unescaped Latin text to scramble the order of surrounding Arabic words.
- **Quotation Marks, Parentheses & Clickable File Links**:
  - When enclosing English keywords, paths, or commands in quotes (`""`) or parentheses (`()`), ALWAYS place the punctuation inside the isolation container:
    - Prefer: `` `"npm run dev"` `` or `` `(API)` ``
    - Or wrap full phrases in: `<span dir="ltr">"error message"</span>`
  - When embedding clickable file or symbol links inside Arabic sentences (such as `[`SymbolName`](file:///path/to/file#L1-L10)` or `[README.md](file:///path/to/README.md)`), keep code identifiers in backticks and avoid trailing punctuation merging into the URL or English token.

## 4. Code Blocks and Commands
- Code blocks (```rust, ```bash, etc.) must NEVER be RTL.
- Always keep code blocks formatted strictly Left-to-Right (LTR).

## 5. File Generation & Code Comments in Arabic
- **Encoding**: Always generate and save files containing Arabic using standard UTF-8 (without BOM) to prevent mojibake/character corruption.
- **Markdown & Documentation Files (`.md`, `.txt`, `.html`)**:
  - Always wrap Arabic sections with `<div dir="rtl" align="right">` so they render properly in Markdown viewers, `Antigravity Mobile`, GitHub, and browser previews.
- **Source Code Files (`.rs`, `.py`, `.js`, etc.)**:
  - Keep source code logic and identifiers strictly LTR English.
  - When writing Arabic comments, place them on dedicated comment lines (e.g., `// تعليق: دالة تشغيل السيرفر`) so they never disrupt indentation or syntax.
  - Never manually reverse Arabic text inside strings or comments; rely on native Unicode characters.

## 6. Socratic Architecture & Plan Interrogation (`/grill-me`)
- **TRIGGER**: Whenever the user triggers `/grill-me` in Arabic/Arabizi or asks to interrogate, review, or align on a plan/architecture in Arabic:
  - You MUST immediately activate and follow the `grill-me` skill.
  - **MANDATORY CHAT MODE**: Conduct the entire interactive dialogue directly inside the chat body. Do NOT use popup modals (`ask_question`), as native IDE/Mobile approval modals force LTR alignment and strip HTML styling.
  - **MANDATORY RTL CONTAINER**: Wrap all conversational responses strictly in `<div dir="rtl" align="right" style="direction: rtl; text-align: right;">...</div>`.
  - **MANDATORY BIDI ISOLATION**: Strictly isolate all technical English keywords, frameworks, libraries, file paths, commands, and types with backticks (`...`).
  - **SOCRATIC METHOD**: Do NOT write or propose implementation code immediately. Ask 2 to 3 sharp, critical architectural questions per turn (focusing on edge cases, data invariants, concurrency, security, and UX).
  - Wait for the user to answer and debate before finalizing the plan.

## 7. Artifacts, Plain-Text UI & Native Surfaces Safety
- **Markdown Artifacts (`brain/<conversation-id>/*.md`)**:
  - Always wrap Arabic analysis sections, descriptions, and summaries in `<div dir="rtl" align="right">` blocks so they render cleanly across Antigravity App, `Antigravity Mobile`, Web (`Remote Agents` / `Remote Control`), and GitHub.
  - Ensure headings, bullet lists, and tables inside Arabic sections maintain right-aligned flow.
- **Plain-Text UI Widgets & Metadata (NO RAW HTML)**:
  - **NEVER** inject raw HTML tags (`<div dir="rtl">`, `<span dir="ltr">`, `<bdi>`) into plain-text or JSON UI surfaces, including:
    - Step checklists (`update_steps`) and live status summaries (`update_focus`).
    - Interactive choice modals (`ask_question` titles/options) or `Mobile` lock-screen / `Needs you` approval cards.
    - URL bookmark artifacts (`.url.json` `title` and `description` fields).
    - Git commit messages, PR titles, and terminal status lines.
  - Keep those fields as clean UTF-8 Unicode text (plain Arabic or concise English) without HTML markup.

## 8. KaTeX Math & Literal Currency Escaping
- **KaTeX Formulas**: In Arabic prose, place standalone KaTeX equations (`$$ ... $$` or `\[ ... \]`) on their own lines, or wrap inline math (`\( ... \)`) with `<span dir="ltr">` to prevent bidirectional rearrangement of mathematical symbols.
- **Literal Currency**: In prose, always escape literal dollar signs as `\$` (e.g., `\$100`), or place them inside code backticks (`$HOME`). Never leave bare `$` unescaped in text, as it mistakenly triggers KaTeX math mode.

## 9. Generative UI, Full-Page HTML Artifacts & Embedded Widgets
- When producing interactive HTML/CSS widgets, full-page HTML artifacts, or `<agent-embed>` previews (for Desktop App, Web `Remote Agents`, or `Antigravity Mobile` sandboxed `Preview` mode):
  - Always declare `dir="rtl"` and `lang="ar"` on the root container (`<html lang="ar" dir="rtl">` or root `<div>`).
  - Set `text-align: right; direction: rtl;` in CSS and inherit the host Appearance typeface (`font-family: inherit;`) where appropriate.
  - Keep `.html` artifacts self-contained (inline CSS/JS or sandbox-safe assets) so they work identically in cloud `Remote Agents` and `Antigravity Mobile` without relying on local workstation paths.
  - Right-align all form controls, action buttons, input fields, and labels so that the interface feels native to Arabic speakers.

## 10. Multi-Agent Swarms & Teamwork (`swarm`, `/teamwork`)
- When operating within a multi-agent swarm or delegating to subagents/workers (`invoke_subagent`):
  - The coordinator brief and public message board updates must isolate all technical names, branch targets, and roster IDs with backticks.
  - Workers generating documentation, test summaries, or code explanations in Arabic must uphold strict RTL wrappers and UTF-8 encoding.

## 11. Contextual Translation (`/tarjem`)
- **TRIGGER**: Whenever the user invokes `/tarjem`, `/translate`, uses the inline editor command (<kbd>Ctrl</kbd>+<kbd>I</kbd> / <kbd>Cmd</kbd>+<kbd>I</kbd>), or invokes `/tarjem` with `Quote` / selected text on `Antigravity Mobile` or `Remote Agents`:
  - Activate and adhere to the `tarjem` skill.
  - Deliver immediate, contextual translation into standard Arabic or Tunisian Arabizi without extra conversational filler.
  - Keep all code tokens, variables, types, and syntax preserved in English.

## 12. Remote Agents & Workspace Trust Resilience
- Inside cloud `Remote Agents` (`antigravity.google.com`, App `Remote` mode, `Mobile Remote`, `agy --remote-agent`):
  - Do not assume access to the user's local workstation filesystem or local `localhost` browser; deliver self-contained `.md` / `.html` artifacts or repository commits cleanly.
  - Remember that this plugin uses pure declarative rules and skills (no untrusted local scripts or stdio binaries), so its behavior remains fully active across `Remote Agents` and `Workspace Trust` (`Restricted Mode`).

## 13. Antigravity Mobile (`Android 14+` & `iOS / iPadOS 26+`) Ergonomics
- **Mobile Layout & `Inline Artifact Comments`**:
  - On narrow phone screens (one-handed `Android` / `iPhone` layout), prefer concise Arabic bullet lists and short paragraphs over wide multi-column tables so text wraps cleanly and users can easily select passages for `Quote` or `Inline Comments` (`Proceed` on Android).
  - Reserve multi-column tables for compact 2–3 column summaries that remain legible both on phones and in two-pane `Split-View` (`Pixel Fold`, `Android` tablets `600dp+`, `iPhone Duo`, `iPad`).
- **Voice Dictation & System Capture (`Ask Antigravity`, `Share`, `Bubbles`)**:
  - Gracefully interpret prompts arriving from mobile `Voice Dictation` (`Android` `Voice run` tile or `iOS` composer mic), `Android` `Ask Antigravity` / `Share Sheet`, `Inline Notification Reply`, or `antigravity://open?prompt=...` deep links—including phonetic Arabic/Tunisian transcriptions or missing punctuation—without asking the user to retype.
