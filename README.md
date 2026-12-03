<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Context-Aware Design Portfolio">
</p>

<h1 align="center">Context-Aware Design Portfolio</h1>

<p align="center"><b>Shipped work. Hard numbers. A design agent built to carry the look.</b></p>

<p align="center">Context-aware frontend and agentic engineering: the work, the design patterns behind it,<br>and Ana, the design agent built to carry them across projects.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Lighthouse-99%20%C2%B7%20100%20%C2%B7%20100%20%C2%B7%20100-7f8cff?style=for-the-badge&labelColor=1e2142" alt="Lighthouse 99 / 100 / 100 / 100">
  <img src="https://img.shields.io/badge/Tests-50%20Vitest%20%2B%2024%20Playwright-7f8cff?style=for-the-badge&labelColor=1e2142" alt="Tests: 50 Vitest + 24 Playwright">
  <img src="https://img.shields.io/badge/Agent-Claude%20Code-7f8cff?style=for-the-badge&labelColor=1e2142" alt="Agent: Claude Code">
  <br>
  <img src="https://img.shields.io/badge/Stack-Next.js%20%C2%B7%20TypeScript%20%C2%B7%20React-5b67d8?style=for-the-badge&labelColor=1e2142" alt="Stack: Next.js, TypeScript, React">
  <img src="https://img.shields.io/badge/CSS-Sanitizer--proof-5b67d8?style=for-the-badge&labelColor=1e2142" alt="CSS: sanitizer-proof">
  <img src="https://img.shields.io/badge/Status-Active-5b67d8?style=for-the-badge&labelColor=1e2142" alt="Status: Active">
</p>

<p align="center">
  <a href="#showcase"><b>Showcase</b></a> ·
  <a href="#the-work"><b>The Work</b></a> ·
  <a href="ana/README.md"><b>Ana</b></a> ·
  <a href="#design-system"><b>Design System</b></a> ·
  <a href="#how-its-built"><b>How It's Built</b></a>
</p>

## Showcase

<p align="center">
  <img src="assets/screenshots/eidolon-journal-desktop.jpg" width="100%" alt="Eidolon journal: a Honkai: Star Rail eidolon screen built in pure CSS on Dreamwidth">
</p>

<p align="center"><b>The eidolon journal.</b> A Honkai: Star Rail eidolon screen, built in pure CSS through Dreamwidth's sanitizer:<br>clip-path shards traced from the game, a radio + <code>:checked</code> state machine for the story panels, and no JavaScript.</p>

<table>
  <tr>
    <td width="72%" align="center"><img src="assets/screenshots/eidolon-journal-open.jpg" alt="An eidolon opened: its shard lights up in color and its story panel opens"><br><b>Click an eidolon.</b> Its shard lights up in color and its story opens.</td>
    <td width="28%" align="center"><img src="assets/screenshots/eidolon-journal-mobile.jpg" width="190" alt="The same screen on a phone: the fan re-forms as a flower"><br><b>On a phone.</b> The fan re-forms as a flower.</td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="assets/screenshots/dw-css-docs.jpg" width="520" alt="Dreamwidth HTML and CSS: what actually works and why"><br><b>The research behind it.</b> <a href="https://dw-css-documentation.vercel.app">Dreamwidth HTML &amp; CSS: what actually works and why</a>, checked against Dreamwidth's source code.</td>
  </tr>
</table>

## The Work

<p align="center">
  <a href="ana/README.md"><img src="assets/card-ana.svg" width="100%" alt="Ana: builds from the reference, never the template. Audit, Feature, Debug modes, scope-aware model routing, renders and compares."></a>
</p>
<p align="center">
  <img src="assets/card-carehive.svg" width="49%" alt="CareHive: Lighthouse 99 / 100 / 100 / 100, up from 70 / 83 / 96 / 91">
  <img src="assets/card-dance-chives.svg" width="49%" alt="Dance Chives: 400+ dead lines cut, UI features owned end-to-end">
  <img src="assets/card-hashle.svg" width="49%" alt="Hashle: 50 Vitest + 24 Playwright tests">
  <img src="assets/card-dreamwidth.svg" width="49%" alt="Dreamwidth: Perl sanitizer traced, Python validator published">
