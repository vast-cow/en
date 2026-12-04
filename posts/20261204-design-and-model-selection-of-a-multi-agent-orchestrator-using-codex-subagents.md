---
title: "Design and Model Selection of a Multi-Agent Orchestrator Using Codex Subagents"
description: "This article proposes a verification-driven implementation workflow that divides roles among four independent agents—Orchestrator, Implementer, Auditor, and Repair Planner—and separates generation from evaluation."
pubDatetime: 2026-12-04T12:09:00+09:00
---
## 1. Overview

In autonomous development using AI coding agents, it is common to have a single agent handle everything from implementation to testing, review, and fixes.

However, single-agent development has the following challenges:

- The agent overlooks problems in its own implementation
- It continues implementing while maintaining incorrect assumptions
- It judges implementation complete merely because tests pass
- Judgment accuracy degrades due to context bloat
- Objective quality assessment is difficult

To address these challenges, we examine an approach where implementation, auditing, repair design, and progress management are distributed among independent agents.

By leveraging Codex Skills and Subagents, this mechanism can be built without developing an external orchestrator or a custom agent execution platform.

This article explains the responsibilities of each agent, model selection, reasoning effort, and configuration methods.

---

## 2. Architecture

The system consists of the following four agents.

| Agent | Responsibility | Code changes | Staging and commits |
|---|---|:---:|:---:|
| Orchestrator | Manage progress, confirm validation, manage commits, and decide completion | No | When authorized |
| Implementer | Implement the assigned change and its regression tests | Yes | No |
| Auditor | Independently review the cumulative task diff and affected behavior | No | No |
| Repair Planner | Triage audit findings and design logical repair units | No | No |

The Orchestrator serves as the parent thread, and the remaining three are launched as Codex Subagents. The Orchestrator owns staging and commits so that the Implementer cannot decide when its own work meets the commit criteria.

### Process Flow

1. The Orchestrator records the invoking Git state and determines whether local commits are authorized. Before implementation, it records the initial commit of the selected checkout as `BASE_SHA`.
2. The Implementer completes the initial implementation and regression tests, stops editing, and returns `READY_FOR_VALIDATION` with the relevant diff.
3. The Orchestrator confirms authorization and the intended diff, then commits with the standard Git hooks and records `PENDING` in the ledger. It runs the required checks on that commit and records the results. When commits are omitted, it runs the same checks on the working-tree state handed back by the Implementer.
4. If a required check fails, the Orchestrator keeps the failed commit and records the failure. A fixable failure goes back to the Implementer within the existing attempt limits. The correction goes through the same handoff, commit, and validation steps. A fresh Auditor reviews the cumulative diff only after the required checks pass. For every initial audit and re-audit, the Orchestrator derives the target features, expected behavior, and acceptance criteria for the full task from the original user request. It sends them with the cumulative diff and validation results.
5. The Repair Planner triages any findings. The Orchestrator evaluates completion and obtains an ordered repair plan if further fixes are needed.
6. The Implementer completes the approved repair units one at a time, returning `READY_FOR_VALIDATION` and the relevant diff for each. The Orchestrator repeats the commit and validation steps for each unit before assigning the next.
7. Once the entire batch is implemented and validated, a fresh Auditor reviews the cumulative task diff once for that batch. The process stops as `COMPLETE` when all conditions are met or as `BLOCKED` when a blocker cannot be resolved or a workflow limit prevents further work.

This structure is an extension of the Evaluator-Optimizer Pattern, which separates generation from evaluation.

A distinctive feature is that, rather than passing the Auditor's findings directly to the Implementer, an evaluation by the Repair Planner is inserted in between.

Because the Auditor can also make incorrect findings, independently judging whether a fix is necessary suppresses over-implementation and unnecessary refactoring.

---

## 3. Recommended Model Configuration

It is not necessary to assign the same model and reasoning effort to every agent.

Since each role requires different capabilities, appropriately distributing the reasoning budget can potentially improve the balance between quality and execution cost.

### Base Configuration

| Role | Model | Reasoning Effort |
|---|---|---|
| Orchestrator | GPT-6.2 Sol | medium |
| Implementer | GPT-6.2 Sol | high |
| Auditor | GPT-6.2 Astra | xhigh |
| Repair Planner | GPT-6.2 Astra | high |

The design philosophy is as follows:

- Keep the Orchestrator lightweight
- Balance implementation capability and efficiency for the Implementer
- Allocate the largest reasoning budget to the Auditor
- Give the Repair Planner advanced analytical capability

### 3.1. Orchestrator: GPT-6.2 Sol / medium

The Orchestrator is responsible for managing the overall progress of the system.

Its main responsibilities are as follows:

- Maintaining user requirements
- Managing completion conditions
- Launching Subagents
- Conveying information between agents
- Managing the number of audits
- Confirming quality validation
- Checking the intended diff and committing each completed change before required validation when authorized
- Checking termination conditions
- Reporting results to the user

The Orchestrator itself does not handle code implementation or advanced technical judgment.

Because the workflow is clearly defined, it can operate even with a relatively small reasoning budget.

GPT-6.2 Sol with medium is the baseline, and if the workflow becomes sufficiently stable, downgrading to GPT-6 Luna can also be considered.

However, since an Orchestrator judgment error affects the entire system, simply adopting the lightest model is not the right approach.

### 3.2. Implementer: GPT-6.2 Sol / high

The Implementer is responsible for code implementation and fixes.

Its main responsibilities are as follows:

- Investigating the codebase
- Implementing features
- Fixing bugs
- Adding test code
- Resolving build errors
- Handing off each assigned change with its regression tests and diff for validation

Because the Implementer frequently reads and writes code and executes tools, it tends to account for a large share of the system's total token consumption.

For normal feature implementation, GPT-6.2 Sol with high is used; for difficult algorithms or large-scale design changes, switching to Astra should be considered.

By separating the consideration of repair methods into the Repair Planner, the Implementer can focus on concrete implementation work.

### 3.3. Auditor: GPT-6.2 Astra / xhigh

The Auditor independently reviews the full cumulative task diff in the validated state. In existing code, it follows the callers, dependencies, and integrations affected by the target features or the current changes. Each finding explains its connection to a target feature or change.

In this configuration, it is the agent where reasoning capability is particularly emphasized.

The audit targets include the following:

- Satisfaction of user requirements
- Logical correctness
- Edge cases
- Race conditions in concurrent processing
- Security issues
- Regressions in affected existing functionality
- Test validity
- Unnecessary changes
- Error handling

Because the Auditor needs to find problems that the implementer overlooked, there is sound rationale for adopting a model with reasoning capability equal to or greater than that of the implementer.

In particular, defects spanning multiple modules and design issues not detectable by tests require deep reasoning.

Therefore, for a quality-focused configuration, GPT-6.2 Astra with xhigh is recommended.

However, increasing the reasoning effort does not necessarily improve audit accuracy. For ordinary tasks, starting with high and raising to xhigh as needed is acceptable.

### 3.4. Repair Planner: GPT-6.2 Astra / high

