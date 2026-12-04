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

| Agent | Responsibility |
|---|---|
| Orchestrator | Overall progress management and completion determination |
| Implementer | Code implementation and fixes |
| Auditor | Independent audit of implementation results |
| Repair Planner | Evaluation of audit findings and formulation of repair strategies |

The Orchestrator serves as the parent thread, and the remaining three are launched as Codex Subagents.

### Process Flow

1. The user gives implementation instructions to the Orchestrator.
2. The Orchestrator launches the Implementer.
3. The Implementer writes the code.
4. Quality verification such as tests and builds is executed.
5. The Auditor independently audits the implementation results.
6. If there are problems, the Repair Planner evaluates the validity of the findings and the repair approach.
7. The Implementer makes fixes.
8. Quality verification and independent audit are re-executed.
9. This iterates until the completion conditions are met.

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
- Executing quality verification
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
- Executing the repair plan formulated by the Repair Planner

Because the Implementer frequently reads and writes code and executes tools, it tends to account for a large share of the system's total token consumption.

For normal feature implementation, GPT-6.2 Sol with high is used; for difficult algorithms or large-scale design changes, switching to Astra should be considered.

By separating the consideration of repair methods into the Repair Planner, the Implementer can focus on concrete implementation work.

### 3.3. Auditor: GPT-6.2 Astra / xhigh

The Auditor audits implementation results from an independent perspective.

In this configuration, it is the agent where reasoning capability is particularly emphasized.

The audit targets include the following:

- Satisfaction of user requirements
- Logical correctness
- Edge cases
- Race conditions in concurrent processing
- Security issues
- Regressions to existing functionality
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
| ACCEPT | The finding is valid and a fix is needed |
| REJECT | The finding is incorrect or lacks sufficient basis |
| DEFER | Valid but outside the scope of the current implementation |
| INVESTIGATE | Additional verification is needed |
| ESCALATE | User judgment is required |

For adopted findings, the root cause, the object to be fixed, the specific repair method, side effects, and required tests are considered.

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
description = "Implement, validate, and remediate code changes."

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

## Validate

Run applicable:
- Tests
- Lint
- Type checks
- Builds
- Project-specific checks

Record commands, results, and exit codes.
Distinguish new failures from pre-existing failures
using evidence, not assumptions.

Document skipped checks, limitations, and uncertainty.
Never weaken, remove, bypass, or fabricate tests
to obtain passing results.

## Remediate

- Follow the approved repair plan.
- Prioritize P0/P1 and acceptance violations.
- Address root causes rather than symptoms.
- Apply the smallest effective fixes.
- Verify each fix and check for regressions.
- Report disagreements with evidence before deviating
  from the approved plan.

## Constraints

- You are the only agent responsible for code changes.
- Do not expand the task scope without authorization.
- Do not spawn other agents.
- Do not invoke the orchestration workflow yourself.
- Do not perform the final independent audit.
- Do not declare overall task completion.
- Do not commit, push, or deploy without authorization.
- Stop modifying files before returning your report.

## Report

Return:

STATUS: READY_FOR_REVIEW | BLOCKED

- Implementation summary
- Changed files and decisions
- Acceptance criteria coverage
- Commands, exit codes, and validation results
- Regression tests and verification evidence
- New and pre-existing failures
- Skipped checks and reasons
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

Inspect the full relevant diff against its base,
including changed files, callers, dependencies,
integrations, and affected existing behavior.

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
- Scope: IN_SCOPE | OUT_OF_SCOPE | UNCERTAIN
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
Files, integrations, and behavior inspected.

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

Deduplicate findings by root cause.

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

P2:
Fix when the benefit justifies cost and risk.
Otherwise defer with rationale and residual risk.

P3:
Fix when clearly useful and low-risk.
Otherwise defer or reject with justification.

Never defer acceptance violations or unacceptable risks.
Never downgrade a real issue merely to permit completion.

## Dispositions

FIX:
Verified actionable issue requiring remediation.

DEFER:
Valid issue that does not require remediation
in the current task. Explain residual risk.

REJECT:
False positive or invalid finding.
Provide concrete counterevidence.

INVESTIGATE:
Insufficient evidence. Request targeted investigation
or a reproducible test.

ESCALATE:
Requires user authorization, missing information,
or a decision that exceeds the task scope.

Unverified does not mean false positive.
Unresolved material P0/P1 allegations require
additional verification or escalation.

## Repair Planning

For every FIX disposition, specify:

- Finding IDs
- Root cause
- Target files and symbols
- Smallest effective change
- Compatibility constraints
- Regression risks
- Required tests
- Verification and acceptance conditions

