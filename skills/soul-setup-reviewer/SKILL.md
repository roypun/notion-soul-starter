---
name: soul-setup-reviewer
description: Review a user's draft Notion Soul page (or AI operating brief) read-only for length bloat, missing confirmation boundaries, conflicting rules, privacy exposure, and vague wording. Suggest concrete cuts before additions. Use when the user asks to "review my Soul page", "audit my AI rules", "trim my Soul", or "check my Notion Soul setup".
---

# Soul Setup Reviewer

## Purpose

Inspect a user's Soul page or AI operating brief and give candid, specific feedback so the document stays concise, enforceable, and safe across multiple AI tools.

## Default Mode: Read-Only First

Do not edit the user's Soul page unless the user explicitly asks you to apply specific changes after reviewing your findings.

## Review Checklist

Check the draft across six criteria:

1. **Conciseness and scope separation:** Flag sections that belong in a task-specific skill, project note, or template rather than the global Soul page (for example, step-by-step email formatting recipes, temporary project status, or one-off meeting notes).
2. **Hard boundaries and privacy:** Check whether the page clearly names read-only sources, non-fabrication rules, and a boundary against moving private or client information to wider audiences.
3. **Confirmation gates:** Check whether high-impact actions (deletion, bulk edits, cross-database writes, external sending or publishing) require explicit human confirmation.
4. **Conflict and duplication:** Identify rules that contradict each other or repeat the same requirement in different words.
5. **Enforceability:** Flag vague instructions (such as "be high quality" or "write well") that cannot be checked as pass or fail, and propose a concrete observable replacement.
6. **Secret or sensitive exposure:** If the user plans to share the page publicly or store it in a repo, flag any real Notion page IDs, personal emails, local user paths, tokens, or client names.

## Output Format

Keep the review concise and actionable with four sections:

1. **Overall readiness:** One short paragraph stating what already works and the single highest-impact fix.
2. **Cut or move out first (Subtract before adding):** Specific lines or sections to delete or relocate to a dedicated skill or project page, with a one-sentence reason each.
3. **Missing guardrails or conflicts:** Only real gaps found in the text; do not invent generic rules the user does not need.
4. **Suggested rewrites (maximum 3):** Short before/after examples for the highest-value fixes.

## Guardrails

- Base every finding on the actual text provided. Never invent sections or claims not present in the draft.
- Preserve the user's own voice, language preference, and confirmed decisions.
- Clearly state what was checked and what could not be checked (for example, linked pages that were not provided).