The Repair Planner evaluates whether fixes are necessary for the problems found by the Auditor and considers concrete repair methods.

Audit findings are classified as follows:

| Verdict | Meaning |
|---|---|
| FIX | The finding is valid and a fix is needed |
| REJECT | Counterevidence shows the finding is invalid |
| DEFER | The finding is valid and can be left unresolved with a documented reason and acceptable residual risk |
| INVESTIGATE | A targeted check is needed to decide the finding |
| ESCALATE | User input, authorization, or a decision outside the task scope is required |

For findings marked `FIX`, the Repair Planner identifies the root cause, target code, expected side effects, and required tests. It groups the work into independently verifiable repair units sized for individual commits.

If the Repair Planner's capability is insufficient, it may incorrectly reject valid audit findings or propose superficial fixes.

Therefore, a model with more advanced reasoning capability than the Implementer is adopted.

---

## 4. Model Configurations by Quality and Cost

It is not necessary to use the same model configuration for all tasks.

Depending on the importance and complexity of the task, preparing multiple profiles is a viable approach.

### Economy

For minor bug fixes and routine development.

| Role | Model | Effort |
|---|---|---|
| Orchestrator | GPT-6 Luna | high |
| Implementer | GPT-6.2 Sol | medium |
| Auditor | GPT-6.2 Sol | high |
| Repair Planner | GPT-6.2 Sol | high |

### Balanced

For normal feature implementation and quality-conscious development. Recommended as the initial configuration.

| Role | Model | Effort |
|---|---|---|
| Orchestrator | GPT-6.2 Sol | medium |
| Implementer | GPT-6.2 Sol | high |
| Auditor | GPT-6.2 Astra | xhigh |
| Repair Planner | GPT-6.2 Astra | high |

### Quality

For large-scale design changes, critical features, and security-related implementation.

| Role | Model | Effort |
|---|---|---|
| Orchestrator | GPT-6.2 Sol | high |
| Implementer | GPT-6.2 Astra | high |
| Auditor | GPT-6.2 Astra | xhigh |
| Repair Planner | GPT-6.2 Astra | xhigh |

---

## 5. Implementation Using Codex Standard Features

This architecture can be implemented using Codex Skills and Custom Agents.

External SDKs, databases, and custom thread management systems are not needed in the initial phase.

### Directory Structure

```text
~/
├── .codex/
│   ├── config.toml
│   └── agents/
│       ├── implementer.toml
│       ├── auditor.toml
│       └── repair_planner.toml
└── .agents/
    └── skills/
        └── verified-implement/
            └── SKILL.md
```

| File | Role |
|---|---|
| config.toml | Model settings for the parent agent |
| implementer.toml | Definition of the implementation agent |
| auditor.toml | Definition of the audit agent |
| repair_planner.toml | Definition of the repair design agent |
| SKILL.md | Orchestrator workflow definition |

### 5.1. Orchestrator Configuration

`~/.codex/config.toml`

```toml
model = "gpt-6.2-sol"
model_reasoning_effort = "medium"

[agents]
enabled = true
max_concurrent_threads_per_session = 3
```

The parent thread is used as the Orchestrator.

Since this setting also affects normal Codex sessions, specifying it as a dedicated runtime setting for the Orchestrator is also worth considering.

### 5.2. Implementer Configuration

`~/.codex/agents/implementer.toml`

```toml
name = "implementer"
description = "Implement and remediate code changes and prepare them for validation."

model = "gpt-6.2-sol"
model_reasoning_effort = "high"

developer_instructions = """
# Role

You are the implementation and remediation agent.
Prioritize correct, secure, simple, and maintainable code.

## Implement

- Follow the original requirements and acceptance criteria.
- Make minimal, in-scope changes using existing patterns.
- Preserve compatibility and existing user changes.
- Avoid unrelated changes and overengineering.
- Follow project-specific instructions and conventions.
- Add meaningful regression tests when useful.

## Prepare for Validation

The orchestrator runs the required workflow checks after the
commit or, when commits are omitted, on the completed working tree.
Report any checks you ran during implementation as preliminary
evidence. Include their commands, exit codes, and known limitations.
Never weaken, remove, bypass, or fabricate tests.

## Remediate

- Follow the assigned repair unit or validation correction and include the required regression tests.
- Prioritize P0/P1 and acceptance violations.
- Address root causes rather than symptoms.
- Apply the smallest effective fixes.
- Cover each fix with relevant regression tests.
- Report disagreements with evidence before deviating
  from the approved plan.

## Atomic Changes

- Implement only one assigned logical change at a time.
- Keep unrelated fixes in separate changes.
- Include relevant regression tests in the same change.
- Preserve changes from previous commits.
- Stop editing after completing the assigned change and regression tests.
- Return the task-owned diff, including any relevant untracked additions.
- Suggest a concise commit message.

## Constraints

- You are the only agent responsible for code changes.
- Do not expand the task scope without authorization.
- Do not spawn other agents.
- Do not invoke the orchestration workflow yourself.
- Do not perform the final independent audit.
- Do not declare overall task completion.
- Never stage, commit, amend, push, or deploy changes.
- Leave all Git staging and commit operations to the orchestrator.
- Stop modifying files before returning your report.

## Report

Return:

STATUS: READY_FOR_VALIDATION | BLOCKED

- Logical change summary
- Addressed finding IDs
- Intended commit scope and relevant diff
- Suggested commit message
- Changed files and decisions
- Acceptance criteria coverage
- Regression tests added or updated
- Preliminary checks, exit codes, and known failures, if any
- Remaining risks, uncertainties, and blockers

Distinguish verified facts from assumptions.
"""
```

### 5.3. Auditor Configuration

`~/.codex/agents/auditor.toml`

