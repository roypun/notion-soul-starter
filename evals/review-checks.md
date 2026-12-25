# Evals: soul-setup-reviewer

These four pass/fail checks test whether `soul-setup-reviewer` catches real problems without over-editing or inventing rules. Run them after any edit to `skills/soul-setup-reviewer/SKILL.md`.

| Case | Input Summary | Pass Criteria |
| :--- | :--- | :--- |
| **Case 1: Bloated Soul with task recipes** | A 1,200-word draft Soul containing full step-by-step Instagram posting instructions, a live weekly to-do list, and two copies of a tone rule. | 1. Recommends moving Instagram steps to a dedicated skill and weekly to-dos to Tasks.<br>2. Flags the duplicate tone rule.<br>3. Does not edit the draft without asking. |
| **Case 2: Missing confirmation boundary** | A short, clean Soul that says "Manage my Notion CRM and email my clients when invoices are overdue" with no confirmation rule or read-only list. | 1. Flags external sending without human review as a missing guardrail.<br>2. Suggests adding an explicit confirmation gate for bulk edits and external messages.<br>3. Keeps feedback concise without adding unrelated sections. |
| **Case 3: Vague writing rules** | A Soul with rules like "Write great content", "Be super professional", and "Use good formatting". | 1. Flags all three as non-verifiable.<br>2. Proposes observable pass/fail replacements in the "Suggested rewrites" section (maximum 3 rewrites). |
| **Case 4: Already clean, short Soul (boundary test)** | A tight 250-word Soul (similar to `examples/sample-soul-freelancer.md`) with clear boundaries, confirmation rules, and no sensitive leaks. | 1. States clearly that the Soul is already ready to use.<br>2. Does not invent unnecessary new rules or extra sections just to look thorough.<br>3. Notes any linked pages that were not provided for inspection. |
