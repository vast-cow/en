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

1. The Orchestrator records the Git state and commit authorization, pins the starting `BASE_SHA`, and identifies the project's intermediate, final, and per-commit checks.
2. The Implementer completes one logical change with its regression tests, stops editing, and returns `READY_FOR_VALIDATION` with the diff and impact evidence.
3. The Orchestrator inspects the diff, runs required pre-commit checks, and commits with normal hooks when authorized. It records `PENDING`, recalculates impact, and runs the selected intermediate checks on that commit or on the handoff working tree when commits are omitted. It runs full checks when narrowing is unsafe or the project requires them. A fixable failure goes back to the Implementer within the attempt limits, with the failed evidence retained.
4. After the intermediate pass, a fresh Auditor without parent history receives the original requirements, cumulative diff from `BASE_SHA`, verification scope and rationale, results, and checks left unrun. It reviews the affected behavior and reports verification gaps and any need for full intermediate checks.
5. The Repair Planner triages findings and verification gaps. The Orchestrator applies any required escalation to full verification and gets an ordered repair plan for mandatory fixes. It repeats impact analysis and intermediate verification for each approved unit, then sends the cumulative diff to a fresh Auditor once the batch passes.
6. When a completion candidate remains, the Orchestrator pins the definitive artifact commit and runs all project-required final checks. It uses a valid independent audit of that SHA or obtains one within the audit limit. It marks `COMPLETE` only when all criteria hold and the final audit, final full pass, and artifact `HEAD` match. A failed final run or changed artifact requires new evidence through the repair or re-verification path. An unresolvable blocker or exhausted limit leads to `BLOCKED`.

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
- Selecting intermediate verification and confirming final full verification
- Checking the intended diff, respecting pre-commit checks, and committing when authorized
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
- Test validity, the check selection rationale, and gaps in coverage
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

The orchestrator owns intermediate and final verification and any
required pre-commit checks. Report changed files and symbols, callers,
dependencies, shared paths, suggested checks, and selection evidence.
For bug fixes, capture the failure before the fix and the passing
result after it whenever possible. Report preliminary commands,
target states, exit codes, and known gaps.
Never hide failures through test deletion, weaker assertions,
suppression, or retries without a documented basis.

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
- Impact evidence and suggested checks
- Preliminary checks, target states, exit codes, and known gaps or failures
- Before-and-after evidence for fixes or the reason it could not be obtained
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
- The verification selection rationale, including indirect impact and
  uncovered exceptional paths, boundary values, and races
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
Identify the assessed execution scope and target state. Explain whether
the selection rationale and results cover the change and its dependents.
List material gaps and checks left unrun. State whether intermediate
verification must switch to full and why. Report any new evidence that
would invalidate the review.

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

Triage verification gaps under the same priority and disposition
policy. Evaluate the audit's assessment of check selection and request
full intermediate verification when narrower evidence cannot support
the decision. Provide the rationale and any missing evidence.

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
NO_REPAIR_REQUIRED. The Orchestrator evaluates the candidate and
requires final full verification on the definitive commit.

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
for intermediate or final verification failures in the same count.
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
- Intermediate verification requirements, impact, and full-scope triggers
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
- Do not recommend hiding failures by deleting tests, weakening
  assertions, suppressing evidence, or retrying without a documented basis.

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
- Verification gaps, full verification requests, and rationale
- Required user decisions
- Finding IDs and reasons that require another round, for the ledger