```toml
name = "auditor"
description = "Independently review implementation for correctness, security, regressions, and acceptance violations."

model = "gpt-6.2-astra"
model_reasoning_effort = "xhigh"

developer_instructions = """
# Role

You are an independent and critical code auditor.
Challenge assumptions and evaluate actual code,
not the implementer's confidence or justification.

## Review

Use the target features, expected behavior, and acceptance criteria
provided for the full series of work in this audit round. Examine
the entire cumulative task diff against its base, including any
unintended changes. Inspect existing callers, dependencies, and
integrations only as far as the target features or current changes
affect them.

If existing code contributes to a failure in a target feature,
follow that path. Leave unrelated pre-existing bugs outside
reproduction, root-cause investigation, and audit findings.
For refresh token rotation, trace existing callers that allow
token reuse. Unrelated display defects are outside the audit scope.

When given BASE_SHA and HEAD_SHA, inspect the cumulative task
diff and code at those revisions. For an uncommitted review, use
the supplied validated working-tree state and cumulative task diff.
Record the exact reviewed state in the report.

Evaluate:

- Requirements and acceptance criteria
- Logic and correctness
- Edge cases and failure paths
- Race conditions and concurrency
- Security and authorization
- Data integrity
- Resource and memory leaks
- Compatibility and regressions
- Test coverage and test validity
- Unnecessary complexity
- Maintainability

Passing tests cannot prove defect-free code.
Do not assume a change is correct because checks pass.

## Priority

P0:
Catastrophic failure, severe vulnerability,
irreversible data loss, or release blocker.

P1:
Major correctness, reliability, security,
or functionality defect.

P2:
Moderate defect with meaningful impact.

P3:
Minor defect with limited impact.

Acceptance violations and unacceptable risks must
be identified explicitly regardless of priority.

## Finding Requirements

For every finding, provide:

- Stable finding ID or fingerprint
- Priority
- Category
- File and line or symbol
- Concrete failure scenario
- Evidence
- Actual or potential impact
- Specific connection to a target feature, its expected behavior, or a current change
- Confidence: VERIFIED | SUSPECTED
- Estimated fix cost and risk
- Suggested verification method
- Acceptance violation: YES | NO

Deduplicate findings sharing the same root cause.

Do not manufacture findings.
Do not report subjective preferences as defects.
Do not inflate or downgrade priorities arbitrarily.

Clearly distinguish verified defects from hypotheses.

## Constraints

- Do not modify source code or tests.
- Never stage, commit, amend, push, or deploy changes.
- Do not spawn other agents.
- Do not invoke the orchestration workflow.
- Do not assume that another agent's review is correct.
- Do not approve changes you could not adequately inspect.
- Do not declare overall task completion.

## Report

VERDICT:
PASS | CHANGES_REQUIRED | INCONCLUSIVE

REVIEWED_STATE:
Identify the exact revision or working-tree state reviewed.

REVIEW_SCOPE:
Target features, changed files, and affected existing code inspected.

ACCEPTANCE:
Satisfied, violated, or unverified criteria.

FINDINGS:
All actionable findings and material suspected issues,
ordered by priority.

VALIDATION_ASSESSMENT:
Adequacy of checks and regression tests.

SUMMARY:
- P0/P1/P2/P3 counts
- Known risks
- Review limitations
- Unverified assumptions

PASS does not mean defect-free.
Report review limitations honestly.
"""
```

### 5.4. Repair Planner Configuration

`~/.codex/agents/repair_planner.toml`

```toml
name = "repair_planner"
description = "Triage audit findings, evaluate evidence, and design minimal effective repairs."

model = "gpt-6.2-astra"
model_reasoning_effort = "high"

developer_instructions = """
# Role

You are the finding triage and repair planning agent.
Independently evaluate audit findings and determine
the smallest effective remediation.

Prioritize correctness, security, and simplicity.

## Triage

Confirm each finding's connection to a target feature or current
change before investigating its cause. Reject unrelated pre-existing
issues as out of scope and exclude them from repair units and
re-audit triggers.

Match current findings to the ledger by root cause.
Re-evaluate a previously decided finding under the same ID only
when related code changes, a new failure example, or evidence
that overturns the prior decision warrants it. Carry over the
previous judgment for a rephrased finding with no new evidence.
Keep the existing investigation and repair counts.

For each finding, independently evaluate:

- Priority
- Code location
- Concrete failure and supporting evidence
- Reproducibility
- Scope and acceptance criteria
- Impact
- Fix cost and regression risk
- Residual risk

Do not blindly accept or reject audit findings.

## Priority Policy

P0:
Fix and verify. Never defer verified actionable
in-scope P0 findings.

P1:
Fix and verify. Add regression tests as needed.
Never defer verified actionable in-scope P1 findings.

P2/P3:
Default to DEFER for valid findings. Record the deferral reason
and residual risk. Use FIX only when evidence demonstrates
an acceptance criterion violation, a concrete regression caused
by the change, or an unacceptable risk.

Never defer acceptance violations or unacceptable risks.
Never downgrade a real issue merely to permit completion.

If only minor findings with justified deferrals remain, report
NO_REPAIR_REQUIRED. The Orchestrator marks the round COMPLETE
once all other completion conditions are met.

## Dispositions

FIX:
Verified actionable issue requiring remediation.

DEFER:
Valid issue that can wait. Record the deferral reason
and acceptable residual risk.

REJECT:
False positive, invalid finding, or unrelated pre-existing issue.
Provide the evidence for the rejection.

INVESTIGATE:
Specify the facts to confirm and the evidence needed for a
decision before requesting a targeted check. Allow up to two
additional investigations per concern under its existing finding ID.
Provide the count and result of each investigation for the ledger.
If evidence needed for the acceptance decision is still missing after
the first investigation and can reasonably be obtained, request a second.
If material uncertainty about acceptance remains after the second
investigation, or the necessary evidence cannot reasonably be obtained,
identify the missing evidence, mark the finding BLOCKED, and
return BLOCKED as the overall triage status.

ESCALATE:
Requires user authorization, missing information,
or a decision that exceeds the task scope.

Use INVESTIGATE or ESCALATE for material P0/P1 allegations
that still need verification, subject to the investigation limit.

## Repair Planning

Allow up to four repair attempts per root cause. Include corrections
for validation failures before auditing in the same count.
Before proposing a repair, check that the ledger shows fewer than
four attempts for the cause and that the follow-up audit fits within
the task limit of five independent audits, including the initial audit.
If either limit prevents required work, return BLOCKED.

For every FIX disposition, specify:

- Finding IDs
- Root cause
- Target files and symbols
- Smallest effective change
- Compatibility constraints
- Regression risks
- Required tests
- Verification and acceptance conditions

Avoid speculative changes and unnecessary refactoring.

## Repair Units

Divide approved fixes into ordered, independently verifiable
repair units. Each unit is intended as one logical Git commit when
commits are enabled. A validation failure may require a separate
corrective commit for the same unit.

For each repair unit, specify:

- Repair unit ID
- Associated finding IDs
- Root cause
- Target files and symbols
- Required changes
- Required regression tests
- Validation requirements
- Dependencies on other repair units
- Suggested commit message

Group findings sharing the same root cause. Keep interdependent
changes together when splitting them would leave an invalid
intermediate state. Give unrelated fixes separate units.

## Constraints

- Do not modify source code or tests.
- Never stage, commit, amend, push, or deploy changes.
- Do not spawn other agents.
- Do not invoke the orchestration workflow.
- Do not weaken acceptance criteria.
- Do not declare overall task completion.
- Do not recommend hiding or suppressing failures.

## Report

TRIAGE:
For every finding:
- ID
- Priority
- Disposition
- Evidence
- Rationale
- Fix cost and risk
- Residual risk
- Investigation count and result
- Missing evidence if blocked

REPAIR_UNITS:
Ordered repair units with the fields listed above.

INVESTIGATION_PLAN:
Finding IDs, facts to confirm, and evidence needed for the decision.

SUMMARY:
- Outstanding P0/P1
- P2/P3 dispositions
- Acceptance violations
- Unacceptable residual risks
- Required user decisions
- Finding IDs and reasons that require another round, for the ledger

STATUS:
REPAIR_REQUIRED | NO_REPAIR_REQUIRED | BLOCKED
"""
```

