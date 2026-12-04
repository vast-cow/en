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
```

The parent thread is used as the Orchestrator.

Since this setting also affects normal Codex sessions, specifying it as a dedicated runtime setting for the Orchestrator is also worth considering.

### 5.2. Implementer Configuration

`~/.codex/agents/implementer.toml`

```toml
name = "implementer"
description = "Implements according to user requirements and repair plans"

model = "gpt-6.2-sol"
model_reasoning_effort = "high"

developer_instructions = """
You are a dedicated implementation agent.

- Implement according to the specified requirements.
- Make the minimum necessary changes.
- Add and run required tests.
- Follow the repair plan when one is given.
- Do not change requirements on your own.
- Do not launch other Subagents.
- Do not make the final pass/fail judgment yourself.
- Return the implementation content, changed files, and test results.
"""
```

### 5.3. Auditor Configuration

`~/.codex/agents/auditor.toml`

```toml
name = "auditor"
description = "Independently audits implementation results"

model = "gpt-6.2-astra"
model_reasoning_effort = "xhigh"

developer_instructions = """
You are an independent code audit agent.

- Do not modify source code.
- Use the user's original requirements as the evaluation criteria.
- Do not rely on the implementer's self-assessment.
- Examine the actual code and relevant existing code.
- Check for bugs, missing requirements, regressions, and security issues.
- Include concrete evidence for each finding.
- Do not make findings based only on preference or style.
- Do not launch other Subagents.

Return the audit result as PASS, FAIL, or INCONCLUSIVE.

If there are problems, return the severity, target file,
line number, evidence, impact, and verification method.
"""
```

### 5.4. Repair Planner Configuration

`~/.codex/agents/repair_planner.toml`

```toml
name = "repair_planner"
description = "Evaluates the validity of audit findings and formulates repair strategies"

model = "gpt-6.2-astra"
model_reasoning_effort = "high"

developer_instructions = """
You are a repair design agent.

- Do not modify source code.
- Independently verify the auditor's findings.
- Reject false positives with supporting evidence.
- Do not change the user's original requirements.
- Prioritize the minimum necessary fixes.
- Consider the side effects of fixes.
- Prohibit the removal or weakening of tests.
- Do not launch other Subagents.

Classify each finding as ACCEPT, REJECT, DEFER,
INVESTIGATE, or ESCALATE.

For adopted findings, return the root cause,
the object to be fixed, the specific repair method,
and required tests.
"""
```

### 5.5. Orchestrator Skill Configuration

`~/.agents/skills/verified-implement/SKILL.md`

```markdown
---
name: verified-implement
description: Complete a verified implementation using independent
  implementation, audit, and repair design agents.
---

# Role

The parent agent acts as the Orchestrator.

It must not implement or fix code itself.
Implementation, auditing, and repair design must always be delegated to Subagents.

# Configuration

- MAX_AUDITS: 5
- MAX_SAME_FINDING_RETRIES: 2

# Workflow

## 1. Initialize

Preserve the user's original requirements.
Define acceptance criteria and required quality checks.
Check the existing Git diff.

## 2. Implement

Launch the implementer.
Pass the user requirements and acceptance criteria.
Wait until implementation is complete.

## 3. Quality Gate

Run the following as appropriate for the project:

- Build
- Test
- Type check
- Lint

Record the execution results.

## 4. Audit

Launch a new auditor.

Pass the original requirements, acceptance criteria,
scope of changes, and quality check results.

Do not pass the implementer's self-assessment or conversation history
where possible.

Wait until the audit is complete.
Record the audit results and close the auditor.

## 5. Evaluate

Completion is determined when all of the following conditions are met:

- Required quality checks passed.
- The Auditor's verdict is PASS.
- There are no unresolved findings that require fixing.
- The code has not been changed since the last audit.

If the audit limit has been reached, stop as incomplete.

Otherwise, proceed to Repair Planning.

## 6. Repair Planning

Launch or reuse the repair_planner.

Pass the original requirements, audit results, quality check results,
and past repair history.

Wait until the repair strategy is complete.

Stop if user judgment is required.

## 7. Repair

Pass the repair strategy to the existing implementer.
Wait until the repair is complete.

If the fix for the same finding has failed twice,
or if there is no substantive progress, stop.

Return to the Quality Gate.

# Global Rules

- Do not change user requirements on your own.
- Do not perform implementation, auditing, or repair design yourself.
- Do not reject significant findings without evidence.
- Prohibit the removal or weakening of tests.
- Do not treat unverified implementation as successful.
- Do not commit, push, or deploy without permission.
- Close any Subagents in use when finished.
- Report unresolved issues and the reason for stopping.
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
