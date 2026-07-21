---
name: prompt-qa-picker
description: Generate a batch of clickable multiple-choice/free-text questions (as JSON) for the user's "Prompt Q&A" HTML picker tool, and hand over the picker tool itself. Use whenever the user asks for "the picker", "clickable questions", "questions for the picker", "a batch of questions I can click through", or wants to gather several preferences/decisions from themselves before a bigger task (e.g. planning infra, scoping a project, setting up a new tool) and prefers answering via click-through buttons over typing out prose answers to many questions at once.
---

# Prompt Q&A Picker

The user has a local, single-file HTML tool ("Prompt Q&A" / `question-picker.html`) that
renders a batch of questions as clickable buttons (single-select, multi-select, or free
text), lets them click through all of them, and produces a clean `Q: / A:` text block they
paste back into a prompt. This exists because Claude's built-in clickable-question tool
(`ask_user_input_v0`) is capped at ~1-3 questions per turn — this tool lets the user answer
10-20+ in one pass.

## When to use this skill

- The user asks for "questions for the picker" or similar, in any conversation, even a
  brand-new one where this context hasn't come up.
- The user is about to make several related decisions (e.g., scoping a Terraform module,
  planning a GCP project layout, setting up a new device/integration) and would benefit
  from a batch of upfront questions rather than one-by-one prose Q&A.
- The user explicitly says they want clickable/multiple-choice questions instead of typing
  a paragraph of answers.

Don't use this for a single quick clarifying question — that's what `ask_user_input_v0` is
for. This skill is for **batches** (roughly 5+) where click-through is faster than typing.

## What to do

1. **Generate the questions as JSON** matching the schema below. Aim for genuinely useful,
   mutually exclusive options per question — not vague catch-alls. Include a `text`-type
   question at the end if there's room for something that doesn't fit multiple choice.
2. **Output the JSON in a code block** so the user can copy it straight into the tool.
3. **Attach/provide the picker tool itself** (`assets/question-picker.html`) if the user
   doesn't already have it saved locally — copy it to the outputs directory and present it
   with `present_files`. If they've already used it earlier in this conversation, you don't
   need to resend it — just give them the JSON.
4. When the user pastes back the `Q: / A:` output from the tool, treat it as their answers
   and proceed with the task using that context.

## JSON schema

```json
{
  "questions": [
    { "id": "q1", "text": "Question text here", "type": "single", "options": ["Option A", "Option B"] },
    { "id": "q2", "text": "Multi-select question", "type": "multi", "options": ["A", "B", "C"] },
    { "id": "q3", "text": "Open-ended question (no options)", "type": "text" }
  ]
}
```

- `type: "single"` — one option selectable (radio-button behavior).
- `type: "multi"` — multiple options selectable (checkbox behavior).
- `type: "text"` — no options, free-text answer only.
- Every question also has an optional comment/free-text field in the tool regardless of
  type, so don't worry about over-engineering options to capture every edge case — the
  user can always add a comment.
- Keep `options` short (2-6 words each) and mutually exclusive where possible.

## Example invocation

User: "Give me questions for the picker to scope out this new GKE cluster."

→ Generate 8-12 `single`/`multi` questions covering region, node pool sizing, autoscaling,
networking (VPC-native, PSC, etc.), environment, and anything else relevant to a GKE scope
— plus one closing `text` question for anything not covered. Output the JSON block, and
remind the user to paste the answers back when done.