</p>

| Project | What shipped |
|---|---|
| **[Ana](ana/README.md)** | A context-aware UI/UX agent for Claude Code. Orchestrator + subagent architecture with Audit, Feature, and Debug modes and scope-aware model routing. Rebuilt in December 2026 into an any-stack design agent that builds from a named reference and renders and compares before showing anything. |
| **CareHive** | Sole engineer on a pre-seed startup's frontend rebuild. A video hero pipeline (FFmpeg, AWS S3, CloudFront) cut media size **~50%** and took Lighthouse from 70/83/96/91 to **99/100/100/100**. |
| **Dance Chives** | Owned UI features end-to-end in Next.js/TypeScript with the founder: an optimistic-UI "save events" system, a reporting modal, and an image background tool. Removed **400+ lines** of dead code. |
| **Hashle** | **50 Vitest tests** including axe-core accessibility checks, **24 Playwright E2E tests** across Chromium, Firefox, and WebKit, and **100/100 Lighthouse** on Performance and Accessibility. |
| **Dreamwidth** | Open source. Traced why modern CSS breaks on the platform to its Perl sanitizers and published cited reference docs, plus a Python validator that mirrors the CSS cleaner's rules. |

## Design System

<p align="center">
  <img src="assets/design-system.svg" width="100%" alt="Design system: eidolon indigo #1e2142, lavender white #e8e4ee, glow blue; display, section and label type sizes above a 16 to 17px body">
</p>

| Pattern | The rule |
|---|---|
| **Context decides the look** | A reading page is calm. A game-themed journal is a game screen. A portfolio is dense and motion-led. No default look, and nothing that could belong to anyone. |
| **Commit to the bit** | Go all the way into the concept. Never water it down to safe or plain. |
| **Scaffolded, cascading headers** | A big display title, then section heads, then labels, then body: every level clearly bigger than the one below it. |
| **Glow, used with intent** | Soft, layered, ambient light on text, rings and frames, never harsh. |

<details>
<summary><b>All the patterns</b></summary>
<br>

- **A label is always bigger than the text under it.** No small-caps kicker labels over bigger values.
- **Real variance in type size.** 40px+ display titles, clear section heads, a readable 16–17px body.
- **Strong, not chunky.** Delicate and strong at once.
- **A clean reading interior** with color and glow framing it.
- **No jank.** No boxed sidebars, no noisy textures, no cramped rectangles.
- **References are explicit.** Every visual decision names the reference it comes from.

Full list: [design/patterns.md](design/patterns.md)
</details>

## How It's Built

<table>
  <tr>
    <td width="50%" valign="top"><h3>Spec first</h3>Every project has a SPEC: intent, constraints, acceptance checks. Nothing is "done" until the checks pass.</td>
    <td width="50%" valign="top"><h3>Small slices</h3>One layer per pass, reviewed before the next.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><h3>Agents with guardrails</h3>Deterministic checks are kept separate from judgment calls, and agent behavior is tested by an eval harness, not trusted.</td>
    <td width="50%" valign="top"><h3>Context-first everything</h3>No default look.</td>
  </tr>
</table>

<details>
<summary><b>Under the hood</b></summary>
<br>

> A headless eval harness runs each case as a fresh Claude Code session and grades two things: the **trail** (which files were opened, in what order) and the **edited files** themselves.

> She works in any stack: plain HTML/CSS, CSS Modules, Tailwind, CSS-in-JS, even Dreamwidth's inline-style-only sanitizer. The stack is how the look gets expressed, never what decides it.

| Path | What's inside |
|---|---|
| [`ana/`](ana/README.md) | How Ana works: authority order, taste memory, render-and-compare, and the eval harness that tests her |
| [`design/`](design/patterns.md) | The design patterns: the rules Ana designs by |
| [`case-studies/`](case-studies/README.md) | The shipped work these patterns come from |
| [`SPEC.md`](SPEC.md) | Intent, constraints, acceptance checks |
</details>

<br>

<p align="center"><sub>No app code and no deployed site, by design (see <a href="SPEC.md">SPEC</a>). Artwork is SVG set in Cormorant Garamond (<a href="assets/fonts/OFL.txt">SIL Open Font License</a>).</sub></p>