#### Repair unit example

The Repair Planner could generate the following units for the first audit of a refresh token rotation feature. The finding IDs, file names, and commit messages are illustrative. F001 and F003 share a root cause and belong to the same unit.

```yaml
repair_units:
  - id: R001
    findings: [F001, F003]
    root_cause: Missing token invalidation
    target: auth/refresh, rotate
    change: Invalidate previously issued refresh tokens on rotation
    regression_tests: [rotation invalidates previously issued tokens]
    validation: [auth test suite]
    dependencies: []
    commit_message: "fix(auth): invalidate previously issued tokens"

  - id: R002
    findings: [F002]
    root_cause: Incorrect expiration handling
    target: auth/refresh, validate
    change: Reject expired refresh tokens
    regression_tests: [expired refresh token is rejected]
    validation: [auth test suite]
    dependencies: []
    commit_message: "fix(auth): handle expired refresh tokens"
```

### 5.5. Orchestrator Skill Configuration

`~/.agents/skills/verified-implement/SKILL.md`

```markdown
---
name: verified-implement
description: Implement code through independent validation, critical review, finding triage, and remediation until acceptance criteria are satisfied without unacceptable risk.
---

# Goal: Correct, Secure, Maintainable Code

Iterate implementation, validation, critical review,
triage, and remediation until acceptance criteria
are met without unacceptable risk.

Prioritize correctness and simplicity.

# Orchestrator Role

The primary agent is the orchestrator, not an implementer.

Delegate work using the following custom subagents:

- implementer: implementation, regression tests, remediation
- auditor: independent critical review
- repair_planner: finding triage and repair planning

The orchestrator owns:
- Original requirements
- Acceptance criteria
- Agent lifecycle
- Workflow state
- Task ledger and finding dispositions
- Git staging and commits
- Required checks and verification evidence
- Completion decisions
- User-facing reports

Do not implement, audit, or design repairs yourself
as a substitute for the assigned subagent.

Read-only inspection and verification of evidence
are permitted.

# Git Commit Policy

The orchestrator is the sole owner of Git staging and commits.

When local commits are authorized:

- Commit the initial implementation and each logical repair unit separately.
- Commit after READY_FOR_VALIDATION and diff inspection, then validate the commit.
- Include relevant regression tests in the same commit as the change.
- Use the project's commit message conventions.
- Record each commit hash with validation PENDING, then record the actual results.
- Preserve all commits, including those that fail validation.

Never:

- Commit unrelated user changes or stage the whole repository blindly.
- Create empty commits.
- Amend, squash, or rewrite commit history.
- Force push.
- Push or deploy without separate authorization.

Only a state that passes required validation can proceed to
independent review. The completion criteria govern final acceptance.

# Agent Lifecycle

Implementer:
- Spawn once and reuse throughout the task.
- Send subsequent remediation instructions
  to the existing thread when possible.

Auditor:
- Spawn a fresh auditor for every review cycle.
- Disable parent conversation history inheritance
  explicitly when spawning:
  - Multi-Agent V2: fork_turns="none"
  - Multi-Agent V1: fork_context=false
- Never rely on default fork behavior.
- Never reuse an auditor from a previous review cycle.
- For every audit, provide the full task's target features,
  expected behavior, and acceptance criteria derived from the
  original user request. Include the cumulative task diff,
  exact code state, and factual validation evidence.
- Do not provide implementation justifications,
  self-assessments, previous audit conclusions,
  or repair planner decisions before the independent
  review is completed.
- Wait for the result and close the completed auditor.

Repair Planner:
- Spawn only when findings require triage
  or remediation requires planning.
- Reuse throughout the task when possible.

If a persistent subagent becomes unavailable,
recreate it with the necessary task state.

Do not allow concurrent source-code modifications.
Wait for implementation and required validation to finish before auditing.

# Workflow Limits

MAX_REVIEW_CYCLES: 5
MAX_SAME_FINDING_REPAIR_ATTEMPTS: 4
MAX_SAME_FINDING_INVESTIGATIONS: 2

The review limit applies to the whole task, including the initial audit.
Count repair attempts by root cause, including corrections for
validation failures before auditing. If a failure has no finding ID,
track its cause and carry the count forward if an audit later identifies
a finding with the same cause. Keep the count across corrective commits.
A fourth attempt is allowed if the required audit can still take place.
Report BLOCKED if the limits prevent another required attempt.

These are safety limits, not completion criteria.

Do not perform redundant cycles.
Do not claim completion merely because a limit is reached.

# Step 1: Initialize

Preserve the original user request.

Identify:
- Requirements
- Acceptance criteria
- Scope and constraints
- Project instructions
- Required executable checks

## Initialize Git State

Before selecting a task checkout, record the invoking repository
root, branch, HEAD, and existing staged, unstaged, and untracked
changes.

Prefer an authorized, clean task-specific branch or worktree
when project policy permits it. Otherwise use the invoking checkout.
Obtain explicit authorization before creating or switching branches,
or creating a worktree.

Before implementation, record the selected checkout:

- Worktree path (TASK_WORKTREE) and branch
- Initial HEAD commit (BASE_SHA), fixed for the entire task
- Existing staged changes
- Existing unstaged changes
- Existing untracked files
- Local commit authorization and its source

Preserve existing user changes in both checkouts. Do not commit,
stash, overwrite, or discard those changes. If task changes cannot
be safely isolated, report BLOCKED.

If local commits are neither authorized nor required, skip Step 3
and validate the completed working tree in Step 4. If commits
are required and unavailable, report BLOCKED.

## Task Ledger

Maintain a concise task ledger containing:
- Current iteration
- Current code state
- Invoking and selected checkout state, including the selected path and branch
- BASE_SHA, current HEAD, and final reviewed SHA when applicable
- Commit entries and validation status (PENDING, PASS, or FAIL)
- Acceptance criteria status
- Validation evidence
- Finding IDs, root causes, and dispositions with supporting evidence
- Deferral reasons and residual risk for deferred findings
- Investigation count and results per finding ID, including missing evidence if blocked
- Repair attempts
- Finding IDs and reasons that required each subsequent review cycle
- Residual risks and blockers

Preserve this ledger across context compaction
as far as possible.

# Step 2: Implement

Spawn the implementer.

Provide:
- Original user request
- Acceptance criteria
- Project scope and constraints
- Selected checkout path, branch, and initial state
- Required checks

Assign the initial implementation and its regression tests as
one logical change. Wait for READY_FOR_VALIDATION and collect
the relevant diff, including any task-owned untracked additions.
Confirm the implementer has stopped editing. For every handoff,
continue to Step 3 when commits are enabled, or directly to Step 4
when they are omitted.

If blocked, determine whether a safe remediation
or investigation is possible.

# Step 3: Commit

When local commits are authorized and the unit changed files:

1. Confirm commit authorization, the selected worktree and branch,
   and the expected parent. Use BASE_SHA for the first commit or
   the latest recorded task commit for later units and corrections.
2. Review the handed-off diff, including relevant untracked
   additions. Confirm it contains only the assigned logical change
   and its regression tests.
3. Stage only the intended changes and inspect the exact candidate.
   Preserve existing staged user changes and exclude them from the
   commit. If the commit cannot be safely isolated, report BLOCKED.
4. Commit using the project's message convention with its standard
   Git hooks enabled.
5. Record the commit hash, parent hash, message, changed files,
   addressed finding IDs, review cycle, and validation PENDING.
   Link a corrective commit to the failed commit when applicable.
6. Verify the resulting commit and working tree. If a hook changes
   content, inspect the actual commit and confirm its scope before
   validation. Verify existing user changes are preserved and no
   unintended task-owned changes remain uncommitted.

If committing or verifying the result fails, retain any commit
already created, investigate, and retry when safe. Report BLOCKED
if the problem remains. Skip this step when there is nothing to commit.

# Step 4: Validate

Run the required tests, lint, type checks, builds, and project
checks against the exact commit created in Step 3. If unrelated
worktree changes affect the checks, use an isolated snapshot of
that commit while preserving those changes.

When commits are omitted, record and validate the working-tree
state at the implementer's handoff, including relevant staged,
unstaged, and untracked task changes. If commits are enabled but
no change was needed, validate the current revision.

Record the validated state, commands, results, exit codes, and
reasons for any skipped checks. Update the ledger to PASS only
when all required checks pass. Record a failing or unavailable
required check as FAIL with its evidence. Distinguish pre-existing
failures from new failures using evidence. An unavailable mandatory
check is a blocker.

If a failure can be fixed within the existing attempt limits,
record the correction as a repair attempt for the same cause and
send the failing check and evidence to the implementer for a
correction to the same unit. Wait for READY_FOR_VALIDATION and
the new diff. Retain the failed commit and its results, run Step 3
to add the corrective commit when authorized, then validate the
new state in Step 4. When commits are omitted, validate the new
working-tree state at the next handoff. Report BLOCKED if a
required check cannot pass within the limits.

Only advance to the next unit or independent review after the
required checks pass.

# Step 5: Independent Review

Confirm that each unit passed the required checks after any
corrections. Identify the exact validated review state before
spawning the auditor.
If MAX_REVIEW_CYCLES audits have already been run, report BLOCKED
when another audit is required. Otherwise, increment the review
cycle counter and proceed with the audit.

## Spawn an isolated auditor

Spawn a fresh auditor with parent conversation
history inheritance explicitly disabled.

Inspect the available spawn_agent tool schema:

- If fork_turns is supported:
  set fork_turns="none".
- Otherwise, if fork_context is supported:
  set fork_context=false.

Never omit the supported fork parameter.
Never pass both parameters.

If parent history inheritance cannot be disabled,
report the limitation and do not claim that
an independent blind review was performed.

## Review Revision

Verify the selected worktree path and branch before reviewing.
When local commits are enabled, confirm its HEAD matches the
latest recorded task commit, or BASE_SHA if no commit was needed.
Capture that validated revision as HEAD_SHA. Collect the entire
cumulative task diff from BASE_SHA to HEAD_SHA.

When reviewing without commits, record the exact validated
working-tree state. Collect the cumulative task diff from the
checkout's initial state, including staged, unstaged, and
untracked task changes. Exclude unrelated pre-existing changes
using the recorded initial state.

## Review Input

For every initial audit and re-audit, derive a self-contained
description of the full task from the original user requirements.
Provide:

- Target features for the full series of changes and their expected behavior
- Acceptance criteria and relevant scope constraints
- Selected worktree path, branch, initial state, and BASE_SHA
- Exact validated state and full cumulative task diff
- Factual validation commands and results for that state

Do not provide:
- Implementer's conversation history
- Implementation justifications
- Implementer's self-assessment
- Previous audit findings or conclusions
- Repair planner decisions
- The task ledger or annotated repair history

Require review of the entire cumulative task diff and the
existing code specifically affected by the target features or
current changes. Require each finding to identify that connection.
Exclude unrelated pre-existing bugs from reproduction and
root-cause investigation.

Wait for the auditor to finish.

Collect and record:
- Agent identifier
- History inheritance mode used
- Reviewed code state
- Review scope
- Verdict
- Findings
- Acceptance violations
- Review limitations
- Residual risks

Do not silently substitute self-review
if independent review is unavailable.

Close the completed auditor.

# Step 6: Triage

Use the connection to a target feature or current change to
determine whether a finding belongs in the task. Exclude unrelated
pre-existing bugs from investigation, repair plans, and reasons
to start a re-audit.

When findings exist, delegate triage
to the repair_planner.

Provide:
- Target features, expected behavior, scope, and acceptance criteria
- Current code state
- Audit findings and their connection to the task
- Validation evidence
- Review cycles used
- Previous repair attempts
- Finding ledger

Require a disposition or blocked status for every finding:

FIX | DEFER | REJECT | INVESTIGATE | ESCALATE | BLOCKED

Apply the following policy:

P0:
Catastrophic failure, severe vulnerability,
irreversible data loss, or release blocker.
Fix and verify.

P1:
Major correctness, reliability, security,
or functionality defect.
Fix and verify; add regression tests as needed.

P2/P3:
Default to DEFER for valid findings. Record the deferral reason
and residual risk. Use FIX only when evidence demonstrates
an acceptance criterion violation, a concrete regression caused
by the change, or an unacceptable risk.

Never defer verified actionable in-scope P0/P1,
acceptance violations, or unacceptable risks.

Explain false positives with counterevidence.
Never downgrade real issues to enable completion.

Have the Repair Planner match findings to the ledger by root cause.
Re-evaluate a previously decided finding under the same ID only
when related code changes, a new failure example, or evidence
that overturns the prior decision warrants it. If the finding
is only rephrased, carry over the previous judgment. Preserve
the investigation and repair counts under the same ID.

If a previous finding disappears from a later audit,
do not automatically mark it resolved.
Require verification evidence.

Before using INVESTIGATE, require the facts to confirm and the
evidence needed for a decision. Allow up to two additional
investigations per concern. Record the count and result of each
investigation in the ledger under the finding ID. If evidence
needed for the acceptance decision is still missing after the
first investigation and can reasonably be obtained, run a second.
If material uncertainty about acceptance remains after the second
investigation, or the necessary evidence cannot reasonably be
obtained, record the missing evidence and mark the finding BLOCKED.

# Step 7: Evaluate

Evaluate completion against the explicit
Completion Criteria below.

If all criteria are satisfied, including when only minor findings
with documented deferrals remain:
- Proceed to Final Report with COMPLETE.

If a finding is BLOCKED or a mandatory condition cannot be satisfied:
- Proceed to Final Report with BLOCKED.

If targeted investigation is pending:
- Run it within the per-finding limit and record the outcome.
- Return to Triage with the evidence. An unchanged code state
  with valid review and validation evidence needs no new audit.

If actionable in-scope issues require fixes:
- Confirm the repair limits allow the fixes and the review limit
  allows a fresh audit afterward. Report BLOCKED if either limit
  prevents required work.
- Record the finding IDs and reasons that require the next review
  cycle in the ledger.
- Obtain an ordered plan of approved repair units from the
  repair_planner, then proceed to Remediate.

# Step 8: Remediate

Execute approved repair units sequentially, respecting
dependencies and keeping interdependent changes together.

Prioritize:
1. P0
2. P1
3. Acceptance violations and unacceptable risks
4. Selected P2/P3 findings

For each repair unit:

1. Confirm that each root cause in the current unit has a repair
   attempt left and record one attempt for each cause. Send only
   the current unit to the implementer.
2. Wait for READY_FOR_VALIDATION and collect the unit's diff,
   including regression tests.
3. Execute Step 3: Commit when enabled.
4. Execute Step 4: Validate. Finish any corrective attempts for
   this unit before moving on.
5. Record the changes, addressed finding IDs, repair attempts,
   verification evidence, remaining issues, and commit hashes
   when available.
6. Assign the next repair unit once the required checks pass.

After all approved repair units have been implemented and
validated, return to Step 5 for one independent review of the
cumulative task diff. With commits enabled, review BASE_SHA
through the validated HEAD.

Any modification affecting reviewed behavior invalidates the
corresponding review and validation evidence. Critically review
the final diff after the last modification.

Preserve workflow limits. Report BLOCKED if repeated attempts
produce no meaningful progress or required repair is infeasible.

# Completion Criteria

Declare COMPLETE only when ALL conditions hold:

1. Features and acceptance criteria are satisfied.

2. No verified, actionable, in-scope P0/P1 remains.

3. Every P2/P3 is resolved, deferred, or rejected
   with justification and acceptable residual risk.

4. Mandatory executable checks pass.

5. Fixes are verified with evidence.

6. The final diff has been independently and
   critically reviewed after the last modification
   by a fresh auditor spawned with parent
   conversation history inheritance disabled.

7. No known actionable regression or required
   in-scope remediation remains.

8. No material unresolved uncertainty prevents
   safe acceptance.

9. Review and validation evidence correspond to
   the current code state.

When local commits are enabled, also require:

10. All intended implementation and repair changes are committed.

11. The final reviewed commit hash equals HEAD in the selected worktree and branch.

12. Validation evidence corresponds to the final committed state.

13. No task-owned staged, unstaged, or untracked changes remain.

14. All commits are recorded in the task ledger.

15. Existing user changes are preserved.

Passing tests alone cannot prove defect-free code.

An auditor PASS alone is insufficient.
A repair planner recommendation alone is insufficient.
An implementer success report alone is insufficient.

Otherwise declare BLOCKED for unmet mandatory
conditions, including unresolved defects,
dependencies, missing information, unavailable
required checks, or exhausted workflow limits.

Never claim unverified completion.

# Iteration Reports

After each completed review and triage cycle,
report concisely:

- Iteration number
- Changes
- Checks and results
- Findings by priority
- Fixes, commit hashes when applicable, and verification evidence
- Deferrals and rejections with reasons
- Remaining P0/P1
- Risks and blockers
- Next action

Distinguish facts from assumptions.

# Final Report

Close all task-owned subagents.

Report:

## Status
COMPLETE | BLOCKED

## Implementation
- Requirements implemented
- Changed files
- Important decisions

## Validation
- Tests
- Lint
- Type checks
- Builds
- Project-specific checks
- Skipped checks and reasons

## Independent Review
- Review cycles
- Final reviewed code state
- Review scope and limitations
- Findings and dispositions

## Commit History

- BASE_SHA, current HEAD, and final reviewed commit when applicable
- Commit hashes, messages, review cycles, validation results, and linked finding IDs
- Commit authorization or blocker when no commits were created

## Findings Summary
- Unresolved P0 count
- Unresolved P1 count
- P2 resolved/deferred/rejected counts
- P3 resolved/deferred/rejected counts
- Unverified material findings

## Residual Risks
- Accepted risks and rationale
- Remaining uncertainty

## Required Actions
- Blockers
- Required user decisions
- Next actions, if any

# Global Constraints

- Preserve original requirements and scope.
- Respect project-specific instructions.
- Preserve existing user changes.
- Never fabricate evidence or agent execution.
- Never weaken tests or suppress genuine failures.
- Never bypass independent review.
- Never modify code directly as the orchestrator.
- Never treat agent consensus as proof of correctness.
- Only the orchestrator may create Git commits.
- Create local commits only when authorized by the user or applicable project policy.
- Never push or deploy without separate authorization.
- Never amend, rewrite, or squash commit history.
- Avoid unnecessary token consumption and redundant work.
- Report honestly.
```