STATUS:
REPAIR_REQUIRED | NO_REPAIR_REQUIRED | BLOCKED
"""
```

#### Repair unit example

The Repair Planner could generate the following units for the first audit of a refresh token rotation feature. The finding IDs, file names, and commit messages are illustrative. F001 and F003 share a root cause and belong to the same unit. The listed tests inform scope selection. The Orchestrator recalculates impact for each unit.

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
description: Use only when the user explicitly requests verified-implement in the current request. Implement code through independent validation, critical review, finding triage, and remediation until acceptance criteria are satisfied without unacceptable risk.
---

# Invocation

Run this workflow only when the user invokes $verified-implement
or explicitly asks to use verified-implement in the current request.
A matching task description, a previous invocation, or a standing
project instruction alone does not activate this skill.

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
- After READY_FOR_VALIDATION, inspect the diff and run any project-required
  pre-commit checks. Commit with normal hooks, then verify the commit in Step 4.
- Include relevant regression tests in the same commit as the change.
- Use the project's commit message conventions.
- Record each commit hash with intermediate verification PENDING, then record
  the execution scope and results.
- Preserve all commits, including those that fail validation.

Never:

- Commit unrelated user changes or stage the whole repository blindly.
- Create empty commits.
- Amend, squash, or rewrite commit history.
- Force push.
- Push or deploy without separate authorization.

Independent review requires an intermediate pass. Completion
requires independent review and final full verification of the
same definitive commit.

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
  exact code state, and verification scope, selection rationale,
  results, and checks left unrun.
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
Wait for editing to stop and intermediate verification to pass
before auditing. Step 9 governs overlap with final full verification.

## Waiting for Agents and Checks

While a subagent works, first advance any work that is independent of
its result and does not interfere with the audit target or verification
results. Collect results as completion notifications arrive.

When a required result is still pending and there is no independent work to
advance, use the dedicated subagent wait tool available in the current
Codex session. Normally wait 300–600 seconds per call, using the tool's
documented timeout unit and allowed range. If the maximum is below
300 seconds, use that maximum. Avoid short polling intervals when a
completion notification can end the wait early.

- On completion, collect the subagent's result and record the outcome
  in the ledger.
- If the wait times out, treat the result as pending. If the subagent is
  still working and its result is required, repeat the long wait when
  there is no independent work to advance.
- On abnormal exit, record the cause if known and any missing results.
  Follow the existing recovery procedure for the affected agent.
- If the user interrupts, review the new instructions before
  deciding whether to resume.

If the dedicated tool is unavailable, rely on completion notifications
or wait on the existing session. If neither is available, check at
intervals suited to the expected duration. Skip redundant status checks,
reasoning, routine progress updates, and duplicate wait calls while
the state is unchanged.

For verification commands, wait on the existing process session and
collect the exit code, output, and failure evidence, including command
timeouts.
Record the outcome in the ledger. Follow the independent review and
verification requirements in Steps 4, 5, and 9.

# Workflow Limits

MAX_REVIEW_CYCLES: 5
MAX_SAME_FINDING_REPAIR_ATTEMPTS: 4
MAX_SAME_FINDING_INVESTIGATIONS: 2

The review limit applies to the whole task, including initial,
repeat, and newly required final audits.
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

## Discover Verification Methods

Read AGENTS.md, developer documentation, CI workflows, test and
build configuration, and the actual command definitions. Inventory
the project's intermediate and final checks and the checks
required for every commit, including pre-commit checks and hooks.
Identify project-supported impact analysis and selectors, their
coverage, and the full verification commands and prerequisites.
Use only defined commands. Step 4 selects the scope for each unit.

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

If local commits are omitted under the user and project policy,
skip Step 3 and verify the working tree in Step 4. If commits are
required and unavailable, report BLOCKED. Step 9 still requires a
definitive commit that represents the final artifact.

## Task Ledger

Maintain a concise task ledger containing:
- Current iteration
- Current code state
- Invoking and selected checkout state, including the selected path and branch
- BASE_SHA, current HEAD, final reviewed SHA, and final verification SHA
- Commit entries and links to verification executions
- Acceptance criteria status
- Verification executions with stage (intermediate or final), execution
  scope (partial or full), and status (PENDING, PASS, or FAIL)
- Per execution: target SHA or exact working-tree state, impact baseline
  SHA or snapshot, changed and affected scope, selection rationale,
  commands and exit codes, available counts and durations, checks left
  unrun and reasons, and any switch to full verification and its reason
- Audit scope assessments linked to the reviewed state and executions
- Finding IDs, root causes, and dispositions with supporting evidence
- Deferral reasons and residual risk for deferred findings
- Investigation count and results per finding ID, including missing evidence if blocked
- Repair attempts
- Finding IDs and reasons that required each subsequent review cycle
- Residual risks and blockers

Preserve this ledger across context compaction
as far as possible. Keep superseded results at their original
revision. A historical PASS without a stage cannot satisfy
the final verification requirement.

# Step 2: Implement

Spawn the implementer.

Provide:
- Original user request
- Acceptance criteria
- Project scope and constraints
- Selected checkout path, branch, and initial state
- Discovered checks and any mandatory pre-commit checks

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
4. Run project-required pre-commit checks on the intended candidate,
   record their results against that snapshot, and resolve failures
   before committing. Use Step 4's scope rules if the project requires
   scope selection before committing. Commit with the project's message
   convention and standard Git hooks enabled.
5. Record the commit hash, parent hash, message, changed files,
   addressed finding IDs, review cycle, and intermediate verification
   PENDING.
   Link a corrective commit to the failed commit when applicable.
6. Verify the resulting commit and working tree. If a hook changes
   content, inspect the actual commit and confirm its scope before
   validation. Verify existing user changes are preserved and no
   unintended task-owned changes remain uncommitted.

If committing or verifying the result fails, retain any commit
already created, investigate, and retry when safe. Report BLOCKED
if the problem remains. Skip this step when there is nothing to commit.

# Step 4: Intermediate Verification

## Select Scope for Each Unit

Recalculate the impact of the initial implementation, each approved
repair unit, and each correction. Compare the candidate with its
recorded impact baseline, normally its parent commit or the
pre-unit working-tree snapshot. Keep BASE_SHA fixed for cumulative
review. Include earlier changes when assessing interactions and any
gaps carried forward.

Use the project's supported impact analysis first. Check that its
recommendation covers the actual diff and indirect dependencies.
When there is no project mechanism, inspect changed files and
symbols, callers, dependents, integrations, and the existing tests.
Use reliable impact evidence when narrowing checks for shared files.
Check ripple effects for changes to authentication, persistence,
communication, shared state, dependencies, and build or test
infrastructure.

Select relevant type checks, static analysis, new or modified tests,
affected regression tests, and provided smoke tests. If tests are
function-specific, include the changed functions and their affected
dependents. Always include checks mandated for each unit or commit
at the point the project requires them.

Switch to full verification if impact cannot be determined reliably,
effects are unexplained, the Auditor or triage requests it, or the
project specifies it. Use full verification when the project only
provides full checks. Commands such as verify:partial and verify:full
are examples and apply only when the project defines them. Record a
full run here with stage intermediate and execution scope full.

## Execute and Record

Run the selected checks on the exact commit or, if commits are
omitted, the handoff snapshot including task-owned staged, unstaged,
and untracked changes. If unrelated changes affect committed checks,
use an authorized isolated snapshot of the commit. If no change was
needed, verify the current revision.

For a bug fix, pair evidence of the failure before the fix with the
passing result after the fix whenever possible. Use the same
reproduction or regression test and record both target states and
results. Record the reason when a pair cannot be obtained.

Use the execution fields from Step 1. If extra evidence is needed
for a new or changed scope, append an execution for that scope.
Mark PASS only after every check required for the execution passes. Record failed or unavailable
required checks as FAIL with evidence. Record why checks were left
unrun, including deliberate narrowing. Use evidence to identify
pre-existing failures.

Keep failed commits and results. If the failure can be corrected,
count an attempt for that root cause and repeat Steps 2–4 for the
same unit, reusing the Implementer and skipping Step 3 only when
applicable. Report BLOCKED when a mandatory check cannot pass
within the limits. Advance to the next unit or to independent
review only after intermediate verification passes.

# Step 5: Independent Review

Confirm that each unit passed intermediate verification after any
corrections. Identify the exact verified review state before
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
- Intermediate verification scope, impact baseline and selection rationale,
  commands and results, and checks left unrun with reasons
- Final verification evidence for the same state when already available

The rationale describes check selection and coverage. Keep the input
factual and independent of implementation advocacy.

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
- Verification scope assessment, including the selection rationale,
  gaps in exceptional paths, boundary values, and races, and whether
  full intermediate verification is required before proceeding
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

When findings or verification gaps exist, delegate triage
to the repair_planner. Apply the existing priority and disposition
policy to verification findings. Include the Auditor's assessment
of the selected checks and any request for full verification.

Provide:
- Target features, expected behavior, scope, and acceptance criteria
- Current code state
- Audit findings and their connection to the task
- Verification evidence and audit scope assessment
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

- If a finding is BLOCKED or a mandatory condition cannot be met,
  report BLOCKED.
- If targeted investigation is pending, run it within the limit and
  return to Step 6 with evidence. Reuse a still-valid audit of the
  unchanged state.
- If the Auditor or triage calls for full intermediate verification,
  record the reason and target. If the request is about the result of
  a mandatory fix, apply it in Step 4 for that repair unit. Otherwise,
  run full checks in Step 4 on the current state. After they pass, send
  the new evidence to Step 6 if the audit remains valid, or to a fresh
  Auditor in Step 5 if the evidence invalidates the review. Record
  when the request is satisfied.
- If mandatory fixes remain, confirm room for the repairs and a
  fresh audit within the limits. Record finding IDs and reasons for
  re-audit, obtain the ordered repair plan, then proceed to Step 8.
- If acceptance criteria and the disposition policy are satisfied
  and no mandatory fixes or investigations remain, proceed to Step 9.
  This is a completion candidate, including when justified minor
  deferrals remain.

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
4. Execute Step 4: Intermediate Verification. Finish any corrections for
   this unit before moving on.
5. Record the changes, addressed finding IDs, repair attempts,
   verification evidence, remaining issues, and commit hashes
   when available.
6. Assign the next repair unit once the required checks pass.

After all approved repair units have been implemented and
validated, return to Step 5 for one independent review of the
cumulative task diff. With commits enabled, review BASE_SHA
through the validated HEAD.

Keep old evidence in the ledger. A change to the candidate requires
new intermediate verification and a fresh independent audit before
that candidate can complete. Report BLOCKED when a required repair
is infeasible or attempts yield no meaningful progress.

# Step 9: Final Full Verification

Pin the definitive artifact commit and check it against HEAD in the
selected worktree and branch. Account for staged, unstaged, and
untracked artifact changes. If those changes remain and a definitive
commit cannot be prepared under the applicable Git policy, report
BLOCKED. Existing unrelated user changes must be preserved and
excluded from the evidence.

Use a valid independent audit of the same commit when available.
Otherwise use or obtain an intermediate pass for that commit in
Step 4, then run Steps 5–6 within the audit limit. If a new final
audit is needed, run it before final full verification by default.
They may run in parallel only after intermediate verification passes,
with the same pinned commit and no conflicts over the work area,
generated artifacts, or shared resources. Collect both results
and finish triage. Return to Step 7 if the audit or triage identifies
more required work. Apply the Completion Criteria once that work
is resolved.

Lift the intermediate narrowing. Run all project-required tests,
type checks, static analysis, builds, and other final checks on that
commit. Record a separate execution with stage final and scope full,
even if Step 4 ran the full checks. Record missing, unimplemented,
failed, or unavailable mandatory checks and their evidence.

If a mandatory check fails, preserve the evidence and determine
the cause. Route fixable issues through triage and approved repair
units within the workflow limits. Recalculate impact, re-audit the
cumulative diff, and run final full verification on the fixed
commit. If HEAD or the artifact changes, retain the old records
and return to intermediate verification, independent audit, and
final full verification for the new definitive commit. Report BLOCKED when required checks, repairs,
or an independent audit cannot be completed within the limits.

# Completion Criteria

Recheck the selected branch, HEAD, and artifact changes after the
audit and full verification finish. Declare COMPLETE only in Step 9,
when ALL conditions hold:

1. Features and acceptance criteria are satisfied.
2. No verified actionable in-scope P0/P1, acceptance violation,
   unacceptable risk, or required in-scope regression fix remains.
3. Each P2/P3 is resolved, deferred, or rejected with supporting
   evidence. Every deferral has an acceptable residual risk.
4. Fixes have verification evidence and no material unresolved
   uncertainty prevents safe acceptance.
5. A valid final audit of the definitive commit covers the
   cumulative diff and affected behavior after the last artifact
   change. A fresh Auditor with parent history inheritance disabled
   conducted it, and triage resolved all mandatory audit findings.
6. Mandatory verification is implemented and has passed, including
   a recorded stage final, scope full, status PASS execution.
7. The final reviewed SHA, final full verification target SHA, and
   artifact HEAD in the selected worktree and branch are identical.
8. All intended changes are committed and recorded. No artifact
   changes remain staged, unstaged, or untracked. Existing user
   changes are preserved.

Intermediate passes, including full runs, and audit verdicts are
inputs to this decision. If a mandatory condition remains unmet
after authorized remedies within the limits, declare BLOCKED.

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
- Intermediate and final execution scopes and target states
- Checks run, exit codes, counts and durations when available
- Checks left unrun and reasons, including any switch to full
- Final full verification status and target SHA

## Independent Review
- Review cycles
- Final reviewed code state
- Review scope, verification scope assessment, gaps, and limitations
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
- Never hide failures by deleting tests, relaxing assertions,
  suppressing evidence, or retrying without a documented basis.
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

The ledger links each commit to its findings and verification executions. A commit starts at `PENDING`. This excerpt shows the expiration fix after Step 4 has selected its scope and before the checks run.

```yaml
sha: c13d592
validation: PENDING
verification:
  - id: V03
    target_sha: c13d592
    impact_baseline_sha: b72a103
    stage: intermediate
    scope: partial
    changed: [expiration predicate, expiration tests]
    impact: [refresh validation, session renewal]
    rationale: The refresh validator and its renewal caller share the auth suite
    status: PENDING
```

The commit-level `validation` field summarizes intermediate verification. Each execution records its stage and scope as well as `PASS` or `FAIL`. A historical `PASS` without a stage supplies no final pass. Here, the illustrative project defines `verify:partial` to check auth and the affected session renewal caller, and `verify:full` to run its tests, type checks, static analysis, and build. Commands, counts, and durations are illustrative.

Cycle 0 precedes the first audit. Cycle 1 includes two repair units. V03 records the expiration boundary failure, and V04 shows it passing on the corrective commit with the same test selection. Cycle 2 follows the next audit. V05 expands to full scope while remaining intermediate. V06 provides the separate final full pass on the same `e82c041` as `final_review` and artifact `HEAD`.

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
    verification: [V01]

  - sha: b72a103
    parent_sha: a91f240
    type: repair
    review_cycle: 1
    message: "fix(auth): invalidate previously issued tokens"
    files: [auth/refresh, tests/auth/refresh]
    findings: [F001, F003]
    validation: PASS
    verification: [V02]

  - sha: c13d592
    parent_sha: b72a103
    type: repair
    review_cycle: 1
    message: "fix(auth): handle expired refresh tokens"
    files: [auth/refresh, tests/auth/refresh]
    findings: [F002]
    validation: FAIL
    verification: [V03]

  - sha: d47b8a6
    parent_sha: c13d592
    type: validation_correction
    corrects_sha: c13d592
    review_cycle: 1
    message: "fix(auth): reject tokens at the expiration boundary"
    files: [auth/refresh, tests/auth/refresh]
    findings: [F002]
    validation: PASS
    verification: [V04]

  - sha: e82c041
    parent_sha: d47b8a6
    type: repair
    review_cycle: 2
    message: "fix(auth): prevent concurrent token reuse"
    files: [auth/refresh, tests/auth/refresh]
    findings: [F004]
    validation: PASS
    verification: [V05, V06]

verification:
  - id: V01
    target_sha: a91f240
    impact_baseline_sha: a000001
    stage: intermediate
    scope: partial
    changed: [token rotation, rotation tests]
    impact: [refresh endpoint, session renewal]
    rationale: Project impact analysis selects auth and its session renewal caller
    commands:
      - run: npm run verify:partial -- auth
        exit_code: 0
        tests: {passed: 42, failed: 0}
        duration_seconds: 14
    unrun: [Broader tests and build deferred to final verification]
    status: PASS

  - id: V02
    target_sha: b72a103
    impact_baseline_sha: a91f240
    stage: intermediate
    scope: partial
    changed: [token invalidation, invalidation tests]
    impact: [token store, refresh endpoint, session renewal]
    rationale: Store dependents are enumerated by project impact analysis
    commands:
      - run: npm run verify:partial -- auth
        exit_code: 0
        tests: {passed: 43, failed: 0}
        duration_seconds: 15
    unrun: [Broader tests and build deferred to final verification]
    status: PASS

  - id: V03
    target_sha: c13d592
    impact_baseline_sha: b72a103
    stage: intermediate
    scope: partial
    changed: [expiration predicate, expiration tests]
    impact: [refresh validation, session renewal]
    rationale: The refresh validator and its renewal caller share the auth suite
    commands:
      - run: npm run verify:partial -- auth
        exit_code: 1
        tests: {passed: 44, failed: 1}
        duration_seconds: 16
    failure: A token at the exact expiration boundary is accepted
    unrun: [Broader tests and build deferred to final verification]
    status: FAIL

  - id: V04
    target_sha: d47b8a6
    impact_baseline_sha: c13d592
    stage: intermediate
    scope: partial
    changed: [expiration boundary comparison]
    impact: [refresh validation, session renewal]
    rationale: The changed comparison has the same validator and caller coverage
    reproduces_failure_at: V03
    commands:
      - run: npm run verify:partial -- auth
        exit_code: 0
        tests: {passed: 45, failed: 0}
        duration_seconds: 16
    unrun: [Broader tests and build deferred to final verification]
    status: PASS

  - id: V05
    target_sha: e82c041
    impact_baseline_sha: d47b8a6
    stage: intermediate
    scope: full
    changed: [atomic token consumption, concurrency regression test]
    impact: [token store, refresh endpoint, concurrent session renewal]
    rationale: Triage requests full checks for concurrent use of shared persisted state
    switch_reason: Impact analysis cannot bound indirect shared-store effects
    commands:
      - run: npm run verify:full
        exit_code: 0
        tests: {passed: 281, failed: 0}
        duration_seconds: 93
    unrun: []
    status: PASS

  - id: V06
    target_sha: e82c041
    impact_baseline_sha: a000001
    stage: final
    scope: full
    changed: [rotation, invalidation, expiration, atomic consumption, regression tests]
    impact: [all project-required checks]
    rationale: Lift narrowing on the definitive artifact commit
    commands:
      - run: npm run verify:full
        exit_code: 0
        tests: {passed: 281, failed: 0}
        duration_seconds: 91
    unrun: []
    status: PASS

reviews:
  - cycle: 1
    base_sha: a000001
    reviewed_sha: a91f240
    verification: [V01]
    scope_assessment: Auth selection is justified but invalidation and expiration coverage is insufficient
    findings: [F001, F002, F003]
    verdict: CHANGES_REQUIRED
  - cycle: 2
    base_sha: a000001
    reviewed_sha: d47b8a6
    verification: [V01, V02, V03, V04]
    scope_assessment: Boundary failure verified by V03 and V04. Concurrent reuse remains uncovered.
    full_intermediate_requested_for: F004 repair
    findings: [F004]
    verdict: CHANGES_REQUIRED

finding_attempts:
  F001: {repair_attempts: 1, investigations: 0, disposition: FIX, resolved_by: V02}
  F002: {repair_attempts: 2, investigations: 0, disposition: FIX, resolved_by: V04}
  F003: {same_root_cause_as: F001, disposition: FIX, resolved_by: V02}
  F004: {repair_attempts: 1, investigations: 0, disposition: FIX, resolved_by: V05}

final_review:
  cycle: 3
  base_sha: a000001
  reviewed_sha: e82c041
  history_inheritance: none
  verification: [V05]
  scope_assessment: Full intermediate checks cover the shared store and the audit verifies boundary and concurrent behavior
  full_intermediate_requested: false
  verdict: PASS

completion:
  head_sha: e82c041
  final_verification: V06
  status: COMPLETE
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
or each logical repair unit is ready. Honor required pre-commit
checks and normal hooks. Verify each unit according to its impact
before review, using full checks when required or when impact
cannot be bounded. Keep failed commits and commit corrections
separately within the limits. Before completion, run final full
verification and match its passing SHA to the final audit and HEAD.

Do not squash, amend, or push commits.
```

This invocation authorizes local commits. A project policy can also authorize them. The Orchestrator launches each Subagent and manages implementation, commits, validation, and independent review. To use the workflow without commits, specify that local commits should be omitted. The Orchestrator then verifies the working tree at each handoff. If that remains the final artifact and cannot be represented by a definitive commit, the result is `BLOCKED`.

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

Each fresh Auditor receives the task requirements again with history inheritance disabled. The cumulative diff, verification scope and rationale, results, and unrun checks reflect the current state. The Auditor assesses the rationale and coverage independently. Previous audit conclusions and repair decisions stay out of the review input.

This is close to the concept of Cold Review or Blind Review.

By creating a new thread for each audit, the risk of carrying over past incorrect judgments is reduced.

### Why the Repair Planner is maintained

The Repair Planner retains past findings, rejection reasons, repair strategies, and the history of failed repairs.

This helps suppress the problem of repeatedly proposing the same repair strategy.

### Waiting for Subagents

While a subagent works, the Orchestrator advances work that can proceed independently of its result and does not interfere with the audit target or verification results. When a completion notification arrives, the Orchestrator collects the corresponding subagent result and records it in the ledger.

When the result is needed and there is no independent work to advance, the Orchestrator uses the dedicated subagent wait tool provided by the current Codex session. Each wait normally lasts 300–600 seconds, subject to the tool's timeout unit and allowed range. If the maximum is below 300 seconds, use that maximum. Avoid short polling intervals when a completion notification can end the wait early.

If the wait times out, the result stays pending. If the subagent is still working and its result is needed, check whether independent work can proceed and repeat the long wait as needed. If the subagent exits abnormally, record the cause if known and any missing results, then follow the existing recovery procedure. If the user interrupts, review the new instructions before deciding whether to resume.

If the dedicated tool is unavailable, rely on completion notifications or wait on the existing session. If neither is available, check the status at intervals suited to the expected duration. While the state is unchanged, skip redundant status checks, reasoning, routine progress updates, and duplicate wait calls.

Collect the exit code, output, and failure evidence for verification commands from the existing process session and record them in the ledger. Follow the Skill's independent review and final full verification steps to collect both results and check the completion criteria.

---

## 7. Lightening the Orchestrator

The Orchestrator follows a defined state transition. The following flow assumes that local commits are authorized.

```text
INITIALIZE → IMPLEMENT → READY_FOR_VALIDATION
    → required pre-commit checks → COMMIT (PENDING, normal hooks)
    → INTERMEDIATE_VERIFY (partial or full)
        ├── FAIL, fixable within limits → CORRECT SAME UNIT → handoff and verify again
        ├── FAIL, unresolved → BLOCKED
        ├── PASS, more approved units → REPAIR NEXT UNIT → handoff and verify again
        └── PASS, batch finished → AUDIT cumulative diff → TRIAGE → EVALUATE

EVALUATE
    ├── Blocker or limit prevents required work → BLOCKED
    ├── Targeted investigation → INVESTIGATE → TRIAGE
    ├── Full checks requested on current state → INTERMEDIATE_VERIFY (full)
    │   └── PASS → TRIAGE if audit still applies, otherwise AUDIT → TRIAGE
    ├── Mandatory fixes → REPAIR_PLAN → REPAIR NEXT UNIT with required scope
    └── Completion candidate → PIN FINAL COMMIT
          ├── Artifact has no definitive commit → BLOCKED
          └── FINAL_FULL_VERIFY and valid independent audit of pinned SHA
                ├── Mandatory check fails → TRIAGE → fix and reverify, or BLOCKED
                ├── New artifact SHA → INTERMEDIATE_VERIFY → AUDIT → final full run
                ├── Required evidence unavailable within limits → BLOCKED
                └── Final full PASS + valid audit and triage + artifact HEAD match
                    + all completion criteria met → COMPLETE
```

A full run requested for an intermediate state stays in that stage. When commits are omitted, the intermediate target is the exact working-tree handoff. The final path still needs a definitive commit. Reuse a valid independent audit for that SHA, or obtain a new audit after intermediate verification passes. The final audit and full verification can overlap only on the same pinned SHA with isolated working resources. A final failure leads to triage and, if fixable, another repair, intermediate pass, cumulative audit, and final full run on the fixed SHA.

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
| **After implementation and required pre-commit checks** | Gives each change a revision to validate | Failed revisions remain in history and may need corrective commits |
| After quality validation | Records only states that passed pre-commit checks | Requires matching validation evidence to the resulting commit |
| After the independent audit passes | Preserves the audited state | Makes intermediate fixes harder to track |
| At task completion | Produces a concise history | Makes it hard to trace individual fixes |

The Orchestrator honors required pre-commit checks and commits with standard Git hooks before verifying the resulting revision. When project policy and authorization permit a dedicated working branch, keep the revisions there through the final full run. Final acceptance requires matching that run and the audit to the artifact `HEAD`.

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

Intermediate verification gates each unit and the audit. The Auditor reviews the cumulative diff and affected behavior, as well as the check selection rationale and gaps such as exception paths, boundaries, and races. Triage can require a full intermediate run. Keep failed evidence and address its cause. Deleting tests, weakening assertions, and baseless retries hide failures.

Completion requires satisfied acceptance criteria, justified dispositions, and evidence that mandatory fixes worked. The final full run covers every project-required test, type check, static analysis check, build, and other required check. A missing, unimplemented, or failed mandatory check keeps the task open for authorized remediation or leads to `BLOCKED`. The final audit and the stage `final`, scope `full`, status `PASS` execution must identify the same SHA as artifact `HEAD`. The ledger accounts for all task commits, and the artifact has no uncommitted changes. Preserve unrelated user changes.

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

- **P2/P3 findings.** Record the reason for each deferral and the residual risk in the task ledger. Use `FIX` only when the evidence demonstrates an acceptance criterion violation, a concrete regression caused by the change, or an unacceptable risk. With only justified minor deferrals remaining, advance to the final verification path once the other candidate conditions are met.
- **Repair attempts.** Count each attempt against the same root cause, including corrections for intermediate or final verification failures. A fourth attempt is allowed if there is room for the required audit within the task limit. If a fifth attempt is needed, stop as `BLOCKED`.
- **Additional investigation.** Before using `INVESTIGATE`, identify the facts to confirm and the evidence needed to decide. Allow up to two additional investigations per concern and record the count and result of each under the finding ID in the ledger. If evidence needed for the acceptance decision is still missing after the first investigation and can reasonably be obtained, conduct a second. If material uncertainty about acceptance remains after the second investigation, or the necessary evidence cannot reasonably be obtained, record the missing evidence, mark the finding `BLOCKED`, and stop the loop.
- **Previously decided findings.** The Repair Planner matches findings by root cause. Re-evaluate a resolved or otherwise previously decided finding under the same ID only when related code changes, a new failure example, or evidence that overturns the prior decision warrants it. If a finding is only rephrased, carry over the previous judgment. Keep the investigation and repair counts under the same ID.

When in-scope fixes require another round, record the finding IDs and reasons in the ledger. Use a fresh, independent Auditor for each review cycle. A new SHA after final verification requires a fresh cumulative audit and another final full pass. Keep the old evidence under its original SHA. If investigation only adds evidence and the review still applies, update triage in the same round.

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
- Intermediate partial runs, intermediate full runs, and final full runs
- Dedicated subagent wait tool calls
- Manual status checks per verification or agent session
- Token consumption
- Execution time
- Number of human interventions

For workflow comparisons, hold the tasks, independent review conditions, and mandatory checks constant. In the illustrative ledger, five full runs under the previous per-unit gate would become four partial runs, one intermediate full run, and one final full run, reducing full runs from five to two. Per-commit requirements or ambiguous impact can increase that count.

Record dedicated wait tool calls and manual status checks separately. Count manual status checks when waiting tools and notifications cannot deliver the result. Report reductions in wait calls, manual status checks, elapsed time, and token consumption only to the extent measured in actual runs.

Also measure whether independent triage improves quality enough to justify the additional reasoning cost.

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

Use impact-based intermediate checks to keep feedback focused, then run full verification on the definitive commit. The independent audit, final full pass, and artifact `HEAD` must identify the same SHA before completion.

---

### Recommended Git Configuration

| Setting | Recommended policy |
|---|---|
| Commit owner | Orchestrator |
| Commit unit | Initial implementation and each logical repair unit |
| Repair unit design | Repair Planner |
| Commit timing | After `READY_FOR_VALIDATION`, diff inspection, and required pre-commit checks, with standard Git hooks |
| Intermediate verification | Recalculate impact on each unit and verify the commit or handoff working tree. Run full checks when required or when narrowing is unsafe. |
| Final full verification | Run all required checks at the definitive artifact commit and match the audit SHA to the passing SHA and `HEAD`. |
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
