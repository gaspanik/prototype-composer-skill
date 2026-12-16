# prototype-composer — Wire Existing Screens into a Figma Prototype

Register this skill in Figma's custom skill feature, select your screens, and run it from the chat. It inspects the buttons, links, and navigation, proposes where each one should go and how it should move, and writes only the connections you approve.

---

## What this is

Turning finished screens into a clickable prototype is mostly repetitive wiring, and it's easy to leave a button that goes nowhere or a screen with no way back.

`prototype-composer` reads the screens you already have, proposes the wiring as one numbered table with a confidence level for each row, and leaves anything it can't resolve unconnected. It never invents a destination, and it doesn't create or redesign screens.

---

## Scope

- **Selection or URL.** Select frames or sections, or give Figma URLs. If the target is unclear, it asks which screens to use.
- **Platform-aware transitions.** It classifies the screens as app, website, or mixed, and picks transitions to match (for example, push from the right for list to detail in an app, dissolve or instant on a website).
- **Proposal first.** Each row shows the screen, source control, trigger, destination, transition, confidence (High / Medium / Low), and any existing behavior. Nothing is written before you approve.
- **Existing interactions are respected.** Unrelated actions are preserved, and conflicts are asked about separately.
- **Verified results.** After wiring it reads the saved interactions back and reports unresolved controls and unintended dead ends. It says so when presentation playback was not tested.
- **Optional app preview.** For app screens, it can duplicate the page and fix the header and tab bar, optionally adding a status bar and home indicator. The original page is left untouched by the preview work.

---

## Requirements

- **Figma (Design Agent / custom skill feature)**. No external MCP servers or API keys required — register `SKILL.md` as a custom skill and it runs.
- Works standalone. It has no companion skills.

---

## Repo structure

```
skills/
  prototype-composer/
    SKILL.md          — skill definition to register in Figma's custom skill feature
    LICENSE
```

---

## Getting started

**Once published on Figma Community**, you'll be able to add this skill directly from the [AI Skills library](https://www.figma.com/community/ai-skills) — no download needed. Until then, register it from source:

```bash
git clone https://github.com/gaspanik/prototype-composer-skill
```

**1. Register `skills/prototype-composer/SKILL.md`** in Figma's custom skill feature.

**2. Select the screens you want to connect, then run it from the chat.**

```
/prototype-composer
```

```
Wire up the buttons on these screens
```

```
この画面をつないでプロトタイプにして
```

The skill replies in your language, so a Japanese prompt gets Japanese questions and a Japanese summary.

---

## How a session goes

```
Select screens (or give Figma URLs)
      │
      ▼
Inspect screens, existing interactions, and starting points (read-only)
      │
      ▼
Classify platform → identify controls → propose destinations
      │
      ▼
Numbered table → you choose which rows to wire
      │
      ▼
Wire approved rows → read back and report
      │
      ▼
(App screens only, optional) preview on a duplicate page
```

---

## Part of a larger set

This skill is part of the Figma-agent skills bundled in **KMRVID Figma Skills** — covering AI-slop-resistant page generation, multi-layout-pattern exploration, layer cleanup, contrast/accessibility checks, tokenization, component audits, ALT text suggestions, and more: [kmrvidskills.dev/en/figma/](https://kmrvidskills.dev/en/figma/)

---

Built by [Masaaki Komori](https://gaspanik.com) - [@cipher](https://x.com/cipher) · Skill for [Figma](https://www.figma.com/)