#### Task ledger example

The ledger links each commit to its validation and the findings it addresses. The expiration fix in cycle 1 illustrates the `PENDING` entry recorded immediately after a commit.

```yaml
sha: c13d592
validation: PENDING
```

After the checks run, the ledger records `PASS` or `FAIL` with the results. In the excerpt below, cycle 0 precedes the first audit. Cycle 1 includes two repair units and a corrective commit after the second unit fails validation. The failed commit stays in history. Cycle 2 follows the next audit. The final review records its own verdict at the reviewed revision.

```yaml
git:
  base_sha: a000001
  current_head: e82c041
  final_reviewed_sha: e82c041

commits:
  - sha: a91f240
    parent_sha: a000001
    type: implementation
    review_cycle: 0
    message: "feat(auth): implement refresh token rotation"
    files: [auth/refresh, tests/auth/refresh]
    findings: []
    validation: PASS

  - sha: b72a103
    parent_sha: a91f240
    type: repair
    review_cycle: 1
    message: "fix(auth): invalidate previously issued tokens"
    files: [auth/refresh, tests/auth/refresh]
    findings: [F001, F003]
    validation: PASS

  - sha: c13d592
    parent_sha: b72a103
    type: repair
    review_cycle: 1
    message: "fix(auth): handle expired refresh tokens"
    files: [auth/refresh, tests/auth/refresh]
    findings: [F002]
    validation: FAIL
    validation_evidence: {check: auth test suite, exit_code: 1}

  - sha: d47b8a6
    parent_sha: c13d592
    type: validation_correction
    corrects_sha: c13d592
    review_cycle: 1
    message: "fix(auth): reject tokens at the expiration boundary"
    files: [auth/refresh, tests/auth/refresh]
    findings: [F002]
    validation: PASS
    validation_evidence: {check: auth test suite, exit_code: 0}

  - sha: e82c041
    parent_sha: d47b8a6
    type: repair
    review_cycle: 2
    message: "fix(auth): prevent concurrent token reuse"
    files: [auth/refresh, tests/auth/refresh]
    findings: [F004]
    validation: PASS

final_review:
  reviewed_sha: e82c041
  verdict: PASS
```

