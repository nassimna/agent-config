---
name: my-chrome
description: Use Playwright Extension for “my Chrome” or tasks requiring Nassim’s signed-in browser. For automated tests and routine UI validation, use isolated agent-browser unless he explicitly requests his Chrome.
---

# My Chrome

Use the configured `playwright-extension` MCP server. If unavailable, report
that gap before switching profiles. A signed-in session grants no additional
permission to send, publish, or change data.

- Keep Chrome in the background. If Chrome is closed, ask before launching
  a focused window. Let the launcher name the group from the T3 thread
  title or, failing that, the working folder.
- On a fresh connection, use `browser_navigate` for the first URL. This
  reuses the initial `about:blank`. On an existing connection, check which
  tab is selected before navigating. Preserve tabs you didn't open.
- When Nassim asks to see results, show the relevant content in chat.
  For interaction or review, tell him the group, tab title, and next action.
  Background mode ignores Playwright focus requests. Bring only that tab
  forward if requested and supported.
- On completion or failure, close the tabs you opened, including the initial
  blank, except those requested or needed for handoff. Check the final
  `browser_tabs` close response. Listing tabs after closing the last one
  creates another blank tab.
