---
name: mr-creation
version: 1.7.3
description: Draft a concise, evidence-based merge request description with a conventional-commit title, ticket, blast radius, key changes, and visual evidence when relevant. Use when the user asks for an MR template or description, or asks to open or create an MR.
---

# Merge Request Creation

Write for a teammate who knows the product and is seeing this change for the first time. They should understand the outcome in one sentence and know where to focus their review after a quick scan.

## Editorial rules

- Default to very short. The visible body is the TL;DR, blast radius, ticket, and one to three key changes: about 60 words, excluding the title, headings, links, and media. A simple fix whose TL;DR names the cause can have a single key change and no collapsed section.
- Put everything else in collapsed `<details>` sections (except Preview, which stays open), as many as are useful (root cause, rationale, diagram, decisions, verification notes). Readers who want more can expand them; nobody is forced to read them. Detail is welcome there, without padding.
- Give each section one job. The TL;DR states the outcome and why it matters. The blast radius names the reach. The checklist identifies concrete behaviors a reviewer can verify. Collapsed sections supply cause, rationale, and decisions.
- Keep visible, in one line under Key changes, anything a reviewer must act on or that could block approval (breaking change, manual step, untested risk). Never hide it in a collapsed section.
- Use familiar product terms and short sentences. Name a function, file, or API only when it helps the reviewer locate a cause or inspect a contract. For example, prefer “Reopening a draft keeps its lane order” to “Improve lane-order persistence handling.”
- Before returning the draft, cut repeated claims, file inventories, routine plumbing, and commentary the diff already makes obvious. Keep any detail whose removal would change how someone understands or reviews the MR, but if it is not needed at first glance, collapse it instead of cutting it.
- Do not add an LLM disclosure to the MR description, in drafts or when publishing.

## Workflow

1. **Inspect the evidence.** Check the source and target branches, commits, and full diff. Account for every material behavior change. Group edits that produce one outcome.
2. **Resolve the ticket.** Find and read it using the request, branch, commits, or repository integration. Use the exact label `<ticket number> - <ticket title>`. Ask for any value that remains ambiguous.
3. **Write the title.** Use `<type>(<optional scope>): <imperative summary>` in lowercase, with no trailing period. Choose `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `style`, or `perf`. Describe the whole MR so the title works as its squash commit.
4. **Write the opening lines.** Aim for 20 words or fewer in the TL;DR. Reserve reach and affected scope for the blast radius; what a reviewer must do about a risk goes in the visible action line under Key changes. Choose its level based on reach across behavior, shared dependencies, contracts, persisted state, or external consumers. Name the affected surface in human terms and quantify it when evidence allows. Keep one blank line between the quote blocks.
5. **Explain what needs context, collapsed.** For a fix, always include **Root cause** in the "Why and root cause" block, in one or two sentences naming the code path and decision that produced the symptom, unless the TL;DR already names it. Add rationale only where it helps explain the chosen behavior. Include a Mermaid diagram only if it makes a flow or state change quicker to grasp than prose; GitLab may not render Mermaid inside `<details>`, so check once before relying on it. Omit the block for a change the TL;DR and checklist already explain fully.
6. **Build the checklist from the diff.** Use one item per material behavior, usually one to three items. Mark confirmed changes `[x]` and known remaining work `[ ]`. Keep routine test and typecheck results out. Mention an unusual verification gap in a collapsed section, and repeat it in the visible action line when it could block approval.
7. **Include optional sections selectively.** Add *Decisions and open points* only when a choice could surprise a reviewer or is worth contesting. Label each point by whether a human explicitly decided it: **Deliberate** when a human explicitly decided it (the user's request, the ticket, a spec, a prior review, or the conversation); name the source in a few words, so the reviewer knows pushback needs new information. **Open** when it was chosen during implementation without an explicit human decision; the reviewer is invited to challenge it. Plain facts or follow-ups (pre-existing failure, superseding MR) are not decisions: state them in the relevant collapsed section, or in the visible line when a reviewer must act on them. Never label a point Deliberate without evidence in the request, ticket, spec, prior review, or conversation; when unsure, ask the user or label it Open. Do not name the assistant or say who wrote the code. Add *Preview* for user-facing visual changes, expanded by default (`<details open>`) since screenshots are the fastest review aid. Prefer paired screenshots of the same scenario, capturing the before state from pre-fix code and restoring the branch afterward. Use a recording for motion or multi-step interactions. If media is pending, use explicit placeholders.
8. **Return or publish.** Put the proposed title above the Markdown body. Use the visible sections of the template as they are and omit inapplicable ones. Everything else goes in `<details>` blocks; the template's collapsed sections are examples, so add others as needed. Never invent ticket details, completed work, or media. Create the MR only when the user explicitly asks to open or publish it. Confirm the host and target branch from repository evidence, then return the MR URL.

## Template

```markdown
> **TL;DR** <What changes and why it matters, in one sentence>

> **Blast radius** <🟢 Low / 🟡 Medium / 🟠 High / 🔴 Very high> · <affected surface> · <concrete scope>

## Ticket

[<ticket number> - <ticket title>](<ticket URL>)

## Key changes

- [x] <Concrete behavior confirmed by the diff>

<One line, only if a reviewer must act: breaking change, manual step, untested risk>

<details>
<summary>Why and root cause</summary>

**Root cause** <For fixes, the code path and decision that caused the bug.>

<Only the context needed to understand the change.>

</details>

<details>
<summary>Decisions and open points</summary>

- **Deliberate** <Choice a human explicitly made, per what source, and its consequence>
- **Open** <Choice made during implementation without explicit sign-off, and its consequence>

</details>

<details open>
<summary>Preview</summary>

### Before

[Before screenshot]

### After

[After screenshot]

</details>
```

Leave a blank line after each `</summary>` line and before `</details>`, and do not indent the content, so the Markdown inside renders. Keep summary text plain and named after its content. For a recording, replace the Before and After subsections with `### Screen recording` and `[Screen recording]`.
