---
name: create-quality-jira-ticket
description: "Use when turning rough notes into a new Jira ticket, reviewing or rewriting an existing ticket draft, or preparing title, description, and acceptance criteria before filing. For broader Jira search, epic or duplicate scoping, issue updates, moves, comments, or creation workflow, use jira-manager."
---

# Create a Quality Jira Ticket

Turn rough notes into a clear Jira ticket, or tighten an existing draft without inventing missing facts. Pair with `jira-manager` when the task also needs Jira search, epic or duplicate scoping, or issue mutations.

## Choose the mode

- **Draft:** create a new ticket from notes or a problem statement.
- **Review:** assess and improve an existing draft while preserving its intent.
- **Create:** use `corecli jira` only after `jira-manager` has completed the relevant search and scoping work and the user has approved the draft.

## Workflow

1. Identify the desired outcome, affected workflow, user impact, and known constraints.
   If the reason this work matters is not already clear from the conversation, ask a focused "Why does this matter?" question before drafting. Skip the question when the context is already clear.
2. For Jira work in the RLCore repo, use `jira-manager` for context gathering, keyword search, semantic duplicate search, and epic selection before drafting.
3. Draft the ticket using the rules below. Surface uncertainty instead of filling gaps with guesses.
4. Return the result in this shape:

   ```text
   Title: <outcome-first title>
   Description: <What, Why and Scope sections>
   Component: <one component>
   Team: <one team>
   Epic: <selected epic, recommendation, or none>
   Duplicate check: <what was checked and result>
   Notes: <only useful context or open questions>
   Acceptance criteria: <only when known or requested>
   ```

When context, epic choice, duplicate handling, or ticket boundaries are unclear, stop and surface the recommendation or question before creating the ticket. After explicit approval, use the approved `corecli jira` create flow and report the resulting key and link.

## Description structure

Use these headings, in this order:

```markdown
## What
<desired outcome or deliverable, affected workflow, key dependencies or constraints>

## Why
<problem, user or team impact, expected benefit>

## Scope
- Changes: <every app, service or library expected to change>
- Approach: <known: name the fix or the existing pattern to follow; or: to be worked out>
- Interfaces: <API, message, config field or database schema that other code depends on and that changes; or: none>
- Repetition: <one change; or: the same change in about N places>
- Undecided: <decisions the engineer still has to make; or: nothing>
```

Fill in Scope from the conversation and the code. Write "unknown" instead of guessing.

## Writing rules

- Lead with what needs to change and why it matters; ground claims in supplied or gathered evidence, and keep implementation ideas in notes only when they add useful context.
- Use a specific, outcome-first title. Include the affected workflow or user impact; omit story points, dates, and implementation details.
- Write for a reader who may not have the codebase open: describe user-visible behavior, workflow, data, and impact instead of implementation structure.
- Outside Scope, avoid function names, variable names, class names, file paths, module names, internal service names, and stack traces unless they are strictly necessary to identify an interface, compatibility boundary, or reproduction path.
- When a low-level identifier is necessary, explain its role in plain language rather than assuming the reader knows the codebase.
- Keep What and Why to one short paragraph each.
- Keep tickets concise but complete: include enough context for a reader to understand the current problem, desired outcome, impact, and constraints without opening the codebase.
- Use technical terms when they improve precision; keep all other wording simple and direct. Optimize for easy, effective communication rather than sounding impressive.
- Avoid filler, buzzwords, fake certainty, and consultant-style phrasing.
- Do not pad tickets with mirrored branches, checklists, or artifacts unless they are independently tracked planning units.
- Add acceptance criteria only when they are already known, requested, or obvious from the request. Do not invent formalities.
- Treat story points as rough planning signals, not promises. Include them only when requested or already supplied, and distinguish ideal engineering time from elapsed team time when estimating.

## Component and team

Choose one component by where most of the work happens:

| Component | Covers | Usual team |
| --- | --- | --- |
| Agent | CoreRL, agent libraries, training, exploration, agent config | Agent |
| UI | CoreUI pages, charts, forms | Software |
| Platform | CoreIO, Coredinator, TagDB, data storage and retention, certificates, installers | Software |
| DevOps | CI, cloud and network access, developer and customer environments | Software |
| Demo | Demo app and its simulators | Software |
| Public Website | rlcore.ai website | Software |

Use the usual team unless the user or the parent epic says otherwise. If two components fit equally well, ask which one.

## Epic guidance

Prefer an epic that represents either:

- a large outcome that should be split into several tickets; or
- a coherent group of tickets sharing one outcome or theme.

Avoid vague buckets such as `Jira improvements`. A useful example is `Stabilize Jira sync hierarchy integrity`.

## Example

**Good**

Title: `Improve Jira sync reliability for parent links`

Description:

```markdown
## What
Handle failed parent-link syncs consistently and report them clearly.

## Why
Parent-link syncing sometimes fails silently, leaving issue relationships incomplete and roadmap reporting unreliable.

## Scope
- Changes: the Jira sync service
- Approach: to be worked out; the cause of the failures is unknown
- Interfaces: none
- Repetition: one change
- Undecided: where failures should be reported
```

**Avoid**

Title: `Jira 5pt - parent link backend fix`

Description: Update the parent-link handler, change the payload parser, add retries, and clean up logging.

The second version leads with implementation, hides the user impact, and puts an estimate in the title.
