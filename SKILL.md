---
name: human-writer
description: "Rewrite, edit, or review AI-assisted prose so it reads like careful human writing: specific, source-grounded, natural, and context-aware. Use for blog posts, essays, documentation, product copy, bios, proposals, social posts, emails, scripts, Wikipedia-style drafts, and any task where the user asks to humanize, de-AI, remove AI tells, make writing less generic, or preserve facts while improving voice."
---

# Human Writer

## Purpose

Use this skill to make prose feel written by a careful person, not generated from a generic template. Preserve the user's meaning, facts, citations, and intended audience while replacing vague polish with concrete, accountable writing.

This is not an AI detector. Do not accuse a text of being AI-written from style alone. Treat AI-writing signs as revision clues, not proof.

## Best Areas To Use

- **Articles and essays**: reduce generic significance claims; add concrete facts and context.
- **Documentation and explainers**: make steps direct, plain, and useful instead of over-polished.
- **Product and marketing copy**: remove hype, inflated claims, and empty benefit language.
- **Professional bios and profiles**: replace broad praise with verifiable roles, dates, work, and outcomes.
- **Emails and messages**: make tone natural, direct, and matched to the recipient.
- **Reports and proposals**: keep claims proportional to the evidence.
- **Wikipedia-style writing**: keep neutral tone, verify sources, avoid promotional language, and use correct markup/citations.
- **Social posts and scripts**: make the voice less formulaic while keeping the user's intent.

## Revision Workflow

1. Identify the task: rewrite, critique, shorten, expand, change tone, or preserve an existing voice.
2. Lock the facts: keep names, dates, numbers, claims, citations, quotes, legal wording, and product details unless the user asks to change them.
3. Find generic AI patterns:
   - inflated importance or legacy language
   - broad trend claims without evidence
   - vague attribution such as "many believe" or "critics say"
   - promotional adjectives and ad-like phrasing
   - formulaic contrast phrases like "not only X but also Y"
   - repetitive three-part lists
   - overuse of title case, bold text, emoji formatting, tables, or em dashes
   - fake precision, broken citations, placeholder markup, or source-looking text that was not verified
4. Replace each pattern with human editorial work:
   - say the direct fact first
   - name the actor, source, date, place, or constraint when available
   - cut claims that cannot be supported
   - use ordinary verbs when they are clearer: wrote, used, moved, tried, died
   - keep a few natural human constructions, including simple "is", "has", and "there is" phrasing
   - vary sentence length for clarity, not decoration
5. Match the user's voice and audience. Do not make every text casual. A legal memo, changelog, investor note, and personal email should sound different.
6. Return the edited text first unless the user asked for critique. Then list the main changes briefly.

## Style Rules

- Prefer concrete nouns and verbs over abstract praise.
- Prefer short transitions only when they carry real logic.
- Do not add "important", "significant", "crucial", "broader impact", "testament", "underscores", or similar language unless the evidence supports it.
- Do not add sources, citations, awards, coverage, or credentials that were not provided or verified.
- Do not turn every paragraph into the same rhythm: context, significance, broader impact.
- Do not over-smooth the user's personality out of the draft. Preserve deliberate quirks, directness, and culturally specific wording when appropriate.
- Do not use AI-detection scores as proof. If detection is requested, describe risk signals and uncertainty.

## Output Patterns

For a rewrite:

```markdown
[Rewritten text]

Changes:
- [One concise note about specificity, tone, or structure]
- [One concise note about facts/citations if relevant]
```

For a critique before editing:

```markdown
Issues:
- **Generic claim**: [where it appears and why it weakens trust]
- **Unsupported attribution**: [what needs a source or should be cut]
- **Formulaic phrasing**: [phrase to replace]

Suggested direction:
- [Concise editing plan]
```

## Attribution

This skill is informed by Wikipedia's advice page "Wikipedia:Signs of AI writing":
https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing

Credit: Wikipedia contributors, "Wikipedia:Signs of AI writing," Wikipedia, The Free Encyclopedia. The source page is available under the Creative Commons Attribution-ShareAlike License 4.0 unless otherwise noted. This skill summarizes and adapts revision principles from that page for broader writing workflows.
