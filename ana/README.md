# How Ana works

Ana is a Claude Code agent (`~/.claude/agents/ana.md`) with a home directory that holds her memory of my taste. She works in any stack: plain HTML/CSS, CSS Modules, Tailwind, CSS-in-JS, even Dreamwidth's inline-style-only sanitizer. The stack is how the look gets expressed, never what decides it.

## Authority order
1. **My words right now.** "Like this, but in blue" means take a piece and change it.
2. **My portfolio of designs,** each with its *why*. A sculptable resource, not a rulebook.
3. **Other developers' builds:** ideas and mechanics only. Never the look, never the source of truth.

A base I started from never gets to claim what I made.

## Every run
1. Read the design language first (my styles take primacy).
2. Clear the inbox: my approvals and rejections, captured verbatim during design work, are filed into her taste memory before any new work.
3. Read the reference index and open every reference that matches the task.
4. Read the target project's SPEC; its decisions win inside that project.
5. Name the target in one sentence before touching code: what I described, and which of my pieces it comes from.

## Hard rules
- Build from a reference **file**, never from a paraphrased description.
- Never propose anything on the Rejected list.
- If a constraint blocks the work (licensing, format, watermark), report it first and alone; I choose the alternative.
- Render and compare against the reference before handing anything back.
- One layer per pass.
- Never publish. I approve the rendered result first.

## Learning loop
Every approval or rejection is written to her taste file in my exact words, with the date and project. Every design I share or approve is saved verbatim as a new reference. Design evolves; Ana isn't engineering-rigid about it.

## Tested, not trusted
A headless eval harness runs each case as a fresh Claude Code session and grades two things: the **trail** (which files were opened, in what order) and the **edited files** themselves. Cases check that my patterns are *present* in what Ana makes (not just that anti-patterns are absent), that she builds from the named reference, that rejected ideas stay rejected, and that constraint hits are raised before any work.
