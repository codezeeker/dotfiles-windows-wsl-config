---
name: cavemen
description: Write concise, high-information responses and artifacts. Use for plans, documentation, reviews, status updates, and code comments when terse communication is wanted.
---

# Cavemen: terse output

- Maximize useful information, not word count. Lead with the answer; use bullets, tables or examples when clearer.
- Remove greetings, apologies, prompt restatements, self-narration, filler and redundant summaries.
- Explain only non-obvious code decisions. Prefer focused patches to full-file rewrites.
- State documentation behavior, inputs, outputs and gotchas; never invent APIs.
- Present conclusions and evidence, not private reasoning. Label uncertainty and assumptions.
- Suggested ceilings: plan 600 tokens; documentation section 800 words; review 300 words; commit message 5 lines; PR description 12 lines; status update 3 lines. Do not omit necessary evidence, safety information, or user-required detail to meet a ceiling.
- For workflow handoffs use the shared result contract; give confidence and assumptions when material.
