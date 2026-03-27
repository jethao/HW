---
name: hw-design
description: Use this skill when the user wants to run or update the AirHealth hardware design workflow in the repository, including EE, ID, ME, review, and manager sign-off under the HW directory.
---

# HW Design

## Overview

This skill encapsulates the AirHealth hardware workflow currently defined by the files in `HW/Agents/` and `HW/manager.md`. It is for document-based hardware design orchestration, not software implementation.

Use this skill when the user asks to:

- run the hardware design workflow
- update hardware specs after a PRD or role change
- regenerate EE, ID, or ME design artifacts
- run or re-run hardware reviews
- produce final manager PASS / FAIL outputs under `HW/Manager`

This skill was derived from:

- `HW/Agents/role-ee.md`
- `HW/Agents/role-id.md`
- `HW/Agents/role-me.md`
- `HW/Agents/role-review.md`
- `HW/manager.md`

If those source files change later, update this skill to keep it aligned.

## Read First

Always read:

- `PM/PRD/PRD.md`
- `HW/Agents/role-ee.md`
- `HW/Agents/role-id.md`
- `HW/Agents/role-me.md`
- `HW/Agents/role-review.md`
- `HW/manager.md`

Read current hardware artifact state before editing:

- `HW/EE/`
- `HW/ID/`
- `HW/ME/`
- `HW/Manager/`

Read `PM/Designs/feature.md` or `PM/Designs/design-spec.md` only if they materially affect the hardware package.

## Workflow

### 1. Build Current Context

- Identify the latest EE, ID, ME, review, and manager versions already present.
- Determine whether the request is a full rerun or a targeted update.
- Reuse still-valid subsystem artifacts when possible.

### 2. Update The Needed Design Lanes

Run the affected designer roles first, parallelizing independent work when helpful.

#### EE lane

Purpose:

- architect the electrical system from the PRD
- choose components
- define interfaces, performance targets, validation, and certification considerations

Outputs in `HW/EE`:

- `EE_Design_Spec_v{version}.md`
- `EE_Change_History.md`

EE spec must include:

- overview
- requirements traceability
- system architecture
- text block diagram
- graph-based diagram preferred
- communication interfaces between components
- component selection
- representative datasheet references and package dimensions
- power architecture
- interfaces
- performance
- test specifications
- certification
- risks and assumptions
- key BOM summary

#### ID lane

Purpose:

- define form factor, dimensions, and spatial constraints for EE and ME

Outputs in `HW/ID`:

- `ID_Spec_v{version}.md`
- `ID_Change_History.md`

ID spec must include:

- product overview
- dimensions
- spatial allocation
- industrial constraints
- layout guidance
- user considerations
- risks and assumptions

#### ME lane

Purpose:

- define structure, packaging, assembly, and physical support for the EE system within the ID envelope

Outputs in `HW/ME`:

- `ME_Design_Spec_v{version}.md`
- `ME_Change_History.md`

ME spec must include:

- overview
- requirements traceability
- structure design
- EE integration
- packaging strategy
- materials and process
- certification considerations
- tolerance and assembly
- risks and assumptions

## Review Stage

After the relevant design artifacts are updated, run strict reviews.

Reviewer outputs:

- `HW/EE/EE_Review_v{version}.md`
- `HW/ID/ID_Review_v{version}.md`
- `HW/ME/ME_Review_v{version}.md`

Review each subsystem for:

- completeness
- feasibility
- safety
- PRD traceability
- cross-team consistency
- certification awareness
- test coverage adequacy

Review format must include:

- document info
- status
- summary
- findings
- change suggestions
- required actions

Allowed statuses:

- PASS
- PASS WITH COMMENTS
- FAIL

Do not give PASS if critical issues exist.

## Closure Loop

If any review is not PASS:

- revise the owning subsystem artifact
- update dependent subsystems when the change crosses lanes
- re-run the affected review
- repeat until closure is evidenced in the files

The manager requires evidence of closure, not design-team claims.

## Manager Stage

Manager outputs in `HW/Manager`:

- `System_Review_Summary_v{version}.md`
- `System_Pass_Status_v{version}.md`

Manager responsibilities:

- review all current subsystem review documents
- verify feedback is addressed
- make final PASS / FAIL decision
- create only manager outputs, not design documents

Manager PASS rules:

- EE review = PASS
- ID review = PASS
- ME review = PASS
- all feedback addressed

Otherwise:

- system = FAIL

Manager summary must include:

- reviewed document versions
- EE / ID / ME review status
- feedback closure check
- unresolved issues
- ownership tracking
- final decision
- rationale
- next steps if FAIL

## Versioning Rules

- Create a new version when the PRD changes, a role file changes, or review findings require material updates.
- Keep prior design and review versions intact.
- Update change-history files whenever a new subsystem version is created.
- Mixed subsystem versions are acceptable only when unchanged lanes are still valid and the manager summary states the exact reviewed set.

## Practical Guidance

- Prefer targeted updates over full rewrites when only one lane changed.
- Verify evidence from current files before manager sign-off.
- Keep the role files and this skill aligned over time.
- Use subagents when helpful for independent design lanes or independent review passes.

## Example Requests

- "Use $hw-design to run the AirHealth hardware workflow from the current PRD."
- "Use $hw-design to update the EE architecture after `HW/Agents/role-ee.md` changed."
- "Use $hw-design to regenerate manager outputs after hardware review updates."
