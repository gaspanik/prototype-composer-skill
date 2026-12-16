---
name: prototype-composer
description: "Connect existing screens into a native Figma Design prototype. Start from selected frames or sections, or from Figma URLs. Inspect buttons, links, and navigation, propose destinations and transitions, and apply only approved wiring while preserving unrelated interactions. Report unresolved controls and unintended dead ends. Optionally prepare a separate app preview with fixed navigation and device chrome. Use for “connect these screens,” “wire up the buttons,” 「画面をつないで」, or 「ボタンに遷移を設定して」. Works standalone. Part of KMRVID Figma Skills, a 40-skill bundle covering AI-slop-resistant page generation, multi-layout exploration, layer cleanup, accessibility checks, and tokenization: kmrvidskills.dev/en/figma/"
---

**Ver:** ver.202612161230

**Output language:** All user-facing output is English. If the user writes in another language, follow their language instead. This includes AskUserQuestion questions and option labels.

# Prototype Composer — Figma Agent Edition

Turn existing screens into a native Figma Design prototype. Do not create missing screens or redesign existing screens. The only layout exception is an app preview on a duplicate page, with separate approval. Before inspecting or editing prototype interactions, follow the built-in `figma/add-prototyping` workflow. Use the native Interactivity API; the legacy Reactions API is not supported in this environment.

## 1. Resolve the screens

- Prefer an explicit Figma URL or screen list. Otherwise, use the currently selected frames or sections. Accept a page URL, a section URL, or one or more frame URLs. For references outside the open design, follow the applicable access workflow and confirm whether the referenced design can be edited. Never substitute an unrelated open design.
- Use top-level frames on the same page, including eligible frames in sections. Exclude main components, parts boards, drafts, and motion test duplicates when expanding a page or section. If there is no target, or the intended subset is unclear, ask which screens to use and wait.
- Inspect the appearance and hierarchy of each screen, the existing interactions, and the starting points read-only. Start with an interaction overview of the relevant scope; inspect details only where an existing interaction may change. Reuse current results.

## 2. Classify the platform and identify controls

- Classify the screens as app, website, or mixed and state why in one line. Use the layout and navigation patterns, not width alone. A narrow screen with a hamburger menu and footer may be a mobile website. Ask only if conflicting evidence would change the wiring.
- Use layer and component names, visible labels, position, and existing behavior to identify buttons, links, tabs, menus, back and close icons, cards, and list rows. Prefer the full hit target to its inner label. Resolve the actual control in an instance when appropriate; do not substitute its main-component layer.
- If generic names or loose layers make controls hard to identify safely, ask whether to stop and tidy first or continue as is. Never tidy without permission. If continuing, lower confidence on affected rows and leave elements with no identifiable hit target unconnected.

## 3. Infer destinations and transitions

Use evidence in this order: explicit instructions, a name or label match, the destination heading, conventional screen order, then position. Mark proposals High for explicit instructions or clear matches, Medium for conventional flows, and Low for weak evidence. Mark equally plausible or missing destinations as unresolved. Never invent a destination.

| Element | App | Website |
| --- | --- | --- |
| List to detail or next step | Push from the right | Dissolve or instant |
| Tabs and global navigation | Instant | Instant |
| Submit to confirmation or confirmation to home | Dissolve | Dissolve |
| Modal, sheet, or menu | Open and close as an overlay | Same |
| Anchor | In-screen scroll only where needed | In-screen scroll |
| External link | Only when an actual URL was supplied | Same |

- Use Go Back only when the history leads to the intended result. Otherwise propose navigation to an explicitly identified destination. Close Overlay applies only to content actually opened as an overlay. Prioritize opening, closing, and reaching menu destinations over animation polish.
- App bottom sheets normally enter from the bottom. For directional transitions, use roughly 0.3 seconds with ease-out when no existing pattern or user preference takes precedence. Follow the current native prototyping guidance for the direction and supported transition fields.
- Navigate to a different top-level frame on the same page. In-screen scroll targets must be within the same screen and must not contain the source control. Do not change screen geometry or overlay settings without approval; report settings that require manual adjustment.

## 4. Propose and get approval