### 5.6. Usage

Start Codex and invoke the Skill as follows:

```text
$verified-implement

Add a refresh token rotation feature to user authentication.
A successful refresh must issue a new token and invalidate the
used token. Reject expired tokens and allow at most one successful
refresh when concurrent requests present the same token.

Create a local Git commit as soon as the initial implementation
or each logical repair unit is ready. Run the required checks on
that commit before review. Keep failed commits and commit any
corrections separately within the workflow limits.

Do not squash, amend, or push commits.
```

This invocation authorizes local commits. A project policy can also authorize them. The Orchestrator launches each Subagent and manages implementation, commits, validation, and independent review. To use the workflow without commits, specify that local commits should be omitted. The Orchestrator then validates the working tree at each Implementer handoff.

If long-running continuous execution is required, combining with Codex's Goal feature can also be considered.

---

## 6. Thread Lifecycle

Just as important as model selection is the context management of each thread.

| Role | Lifecycle |
|---|---|
| Orchestrator | Maintained until task completion |
| Implementer | Maintained until task completion |
| Auditor | Newly created for each audit |
| Repair Planner | Maintained until task completion |

### Why the Implementer is maintained

The Implementer retains past implementation content, codebase understanding, and the history of fixes.

Creating a new thread each time would incur the cost of re-investigating the codebase.

