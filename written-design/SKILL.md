---
name: written-design
description: >-
  Write or refine detailed design documents and technical design proposals that a
  capable builder can plan from. Use when the user asks to write a detailed design,
  implementation design, design doc, technical design proposal, 详细设计文档,
  详细设计方案, or 技术设计方案, including writing up an already discussed approach.
  Covers short designs for small changes and full project designs, with a builder
  check for projects and human approval before implementation.
---

# The Written Design

Use [design-template.md](design-template.md) as the writing reference for new designs and revisions. Read the background checklist for context, then use the relevant sections, guidance, examples and table layouts. The checklist is for the author only. Keep this skill's existing review and approval process.

Deliver one reader-facing Markdown file. Put option comparisons in §2.4, group flows by submodule in §4.3 and include database details in §6 only when relevant. For small changes keep just the relevant points in short prose. Preserve the decisions and implementation latitude listed below regardless of length.

Before review or handoff, remove unused sections, instructions, placeholder values and illustrative data. Check that the contents and requirement references point to retained sections, diagrams and tables render, and no link depends on another template. Use real project references where available.

Write a plain document a talented builder in the domain could plan from without going back to your human partner. Cover:

- intent and the why
- goals, non-goals, anti-goals
- constraints
- approaches (above)
- the parts of the how they decided, as they decided them
- what's left to the builder

For a small change, the short design covers the same points in a line or two each and goes straight to your human partner, without the builder check.

**Where it goes:** in a software repo, `docs/specs/YYYY-MM-DD-<topic>-design.md`, committed. Otherwise, pick a sensible place and say where. Your human partner's preferences override both.

## Builder check (for a project):

dispatch a fresh subagent with [builder-check-prompt.md](builder-check-prompt.md) in this directory. When you tell your human partner you're writing it up, say a reviewer will read it first and you may come back once with a few questions. Don't hand over the document until the check is back. Sort what the builder asks into three piles:

- **Answered already by the conversation or the project:** put the answer in the document.
- **Minor:** a sensible builder could settle it without changing what gets built. Settle it yourself and mark it in the document as your call.
- **Theirs:** only your human partner can answer it, and the answer changes what gets built.

Bring the "theirs" pile in one message, most important first. Update the document with their answers, then hand it over with a short list of the calls you made so they can check those while reading. That's the only round of questions the check produces. Without a subagent tool, read the document as that builder yourself.

**Nothing gets built until your human partner approves the design doc:** the short one for a small change, the full one for a project. Building includes writing product code, scaffolding, installing dependencies, creating projects, and invoking an implementation skill. Reading and exploring are fine.

Two exceptions.

1. If they opted out of the questions, the skill is done and the gate goes with it.
2. A spike they said yes to may be built; it stays labeled throwaway, and keeping what it produced is a new request that comes back through this gate.

## Red Flags

| Thought | Reality |
| --- | --- |
| "I'll offer a menu of what they might want" | Options steer. Ask them to describe it first. |
| "I'll fill in sensible defaults" | Good. Say them out loud. A default they never heard is one they couldn't reject. |
| "I've answered their questions, so I'll write the doc" | Lay out the approaches first, in a message of their own (or, when nothing was open from the start, in your first message's short design). |
| "I should explain the process first" | Ask your question. The process shows itself. |
| "They said 'sounds good' to the idea" | Approval covers what you showed them. A design doc you haven't written isn't approved. |
| "The spike works, I'll keep building on it" | Keeping it is a new request. Back through the gate. |

## Usage notes

“approaches (above)” refers to approaches and tradeoffs discussed with the human partner before drafting. If that discussion has not happened, establish it using the Red Flags guidance above.

For the project builder check, read [builder-check-prompt.md](builder-check-prompt.md) and fill in its domain and document-path placeholders before dispatching the reviewer.
