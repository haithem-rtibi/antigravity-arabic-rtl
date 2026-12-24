---
name: grill-me
description: >-
  Socratic architecture and plan interrogator (/grill-me) that stress-tests designs in Arabic or Tunisian Arabizi with strict RTL alignment and BiDi isolation for technical terms directly inside chat. Don't use when the user writes solely in English and does not request Arabic, Arabizi, or RTL output (use the built-in /grill-me command instead).
license: MIT
compatibility: Works across Antigravity App, Mobile, Web (Remote Agents), CLI, IDE, and open SKILL.md agents; zero external binaries required.
---

# Socratic Architecture & Plan Interrogation (`grill-me`)

Use this skill whenever the user triggers `/grill-me` in Arabic or Arabizi, asks to be "grilled" on an implementation idea in Arabic, or wants to stress-test a system design or plan in Arabic before writing code.

## 1. Native Chat Interaction (`Strict RTL Alignment`)

> [!IMPORTANT]
> **All interview questions and architectural debates MUST take place directly within the chat body.**
> Do NOT use LTR popup modals (such as `ask_question`). Conducting the interrogation in chat guarantees 100% genuine Right-to-Left alignment across Desktop App, Web (`Remote Agents`), and `Antigravity Mobile`, prevents BiDi layout bugs, and preserves a complete permanent architectural audit log.

- **Mandatory RTL HTML Container**:
  Every response during the interrogation MUST be wrapped in:
  ```html
  <div dir="rtl" align="right" style="direction: rtl; text-align: right;">
  ... المحتوى العربي هنا ...
  </div>
  ```

- **Strict BiDi Isolation**:
  Isolate EVERY English technical term, framework, database table, command, file path, quoted identifier, and type using code backticks (e.g., `` `Next.js` ``, `` `Supabase` ``, `` `Row Level Security` ``, `` `pnpm test` ``, `` `Server Actions` ``). Never allow unescaped Latin characters to scramble Arabic sentence order.
  - Keep any plain-text UI checklists (`update_steps` / `update_focus`) free of raw HTML tags.

## 2. Socratic Interrogation Protocol

1. **Do NOT write implementation code** during the interrogation phase.
2. Ask **2 to 3 sharp, critical architectural questions** per round directly in the chat body, focusing on:
   - Edge cases, error handling, and failure modes.
   - Database invariants, concurrency, and security rules (`RLS`, `Auth`).
   - Component state management and data flow.
   - User experience, empty states, and loading states.
3. Present clear numbered options (`1`, `2`, `3`) and challenge any weak assumptions.
4. Only when all architectural decisions are debated and confirmed by the user, summarize the final design and give the green light to proceed with implementation.