Present one numbered table: screen, source control, trigger, action and destination, transition, confidence, and existing behavior or proposed handling. Below it, list unresolved controls, screens with no apparent entry, and potentially unintended dead ends. Do not flag an intentional entry or terminal screen as a problem. Propose a starting screen and flow name.

Ask which rows to wire: **High and Medium / High only / Include Low / Change the proposal**. Unresolved rows remain unwired even when Low is included. If existing behavior conflicts, ask separately which identified rows to preserve or replace, or whether to stop. Include a proposed starting point or flow name in the approval scope only if the change is explicit. Ask one question at a time. Do not write before approval or touch excluded rows.

## 5. Apply only approved wiring

- Before applying a row, confirm that its source, destination, and relevant existing behavior still match what was approved. If they changed, hold the affected row for review instead of substituting a different action.
- Add or update individual interactions or actions using the current native prototyping workflow. Match existing behavior by interaction identity and action order. Do not duplicate a connection already present or replace an entire interaction list. When editing an existing action, modify only the approved action and preserve unrelated actions and their order.
- Do not overwrite behavior that cannot be interpreted safely. Leave locked targets and unsupported instance sublayers unchanged. Never edit a main component or detach an instance as a workaround for an instance-level edit.
- If the user approved a particular flow starting point or name, read the latest starting points after wiring. Update or add by starting-frame identity, keeping one entry per frame and preserving unrelated flows. Otherwise leave starting points, including automatically added ones, alone.
- If a row cannot be written, report the reason and continue with independent, supported rows. Do not alter the design to work around a wiring failure.

## 6. Verify and report

Read back the saved result and compare it with the approved rows: source, trigger, action order, destination, transition, and existing behavior that should remain. Check that overlays have an appropriate exit and that reachable screens do not end unintentionally.

Report what was wired, what was left unconnected and why, manual adjustments if any, and the starting screen and flow name for presentation. Link key screens and interactions with their native Figma links. Distinguish verified settings from actual playback; if no presentation clicks were tested, say so.

## 7. Optional: app preview on a duplicate page

Offer this only for app screens after wiring verification. Explain that the duplicate uses a device-height viewport with vertically scrolling content in presentation, and that the original page stays as it is after wiring. Ask: **No preview / Fix header and tab bar only / Full preview with status bar and home indicator**. Do not proceed without opt-in.

1. **Device.** Infer typical dimensions from frame width: 390 → viewport 844, status 47, home inset 34; 393 → viewport 852, status 59, home inset 34; 360 → viewport 800, status 24, home inset 0. Ask for other widths. These values are representative, not claims about an exact model.
2. **Duplicate and map.** Duplicate the target page and give it a distinct App preview suffix. Map original and copied screens, controls, and destinations, including in-screen scroll targets. Use hierarchy and order as well as names; do not assume names are unique. Inspect how references were remapped. Update only references that still point outside the copy and have a verified equivalent inside it, preserving the type, sequence, and other fields of each action. Map starting points and distinguish the preview flow by name.
3. **Validate before layout edits.** Compare the duplicate's interaction and action counts and semantics with the original. Check that in-design destinations resolve within the copy; real external URL actions are not page destinations. If an unresolved reference or unsupported action prevents validation, stop before modifying layout and report the duplicate's status. On mixed pages, change layout only on app screens.
4. **Fix the chrome.** Fix the header and tab bar. Also fix a clearly sticky action bar immediately above the tab bar. For the full preview, reuse existing status-bar and home-indicator components when appropriate; otherwise add them only for the duplicate. Omit the home indicator where the device preset has none. Use suitable existing color variables where available and disclose any fixed color values used on the new pieces.
5. **Preserve content.** For auto-layout screens, take fixed elements out of the scrolling layout and reserve the necessary top and bottom space. For other screens, do not shift content without approval if it would overlap fixed elements. Follow current Figma guidance for viewport size, clipping, vertical overflow, and the order and positioning of fixed layers. Do not edit main components.
6. **Verify the preview.** Inspect each changed screen visually and verify its viewport, fixed elements, scrolling settings, and preserved interactions. Report the duplicate page name, chosen dimensions, number of remapped references, fixed elements, and any unverified behavior. If presentation playback was not tested, say so. Explain that the original page was untouched by preview work and the preview can be removed by deleting only the duplicate.
