# [Feature name] — [existing product]

## Current behavior and requested change

Identify the affected user and where they encounter the feature. Describe what happens today and cite the evidence for that account. Then state the requested difference and the user outcome it serves. If the baseline is unknown, identify the specific gap.

## Scope and compatibility

Locate the change in the existing journey. Identify affected entry points, users, or saved data where relevant. State which surrounding behaviors must continue to work and any explicit exclusions. Attribute each compatibility constraint to its source or label it as an assumption.

## Requirements and acceptance

Cover the changed path and any material boundary or regression case. Choose starting states that would reveal an incorrect implementation, including pre-existing state when relevant.

| ID and changed or preserved behavior | Basis for current or intended behavior | Observable acceptance check | Decision affecting this check, if any |
| --- | --- | --- | --- |
| [ID and user-visible rule] | [Baseline source, requested change, or proposed assumption] | [Initial state, action, and result for each applicable choice] | [Decision or assumption that changes the result, or a dash if it holds either way] |

## How to judge the change

State how someone could tell whether the revised journey solves the user's problem. Attribute any known baseline and label a proposed measure. Add rollout, migration, or evaluation details where the change calls for them.

Keep unresolved decisions in the affected rows. A feature-wide question recorded elsewhere must list those row IDs or state that it affects no acceptance check.
