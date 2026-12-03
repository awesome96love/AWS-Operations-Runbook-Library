# Pre-runbook planning and command validation

Reusable checklist for AWS labs and other technical tasks. Complete before writing the final execution runbook. The purpose is to understand dependencies, reduce guessing, and distinguish verified operations from assumptions.

## 1. Define success

- [ ] Read the entire authoritative guide or task specification.
- [ ] Record required outcomes, exact resource names, settings, screenshots, grading and cleanup.
- [ ] Identify environment, account, region, host, user, tools, permissions and time budget.
- [ ] Separate mandatory work from optional enhancements.
- [ ] Identify contradictions, missing information and outdated UI; check current official documentation.
- [ ] Rate confidence high/moderate/low and record blockers.

## 2. Plan dependencies

- [ ] Sketch the resource/request flow.
- [ ] Identify what already exists versus what must be created.
- [ ] Order resources by dependency, not by convenience alone.
- [ ] Choose CLI, console or editor for each action; use console when permissions or required evidence demand it.
- [ ] Identify values that change per session and how to retrieve them.
- [ ] Designate a primary terminal and working directory; document when a second terminal is necessary.

Example: ECR repository → image → task definition; VPC/subnets/SG → cluster and ALB → target group/listener → service → healthy target → endpoint → cutover → grader.

## 3. Develop each command block

- [ ] Identify the service and API operation; read its official CLI reference.
- [ ] Explain the command in your own words: what does it read or change?
- [ ] Identify each required argument and its source.
- [ ] Check quoting, paths, units, region and execution context.
- [ ] Run a read-only discovery command before any creation or modification.
- [ ] Define expected output and the condition for stopping.
- [ ] Execute one change at a time initially; verify before continuing.
- [ ] Combine repeated verified operations only after understanding them; stop on errors and account for partial success.
- [ ] Record exact errors and the correction that actually worked.

## 4. Use verification deliberately

- [ ] Before change: verify identity, scope, dependencies and absence/presence of resource.
- [ ] After change: verify configuration matches requirements.
- [ ] After asynchronous deployment: verify readiness, not merely successful API response.
- [ ] End-to-end: test real behavior through the intended interface.
- [ ] Negative test when required: confirm invalid requests fail as expected.
- [ ] External acceptance: grader, rubric or stakeholder confirms result.

These checks are not interchangeable. Example: an ECS service can be ACTIVE with zero running tasks; a running task can be unhealthy; a healthy task can still receive no requests if the listener rule is wrong. Each check answers a different question.

## 5. Convert verified work into a runbook

- [ ] Use one canonical Markdown file per lab.
- [ ] Preserve all original step numbers, including grouped equivalent operations and numbering anomalies.
- [ ] Provide individually checkable actions, copyable commands, environment and expected results.
- [ ] Replace session-specific values with discovery or clearly marked inputs.
- [ ] Put troubleshooting beside the operation or in a clearly referenced recovery section.
- [ ] Review syntax and dependencies; verify no duplicate or destructive actions.
- [ ] Audit all screenshots, submission and cleanup requirements.
- [ ] Distinguish source-reviewed, execution-tested and grader-verified sections; mark new adaptations untested.
- [ ] Repeat independently, time the run, record blockers and update the same file.
- [ ] Review for secrets, then commit and push to the portfolio if appropriate.

## Command study card (repeat for unfamiliar commands)

Command: 

Purpose: 

Read-only or state-changing: 

Execution environment / directory: 

Inputs and where they come from: 

Expected output: 

Independent verification command: 

What could fail / safe recovery: 

Official reference: 

Execution evidence / validation status: 

## Stop rule

If evidence contradicts expectations, stop changing resources. Inspect state, identify the failed layer, decide whether to repair, proceed with a documented limitation, or submit. Never assume that a retry is harmless. Do not automate an operation you cannot yet explain or verify.
