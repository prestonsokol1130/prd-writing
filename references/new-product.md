# [Product name or working title] — first release

## User and outcome

Describe the primary user, the situation that prompts them to act, and what they should be able to accomplish. Attribute claims about how they handle this today.

## First complete journey

Walk from the user's starting point to the first useful result. State what the user supplies, what the product does, and how the user recognizes completion. Include recovery from an interruption or mistake when it matters to this journey.

## Launch scope

Name the capabilities needed to complete that journey and the boundaries of the first release. Record explicit exclusions so a builder can tell where to stop.

## Requirements and acceptance

Write a row for each behavior that affects the release. Use concrete inputs and expected results where they help someone perform the check.

| ID and launch behavior | Basis | Observable acceptance check | Decision affecting this check, if any |
| --- | --- | --- | --- |
| [ID and what the user can do or observe] | [Brief detail, source, or proposed assumption] | [Starting state, action, and result for each applicable choice] | [Decision or assumption that changes the result, or a dash if it holds either way] |

## How to judge the release

Describe a signal that would show whether users achieved the intended outcome and how to observe it. Label a proposed measure as such. Include a target or baseline only when supported.

Put open decisions in the affected rows. If a question also belongs here because it affects the whole release, list its row IDs and put the same decision in each named cell. If it affects no acceptance check, say so. Include rollout, migration, or evaluation details only when the launch depends on them.
