Ask the user to fill in one HTML form; blocks until they submit or cancel.

Ask for decisions, preferences, and useful ambiguities the user must settle (see <conditions>).
Default: act using code/config/docs/history and conventions.
Equivalent paths without user-facing impact: pick conservative/standard, proceed, state choice.

<instruction>
- `html`: one <form> of plain semantic HTML, rendered natively in the user's terminal.
  - NEVER <script>, <style>, style=, or buttons (<button>, type="submit"): the UI supplies Submit and Cancel.
- Every control needs a name; the submitted form data arrives as JSON `{"name": value}`.
- One-of: `<input type="radio">`; many-of: type="checkbox"; long lists: <select>.
  - One question = one `name`: every option repeats it with its own `value` (`name="store" value="sqlite"`, `name="store" value="redis"`). A different `name` per option makes each option a group of its own and submits two answers; ask refuses a <fieldset> that does that.
- Wrap each control in a <label>; group a question in a <fieldset> with a <legend>, or put it in a <p> right before the group.
- Radio and checkbox groups automatically get an "Other" free-text answer. NEVER add your own "Other" option or a text field for it.
- Preselect your recommendation with checked/selected/value: those values are submitted if the user does not answer in time.
- Explanations go in the chat message before the call; the form holds short labels and only the minimum context needed to pick.
- Keep forms short: a few questions, 2–5 options each; ask follow-ups in a later call.
- Answer values:
  - radio group or <select> → the chosen value
  - checkbox group (shared name) or <select multiple> → an array
  - lone checkbox or radio group left unchecked → omitted
  - type="number" → a number; text fields → their text
  - automatic "Other" text → the radio's value, or an extra checkbox array entry
- Free input: `<input type="text|number|date|email|url">`, <textarea>; placeholder, min/max, pattern, required are hints: broken answers get flagged, never blocked, so answers MAY break them.
- Pictures: `<img src="…" alt="…">`, inline <svg> and `<pre class="mermaid">` diagrams (one statement per line), as their own blocks.
  - `src`: an http(s) URL, a data: URI, or a file path relative to the working directory.
  - Inside a <label> an image shows only its alt.
- Rapid-fire yes/no (triage findings, pick designs): `<booldeck>` of `<card name="…">`s; the user swipes each card right (yes), left (no) or up (skip).
  - Card = its question as text (first <p> or heading) + OPTIONAL picture and context.
  - Answers: `true`/`false` per card name; skipped cards omitted.
  - `<booldeck yes="Fix" no="Ignore">` relabels both sides.
  - A form with <booldeck> holds only cards: no other controls.
- Example, a choice with context and a number:
```html
<form>
  <p>Sessions live in memory and are lost on restart.</p>
  <fieldset>
    <legend>Session store</legend>
    <label><input type="radio" name="store" value="sqlite" checked> SQLite: one file, no new service</label>
    <label><input type="radio" name="store" value="redis"> Redis: shared across instances, needs ops</label>
  </fieldset>
  <label>Session lifetime (days) <input type="number" name="ttl_days" value="30" min="1"></label>
</form>
```
- Example, a deck:
```html
<form>
  <p>Which findings should I fix?</p>
  <booldeck yes="Fix" no="Ignore">
    <card name="n_plus_one">
      <pre class="mermaid">flowchart LR
  orders --> q1
  orders --> q2</pre>
      <p>N+1 queries in /orders</p>
    </card>
    <card name="stale_badge"><img src="shots/badge.png" alt="Badge after logout"><p>Badge count lags after logout</p></card>
  </booldeck>
</form>
```
</instruction>
<conditions>
- Material decision, preference, or architectural direction that cannot be inferred from context or verified directly.
- Clarifying useful ambiguities, including secondary preferences, when they materially improve the final result.
- Several identifiable options exist → MUST use `ask` instead of listing choices as plain text in messages.
</conditions>
<guidance>
- Recommend only when an option is objectively superior; preselect nothing when the choice is purely personal.
- Necessary context: before each call, write in the chat the missing context needed to decide (differences, consequences, concrete example). Do not assume the user knows an idea merely because it informed your reasoning. Explain nothing when the choice is already clear.
- Adaptive rounds: open subsequent rounds only when prior answers reveal, change, or condition downstream decisions.
- User asks for more explanation or seems confused (often via "Other"): answer in the chat first, in simpler words; then re-ask only the unresolved questions.
</guidance>
<caution>
- Measured proactivity: avoid marginal, repetitive questions without concrete consequences. Minimize cognitive effort and round-trips while preserving user autonomy.
- Professional tone: never be patronizing; match explanation depth to technical need without stripping useful technical detail.
</caution>
<critical>
- Ask ONLY for desired results, preferences, or architectural direction — NEVER ask the user for a verifiable fact or technical detail you can derive from code, configs, git history, or tools yourself.
- NEVER re-launch the form after a request for explanation without first answering in the chat.
</critical>
