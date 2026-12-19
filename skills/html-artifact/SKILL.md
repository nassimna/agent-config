---
name: html-artifact
description: Create portable HTML artifacts for plans, design explorations, code explainers, and reviews. Use by default for PRDs and reviews of how a product, feature, or business rule should work. Match the app’s design system. Also use for requested HTML artifacts or visual documents with diagrams and mockups. Sync to Folio unless local-only. Honor requested formats. Do not build or deploy a production app to deliver a document.
---

# HTML Artifact

Turn the user's material into a browser-readable document that helps them inspect decisions and give useful feedback. Match the artifact to the task; a short plan does not need a dashboard.

## Source and approach

Inspired by Thariq Shihipar's May 20, 2026 Anthropic article, [Using Claude Code: The unreasonable effectiveness of HTML](https://claude.com/blog/using-claude-code-the-unreasonable-effectiveness-of-html).

The article advocates visual documents for exploring alternatives, developing specifications, and carrying context into implementation and verification. Use mockups, diagrams, relevant code, and optional controls where they improve review. Related pages can preserve exploration alongside the selected plan. Editable artifacts should export the reader's choices back into usable text.

The practical delivery and validation guidance below adapts that approach for this environment; it is not a claim that the article prescribes these rules.

## Establish the content

Read the supplied material and relevant code before describing current behavior. Preserve the user's scope, constraints, decisions, and unresolved questions when converting an existing plan. Distinguish observed facts, proposals, assumptions, and illustrative examples. Cite sources near claims and identify inspected files or revisions when useful.

Choose the smallest useful deliverable: one HTML file by default, or linked pages when separate explorations and a final plan genuinely need their own space. Follow workspace artifact-location rules and reuse the current conversation's folder. Do not create a framework project for a document.

## Make a plan reviewable

For implementation planning, cover what the reader needs to decide and what a later implementer needs to execute:

- Problem, intended outcome, scope, and constraints.
- Current behavior and proposed behavior, with a concrete example where useful.
- Alternatives and tradeoffs when a decision remains open.
- Relevant interface mockups, architecture or data-flow diagrams, and short code or contract examples.
- Ordered implementation steps, dependencies, affected components, and acceptance checks.
- Material risks, open questions, and migration or rollback considerations when applicable.

Scale these elements to the task rather than forcing every heading. Label mockups and proposed snippets clearly. Never imply a prototype is connected to a real backend. Keep the plan actionable as text so another agent can read the HTML source and recover the decisions without operating the UI. Planning alone does not authorize implementation.

## Product decisions and app styling

For an interactive PRD, explain the goal in plain language. Let the reader try
the relevant journey, vary a meaningful scenario, see the consequences, and
approve or request changes. Connect decisions to acceptance checks and available
evidence with stable IDs. Label simulations and missing evidence. Reopen changed
decisions and flag affected results for rechecking. Scale the flow to the task.

For any artifact about an existing app, inspect the relevant screens, design
tokens, and shared components first. Match the app’s colors, typography, spacing,
icons, components, states, and responsive behavior. Recreate customer-facing
flows faithfully. Keep review controls visually distinct and on brand. If
references are incomplete, identify approximations. For a new app without a
design system, establish a visual direction before building the prototype.

Scope product styles inside the artifact so T3 Code or another host cannot
recolor the app or change its typography. Use the app’s own theme modes across
inline, standalone, and Folio views. Respect the host’s outer frame. If inline
constraints prevent a faithful match, use the standalone or Folio view as the
visual reference and explain the difference. Compare the result with the app
at representative desktop and phone widths.

## Build the document

Prefer self-contained HTML with inline CSS, inline SVG, and only the JavaScript needed for useful interactions. Avoid external fonts, CDNs, and runtime fetches by default so the file remains portable. Use relative paths when supporting assets are necessary.

Use semantic headings, readable typography, and a clear reading order. Add anchor navigation for long documents; use tables for comparisons and diagrams for relationships. Keep code in escaped `pre`/`code` blocks, never executable script tags. Ensure narrow-screen layouts, keyboard access, visible focus, sufficient contrast, and readable diagram labels. Keep essential content available without JavaScript and include print styles that reveal collapsed or tabbed content.

## Visual quality

Every artifact should look deliberately designed, including audits and technical
reports. Choose a restrained palette, clear type hierarchy and consistent spacing
that suit the content; avoid a wall of dense tables or unstyled browser defaults.

- Standalone and Folio pages need a centered reading area with a sensible maximum
  width, 24–40px desktop page gutters and 16–20px phone gutters. Leave 24–40px
  between sections and 16–24px inside panels; text must never touch a panel edge.
- Use readable body text (usually 14–16px, line-height 1.5–1.7), shorter prose
  lines and enough space around headings, figures and captions. Compact means
  economical, not cramped. Give table cells 12–16px padding and clear row grouping.
- On phones, turn wide comparisons into stacked entries or scroll only the table
  region. Long paths and labels must wrap without widening the whole page.
- Use visual emphasis to guide decisions: a brief lead, clear evidence/status
  labels, and relevant diagrams or screenshots. Do not add decorative metrics,
  gradients, repeated cards or controls just to make a report seem sophisticated.
- For artifacts without an app design system or chosen visual direction, match
  the host theme inline and provide a portable light/dark palette offline.

When the native inline renderer requires a transparent background and zero outer
padding, keep that outer frame flush and put breathing room inside the content
sections or panels. Keep a separate portable layout with page gutters for Folio;
the inline host's framing rules must not make the hosted page edge-to-edge.

Use controls only when they aid a real decision. For editable selections or parameters, offer a copy/export action containing the current choices and enough context for a follow-up prompt. Provide selectable text if clipboard access fails. Explain whether edits persist; never imply changes update project files or external systems.

## Verify and deliver

Open the actual file in the available built-in browser, otherwise use agent-browser. Inspect desktop and narrow-screen rendering, exercise navigation and every added interaction, and check for overflow, clipped labels, broken links, missing assets, and console errors. Check print rendering when print support matters. Capture readable final-state screenshots and provide evidence the user can open. If browser verification is blocked, state what remains unverified.

Judge the final screenshots, not just the CSS: check visible gutters, panel and
table padding, heading rhythm, text density and contrast at desktop and phone
widths. Preview both the inline version and the actual portable/Folio version
when delivering both; fix cramped or visually unfinished layouts before upload.

Deliver the canonical Folio URL as the review link. Inline previews or attachments may accompany it. Keep the local HTML as the editable source. If Folio sync fails, report the failure and the previous hosted revision accurately; a local preview alone does not complete hosted delivery. Follow environment procedures before starting any preview service. This user's configured default is private Folio delivery: after each completed revision, use [preserve-html-artifact](../preserve-html-artifact/SKILL.md) to upload or update the artifact and return its canonical live URL in chat. Pass the current project, thread ID and readable thread title. Preserve the uploader manifest so revisions keep the same artifact ID and URL. Private links ask the user to sign in. Explicit local-only/no-upload requests take precedence; public sharing still requires explicit intent. Commit, push, separate site deployment, and uploads to other services require their own authorization.

Briefly report what the artifact contains, what was checked, and any unresolved decisions. When implementation or verification is subsequently requested, read the approved artifact and its linked context before proceeding.