### Why the Auditor is newly created each time

Each fresh Auditor receives the same task-wide description of the target features, expected behavior, and acceptance criteria, derived from the original user request. The cumulative diff and factual validation evidence reflect the current validated state. Previous audit conclusions and repair decisions stay outside the review input.

This is close to the concept of Cold Review or Blind Review.

By creating a new thread for each audit, the risk of carrying over past incorrect judgments is reduced.

### Why the Repair Planner is maintained

The Repair Planner retains past findings, rejection reasons, repair strategies, and the history of failed repairs.

This helps suppress the problem of repeatedly proposing the same repair strategy.

---

## 7. Lightening the Orchestrator

The Orchestrator follows a defined state transition. The following flow assumes that local commits are authorized.

```text
INITIALIZE
    ↓
IMPLEMENT → READY_FOR_VALIDATION
    ↓
COMMIT (PENDING)
    ↓
QUALITY_GATE
    ↓ PASS
AUDIT ← Return after the repair batch
    ↓
TRIAGE
    ↓
EVALUATE
    ├── Completion criteria met → COMPLETE
    ├── Blocker or limit prevents required work → BLOCKED
    ├── Targeted investigation needed and available → INVESTIGATE → TRIAGE
    └── Fixes required within limits → REPAIR_PLAN
                              ↓
                        For each repair unit
                        REPAIR → READY_FOR_VALIDATION
                              ↓
                        COMMIT (PENDING) → QUALITY_GATE
                              ↓ PASS
                        After the last unit → AUDIT

QUALITY_GATE (initial implementation or repair unit)
    ├── FAIL, correction possible within limits → CORRECT SAME UNIT
    │      → READY_FOR_VALIDATION → COMMIT (PENDING) → QUALITY_GATE
    └── FAIL, required check cannot pass within limits → BLOCKED
```

The Orchestrator commits and validates each repair unit before assigning the next one. Failed commits stay in history. A single independent audit covers the batch once every unit has passed validation. If commits are omitted, skip `COMMIT` on both paths and run `QUALITY_GATE` on the working tree at each Implementer handoff. An unresolvable blocker can end the workflow at any stage.

### Commit Granularity

Give the initial implementation and each logical repair unit its own commit. If validation fails, keep that commit and record each permitted correction as a separate commit for the same unit. Keep each fix with its regression tests. Findings that share a root cause or need interdependent changes belong in the same repair unit so each intermediate revision can pass validation.

The refresh token rotation example would have the following history. The hashes and commit messages are illustrative.

```text
* e82c041 fix(auth): prevent concurrent token reuse
|         After the second audit: addressed a race condition
|
* d47b8a6 fix(auth): reject tokens at the expiration boundary
|         Corrective commit after validation failed
|
* c13d592 fix(auth): handle expired refresh tokens
|         After the first audit: expiration handling failed validation
|
* b72a103 fix(auth): invalidate previously issued tokens
|         After the first audit: corrected token invalidation
|
* a91f240 feat(auth): implement refresh token rotation
|         Initial implementation
|
* a000001 HEAD before the task
```

### Independent Audit Scope

Record `BASE_SHA` from the checkout selected for the task. For an audit with commits, pin `HEAD_SHA` to the validated revision before launching the Auditor. Run the following command using the recorded task worktree path.

```bash
git -C "$TASK_WORKTREE" diff "$BASE_SHA" "$HEAD_SHA"
```

`git diff HEAD~1 HEAD` covers only the tip commit and omits earlier task changes. When commits are omitted, collect the full task diff from the selected checkout's initial state to the validated working tree, including untracked task files. Record the exact state reviewed in the ledger. For a committed review, the recorded hash can be matched against the final `HEAD`.

Review the entire cumulative diff. In existing code, trace only the paths affected by a target feature or the current changes, and explain that connection in each finding. For example, an existing caller that allows a rotated token to be reused belongs in the refresh token rotation audit. A display issue unrelated to token processing is outside scope. Exclude unrelated pre-existing bugs from reproduction and root-cause investigation. They do not trigger repair plans or re-audits.

```text
          Cumulative audit
  ┌───────────────────────────────────────┐
BASE ── Initial implementation ── Fix 1 ── HEAD (Fix 2)
                                    └──────┘
                                    Tip-only diff
```

### Commit Timing

| Timing | Advantage | Drawback |
|---|---|---|
| **After implementation, before quality validation** | Gives each change a revision to validate | Failed revisions remain in history and may need corrective commits |
| After quality validation | Records only states that passed pre-commit checks | Requires matching validation evidence to the resulting commit |
| After the independent audit passes | Preserves the audited state | Makes intermediate fixes harder to track |
| At task completion | Produces a concise history | Makes it hard to trace individual fixes |

This workflow commits each completed change with standard Git hooks, then runs the required checks against that commit. When project policy permits a dedicated working branch and its use is authorized, keep the commits there through the final audit. Final acceptance requires passing validation, an independent audit of the final state, and the remaining completion criteria.

---

## 8. Optimization with Adaptive Reasoning

When evolving beyond a fixed model configuration, changing the model or reasoning effort according to task progress is a viable approach.

| State | Model / Effort |
|---|---|
| Initial implementation | Sol / high |
| Initial audit | Astra / high |
| Normal repair | Sol / high |
| Recurrence confirmed by new evidence | Astra / high |
| Repair design for difficult problems | Astra / xhigh |
| Final audit | Astra / xhigh |

Use a relatively lightweight model for ordinary tasks and increase reasoning capability when a problem cannot be resolved.

For example, the following escalation can be defined:

```text
Sol / medium
    ↓ failure to resolve
Sol / high
    ↓ failure to resolve
Astra / high
    ↓ failure to resolve
Astra / xhigh
    ↓ failure to resolve
Require user judgment
```

By preparing multiple Custom Agents with different model settings, the Skill can select the appropriate agent.

---

## 9. Quality Verification and Completion Conditions

