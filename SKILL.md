---
name: prd-writing
description: Draft or revise a product requirements document (PRD) when someone wants to turn a product idea, feature request, or existing brief into scoped requirements and acceptance criteria for builders.
---

# Write a product requirements document

## Start with what is known

Read the request, earlier decisions, and supplied material. Identify who needs to do what, why it matters, and what belongs in this release. For a revision, retain settled decisions and update the checks affected by the change.

If a relevant repository is available, trace the affected journey through its implementation, tests, or product notes. Cite the specific relative path and, where helpful, the symbol or test that supports a baseline claim. Distinguish observed behavior from the requested change. Without a repo, use the supplied account of current behavior and attribute it. Mark an unchecked premise **Assumption** if the draft relies on it, or **Open question** if a decision is still needed.

## Choose the outline

Infer the type from the scope. A first release of a standalone product uses [New product or app](references/new-product.md). A change within a product people already use, even a wholly new capability, uses [Existing-product feature](references/existing-feature.md). Read only the selected template once the scope is clear.

Draft immediately when the intended user, outcome, and release boundary are clear enough to write meaningful checks. Otherwise ask once for the few missing decisions that establish them. Ask about the type only when both routes fit. Use at most four questions across the batch, counting each independent ask, including follow-ups inside a bullet. Leave choices that can wait as labeled assumptions or row-level decisions. After even a partial reply, draft. If the user asks to skip questions or interaction is unavailable, draft under an explicit scope assumption.

## Write for the builder

Place the basis, an observable acceptance check, and any blocking decision beside each consequential behavior. A builder can see what to verify now and which assertion must wait for a decision.

Give each row a short identifier and a specific basis, such as a detail from the brief or a path supporting the baseline. Use a concrete starting condition, action, and observable result. For an undecided rule, use one input that distinguishes the choices and spell out the observable result under each candidate. For example, on a second attempt, one policy blocks the action and leaves the count at one, while another allows it and raises the count to two. Mark those alternatives pending. Split any assertion that can already be verified into its own row.

Before handing over the PRD, trace **each open question and assumption back to the checks**. If changing its answer would change a check's expected result, put the decision or labeled assumption in that row's decision cell, even if it already appears in the basis or scope. A question recorded elsewhere must name every affected row or state that it affects no acceptance check. Inspect each row it names and replace any dash with the decision. Use a dash only after confirming the check holds across the remaining choices.

Return the filled PRD in Markdown unless the user specifies a format or destination.