Group fixes that share a root cause.
Avoid speculative changes and unnecessary refactoring.

## Constraints

- Do not modify source code or tests.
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

REPAIR_PLAN:
Ordered minimal remediation steps.

INVESTIGATION_PLAN:
Additional checks needed to resolve uncertainty.

SUMMARY:
- Outstanding P0/P1
- P2/P3 dispositions
- Acceptance violations
- Unacceptable residual risks
- Required user decisions

STATUS:
REPAIR_REQUIRED | NO_REPAIR_REQUIRED | BLOCKED
"""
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

- implementer: implementation, validation, remediation
- auditor: independent critical review
- repair_planner: finding triage and repair planning

The orchestrator owns:
- Original requirements
- Acceptance criteria
- Agent lifecycle
- Workflow state
- Finding ledger
- Verification evidence
- Completion decisions
- User-facing reports

Do not implement, audit, or design repairs yourself
as a substitute for the assigned subagent.

Read-only inspection and verification of evidence
are permitted.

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
- Provide only original requirements, acceptance
  criteria, scope, code state, and factual
  validation evidence.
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
Wait for implementation to finish before auditing.

# Workflow Limits

MAX_REVIEW_CYCLES: 5
MAX_SAME_FINDING_REPAIR_ATTEMPTS: 2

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
- Relevant repository base revision
- Existing staged, unstaged, and untracked changes

Do not overwrite or discard existing user changes.

Record the initial repository state.
Distinguish user changes from task-generated changes.

Maintain a concise task ledger containing:
- Current iteration
- Current code state
- Acceptance criteria status
- Validation evidence
- Finding IDs and dispositions
- Repair attempts
- Residual risks and blockers

Preserve this ledger across context compaction
as far as possible.

# Step 2: Implement

Spawn the implementer.

Provide:
- Original user request
- Acceptance criteria
- Project scope and constraints
- Initial repository state
- Required checks

Instruct the implementer to implement and validate.

Wait until the implementer finishes.
Collect the implementation and validation report.

If blocked, determine whether a safe remediation
or investigation is possible.

# Step 3: Validate

Confirm that applicable checks have been executed:
- Tests
- Lint
- Type checks
- Builds
- Project-specific checks

Collect actual command results and exit codes.

Distinguish new and pre-existing failures.
Do not assume a failure is pre-existing without evidence.

Record skipped checks and reasons.
An unavailable mandatory check is a blocker.

Record the current code state, including relevant
staged, unstaged, and untracked files.

Validation evidence must correspond to the current
implementation state.

Request missing validation from the implementer.
Avoid unnecessarily repeating valid checks.

# Step 4: Independent Review

Increment the review cycle counter.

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

## Review Input

Provide only:
- Original user requirements
- Acceptance criteria
- Repository base and initial state
- Current code state and full relevant diff
- Factual validation commands and results

Do not provide:
- Implementer's conversation history
- Implementation justifications
- Implementer's self-assessment
- Previous audit findings or conclusions
- Repair planner decisions

Require critical review of the full relevant diff,
including callers and integrations.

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

# Step 5: Triage

When findings exist, delegate triage
to the repair_planner.

Provide:
- Requirements and acceptance criteria
- Current code state
- Audit findings
- Validation evidence
- Previous repair attempts
- Finding ledger

Require every finding to receive a disposition:

FIX | DEFER | REJECT | INVESTIGATE | ESCALATE

Apply the following policy:

P0:
Catastrophic failure, severe vulnerability,
irreversible data loss, or release blocker.
Fix and verify.

P1:
Major correctness, reliability, security,
or functionality defect.
Fix and verify; add regression tests as needed.

P2:
Moderate defect.
Fix when benefit justifies cost and risk;
otherwise defer with rationale and residual risk.

P3:
Minor defect.
Fix when clearly useful and low-risk;
otherwise defer or reject.

Never defer verified actionable in-scope P0/P1,
acceptance violations, or unacceptable risks.

Explain false positives with counterevidence.
Never downgrade real issues to enable completion.

Maintain stable finding identities across cycles.
Deduplicate repeated findings by root cause.

If a previous finding disappears from a later audit,
do not automatically mark it resolved.
Require verification evidence.

For material disagreements, request targeted
verification or an additional independent assessment.

Unresolved material uncertainty is a blocker
when it prevents safe completion.

# Step 6: Evaluate

Evaluate completion against the explicit
Completion Criteria below.

If all criteria are satisfied:
- Proceed to Final Report with COMPLETE.

If actionable issues require fixes:
- Proceed to Remediate.

If only investigation is required:
- Delegate targeted investigation.
- Re-evaluate findings and completion.

If findings are validly deferred or rejected
and no code changes are required:
- Do not perform a redundant implementation cycle.
- Complete only if all completion criteria are met.

If a mandatory condition cannot be satisfied:
- Proceed to Final Report with BLOCKED.

If the review or repair limit is reached:
- Proceed to Final Report with BLOCKED.

# Step 7: Remediate

Send the approved repair plan to the implementer.

Prioritize:
1. P0
2. P1
3. Acceptance violations and unacceptable risks
4. Selected P2/P3 findings

Require the smallest effective fixes.
Verify root-cause remediation and regression tests.

Wait for implementation to finish.

Record:
- Changes
- Finding IDs addressed
- Repair attempts
- Verification evidence
- Remaining issues

Return to Step 3: Validate.

Any modification affecting reviewed behavior
invalidates the corresponding previous review
and validation evidence.

The final diff must be critically reviewed
after the last modification.

Stop if repeated attempts produce no meaningful
progress or required remediation becomes infeasible.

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
- Fixes and verification evidence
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
- Never commit, push, or deploy without authorization.
- Avoid unnecessary token consumption and redundant work.
- Report honestly.
```

### 5.6. Usage

Start Codex and invoke the Skill as follows:

```text
$verified-implement

Add a refresh token rotation feature to user authentication.
```

The Orchestrator launches each Subagent and executes the implementation, audit, and repair workflow.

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

The Auditor evaluates the latest artifacts without depending on past judgments or the implementer's explanations.

This is close to the concept of Cold Review or Blind Review.

By creating a new thread for each audit, the risk of carrying over past incorrect judgments is reduced.

### Why the Repair Planner is maintained

The Repair Planner retains past findings, rejection reasons, repair strategies, and the history of failed repairs.

This helps suppress the problem of repeatedly proposing the same repair strategy.

---

## 7. Lightening the Orchestrator

Rather than having the Orchestrator make advanced technical judgments, it should follow a clear state transition.

```text
INITIALIZE
    ↓
IMPLEMENT
    ↓
QUALITY_GATE
    ↓
AUDIT
    ├── Pass → COMPLETE
    │
    └── Fail
          ↓
       REPAIR_PLAN
          ↓
       REPAIR
          ↓
       Return to QUALITY_GATE
```

The Orchestrator's role is to launch the agent corresponding to each state, receive the result, and proceed to the next state.

The following actions are prohibited:

- Fixing code itself
- Performing the Auditor's audit on its behalf
- Performing the Repair Planner's repair design on its behalf
- Rejecting audit findings without evidence
- Arbitrarily changing completion conditions

By limiting responsibilities, the Orchestrator's reasoning load and context consumption can be reduced.

---

## 8. Optimization with Adaptive Reasoning

When evolving beyond a fixed model configuration, changing the model or reasoning effort according to task progress is a viable approach.

| State | Model / Effort |
|---|---|
| Initial implementation | Sol / high |
| Initial audit | Astra / high |
| Normal repair | Sol / high |
| Recurrence of the same problem | Astra / high |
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
- An audit of the latest code has been completed

Also, to prevent infinite loops, set upper limits on the number of audits and the number of fixes for the same problem.

The following are possible initial settings:

| Setting | Initial Value |
|---|---|
| Maximum number of audits | 5 |
| Maximum fixes for the same finding | 2 |
| Significant findings | Must be fixed in principle |
| Minor findings | Recording only is acceptable |
| Improvements outside requirements | Treat as a separate task |
| Limit reached | Stop as incomplete |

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
| Context isolation | Complete independence cannot be guaranteed |
| Failure recovery | No dedicated persistent state management |

If these become operational problems in practice, consider strengthening termination conditions with Codex Hooks or migrating to an external Orchestrator using the Codex SDK.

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

### Supplementary Note

The model configurations in this article are design proposals based on an assumed date of December 2026, and are not optimal solutions based on measured benchmarks. The configuration files have also not been verified through actual operation.

Available model IDs, reasoning efforts, and Subagent permission settings must be confirmed according to the Codex version and contract environment in use.

### References

- [Codex Subagents](https://developers.openai.com/codex/subagents)
- [Codex Skills](https://developers.openai.com/codex/skills)
- [Codex Configuration Reference](https://developers.openai.com/codex/config-reference)
- [Codex Models](https://developers.openai.com/codex/models)
- [Codex SDK](https://developers.openai.com/codex/sdk)
- [Anthropic — Building effective agents](https://www.anthropic.com/research/building-effective-agents)