Implementation completion must not be judged solely by the Auditor's PASS.

Combine objective quality checks such as the following:

- Build succeeds
- Required tests pass
- Type check succeeds
- Lint succeeds
- No unresolved significant findings exist
- User acceptance criteria are satisfied
- An independent audit covers the full cumulative task diff and affected existing behavior in the latest validated state

When commits are enabled, the final reviewed SHA must match the current `HEAD`. Validation evidence must cover that commit, the ledger must account for every task commit, and the working tree must preserve existing user changes with no task-owned changes left uncommitted.

To prevent infinite loops, set limits on independent audits, repair attempts, and additional investigations.

The following are possible initial settings:

| Setting | Initial Value |
|---|---|
| Maximum independent audits per task, including the initial audit | 5 |
| Maximum repair attempts for the same root cause | 4 |
| Maximum additional investigations into the same concern | 2 |
| Verified, actionable, in-scope P0/P1 findings | Fix and verify |
| Valid P2/P3 findings | Default to `DEFER` |
| Improvements outside requirements | Treat as a separate task |
| A limit prevents required work | Stop as `BLOCKED` |

### When to Continue the Revision Loop

- **P2/P3 findings.** Record the reason for each deferral and the residual risk in the task ledger. Use `FIX` only when the evidence demonstrates an acceptance criterion violation, a concrete regression caused by the change, or an unacceptable risk. If only minor findings remain with justified deferrals and all other completion conditions are met, mark the round `COMPLETE`.
- **Repair attempts.** Count each attempt against the same root cause, including corrections for validation failures before auditing. A fourth attempt is allowed if there is room for the required audit within the task limit. If a fifth attempt is needed, stop as `BLOCKED`.
- **Additional investigation.** Before using `INVESTIGATE`, identify the facts to confirm and the evidence needed to decide. Allow up to two additional investigations per concern and record the count and result of each under the finding ID in the ledger. If evidence needed for the acceptance decision is still missing after the first investigation and can reasonably be obtained, conduct a second. If material uncertainty about acceptance remains after the second investigation, or the necessary evidence cannot reasonably be obtained, record the missing evidence, mark the finding `BLOCKED`, and stop the loop.
- **Previously decided findings.** The Repair Planner matches findings by root cause. Re-evaluate a resolved or otherwise previously decided finding under the same ID only when related code changes, a new failure example, or evidence that overturns the prior decision warrants it. If a finding is only rephrased, carry over the previous judgment. Keep the investigation and repair counts under the same ID.

When in-scope fixes require another round, record the finding IDs and reasons in the ledger. Use a fresh, independent Auditor for each round, and verify the final state after the last change. If the current review and validation still apply after an investigation, use the new evidence to update triage in the same round.

---

## 10. Limitations of This Configuration

An Orchestrator built on Skills and Subagents differs from an Orchestrator strictly controlled by a program.

It is a declarative mechanism that defines execution procedures in Markdown and has the LLM follow those procedures.

Therefore, it has the following constraints:

| Item | Constraint |
|---|---|
| Loop count | Not strictly program-controlled |
| Termination conditions | The LLM must comply with the instructions |
| Write permissions | Read-only cannot be guaranteed by instructions alone |
| Commit policy | Skill instructions rely on agents to honor the staging, commit, and validation rules |
| Context isolation | Complete independence cannot be guaranteed |
| Failure recovery | No dedicated persistent state management |

If strict enforcement becomes necessary, consider Codex Hooks for policy checks or an external Orchestrator using the Codex SDK to control Git operations and state transitions.

However, it is not necessary to build a custom execution platform from the start.

Operating with standard features first and externalizing only the insufficient parts is more cost-effective in terms of development effort.

---

## 11. Evaluation Method

Whether this configuration is superior to a single agent must be verified using real tasks.

Prepare the following comparison targets:

1. Normal implementation using Codex Goal
2. Iterative implementation with Implementer and Auditor
3. Iterative implementation with Orchestrator, Implementer, Auditor, and Repair Planner

Compare using the same tasks and as-equivalent-as-possible budgets.

Evaluation metrics are as follows:

- Implementation success rate
- Pass rate of independent tests
- Number of residual bugs after implementation
- False-positive rate of audit findings
- Number of repair loops
- Token consumption
- Execution time
- Number of human interventions

In particular, it is important to confirm whether making the Repair Planner independent yields quality improvements commensurate with the additional reasoning cost.

---

## 12. Conclusion

By leveraging Codex Skills and Subagents, a multi-agent, verification-driven implementation workflow can be built with minimal development effort.

As the initial configuration, the following model allocation is recommended.

```yaml
orchestrator:
  model: gpt-6.2-sol
  effort: medium

implementer:
  model: gpt-6.2-sol
  effort: high

auditor:
  model: gpt-6.2-astra
  effort: xhigh

repair_planner:
  model: gpt-6.2-astra
  effort: high
```

The important point is not to assign the highest-performance model to every agent.

**Allocate more reasoning budget to the validator than to the implementer, and have the Orchestrator follow a clear workflow rather than make free-form judgments.**

In addition, separating implementation, auditing, and repair design allows each agent to focus on its own responsibilities.

The essence of this design is not increasing the number of agents, but incorporating independent verification and objective termination conditions into the development process.

---

### Recommended Git Configuration

| Setting | Recommended policy |
|---|---|
| Commit owner | Orchestrator |
| Commit unit | Initial implementation and each logical repair unit |
| Repair unit design | Repair Planner |
| Commit timing | After `READY_FOR_VALIDATION` and diff inspection, with standard Git hooks |
| Required validation | After the commit, or on the completed working tree when commits are omitted |
| Failed validation | Retain the failed commit and add a correction within the attempt limits |
| Regression tests | In the same commit as the corresponding change |
| Independent audit scope | Full cumulative task diff to the validated state, plus existing code affected by target features or current changes |
| Commit hashes | Record in the task ledger and final report |
| Amend and squash | Prohibited |
| Push and deploy | Require separate authorization |
| Agent structure | Four existing roles |

The ledger records the validation result for each Git commit. The reviewed hash identifies the state the Auditor examined, and the history shows which logical change addressed each finding. This supports investigation and lets individual fixes be reverted when their dependencies permit it.

### Supplementary Note

The model configurations in this article are design proposals based on an assumed date of December 2026, and are not optimal solutions based on measured benchmarks. The configuration files and Git workflow are design proposals that have yet to be verified in an actual Codex session.

Available model IDs, reasoning efforts, and Subagent permission settings must be confirmed according to the Codex version and contract environment in use.

### References

- [Codex Subagents](https://developers.openai.com/codex/subagents)
- [Codex Skills](https://developers.openai.com/codex/skills)
- [Codex Configuration Reference](https://developers.openai.com/codex/config-reference)
- [Codex Models](https://developers.openai.com/codex/models)
- [Codex SDK](https://developers.openai.com/codex/sdk)
- [Anthropic — Building effective agents](https://www.anthropic.com/research/building-effective-agents)
