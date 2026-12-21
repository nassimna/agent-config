# Playwright Extension command reference

Captured from the configured MCP client for @playwright/mcp 0.0.88.
Use the live tool schema if it differs. Signatures use TypeScript notation.
Pass a JSON object. A question mark marks optional arguments.

```ts
browser_click { button?: "left" | "right" | "middle"; doubleClick?: boolean; element?: string; modifiers?: Array<"Alt" | "Control" | "ControlOrMeta" | "Meta" | "Shift">; target: string; }
browser_close {}
browser_console_messages { all?: boolean; filename?: string; level: "error" | "warning" | "info" | "debug"; }
browser_drag { endElement?: string; endTarget: string; startElement?: string; startTarget: string; }
browser_drop { data?: { [key: string]: string; }; element?: string; paths?: Array<string>; target: string; }
browser_emulate_media { colorScheme?: "light" | "dark" | null; contrast?: "more" | "no-preference" | null; forcedColors?: "active" | "none" | null; media?: "screen" | "print" | null; reducedMotion?: "reduce" | "no-preference" | null; }
browser_evaluate { element?: string; filename?: string; format?: "json" | "string" | "default"; function: string; target?: string; }
browser_file_upload { paths?: Array<string>; }
browser_fill_form { fields: Array<{ element?: string; name: string; target: string; type: "textbox" | "checkbox" | "radio" | "combobox" | "slider"; value: string; }>; }
browser_find { filename?: string; maxResults?: number; regex?: string; text?: string; }
browser_handle_dialog { accept: boolean; promptText?: string; }
browser_hover { element?: string; target: string; }
browser_navigate { url: string; }
browser_navigate_back {}
browser_network_request { filename?: string; index: number; part?: "request-headers" | "request-body" | "response-headers" | "response-body"; }
browser_network_requests { all?: boolean; filename?: string; filter?: string; static: boolean; }
browser_press_key { key: string; }
browser_resize { height: number; width: number; }
browser_run_code_unsafe { code?: string; filename?: string; }
browser_select_option { element?: string; target: string; values: Array<string>; }
browser_snapshot { boxes?: boolean; depth?: number; filename?: string; target?: string; }
browser_tabs { action: "list" | "new" | "close" | "select"; index?: number; isolatedContext?: string; url?: string; }
browser_take_screenshot { element?: string; filename?: string; fullPage?: boolean; omitBackground?: boolean; scale: "css" | "device"; target?: string; type?: "png" | "jpeg" | "webp"; }
browser_type { element?: string; slowly?: boolean; submit?: boolean; target: string; text: string; }
browser_wait_for { text?: string; textGone?: string; time?: number; }
```

## Examples

Each line shows one tool and its arguments. Replace sample URLs, refs and
indices with values from the current task. These are independent examples.

```text
browser_navigate {"url":"https://example.org/"}
browser_find {"text":"Search","maxResults":3}
browser_find {"regex":"/failed|unavailable/i"}
browser_snapshot {"depth":4}
browser_type {"target":"e5","text":"invoice","submit":false}
browser_click {"target":"e7","element":"Search button"}
browser_wait_for {"textGone":"Loading","time":10}
browser_fill_form {"fields":[{"name":"Include archived","target":"e9","type":"checkbox","value":"true"}]}
browser_select_option {"target":"e11","values":["Open"]}
browser_press_key {"key":"Escape"}
browser_take_screenshot {"target":"e12","scale":"css","type":"png"}
browser_console_messages {"level":"error"}
browser_network_requests {"static":false,"filter":"/api/search"}
browser_network_request {"index":3,"part":"response-body"}
browser_tabs {"action":"new","url":"https://example.org/"}
browser_tabs {"action":"select","index":1}
browser_tabs {"action":"close","index":1}
```

## Argument details

- Use either `text` or `regex` with find. Plain text ignores case.
  For waits, `time` is seconds (maximum 30). Supplying both text conditions
  waits for **either**. Verify the actual outcome separately.
- Form values are strings, even for checkboxes. Use the option label for a
  combobox. A keypress, upload, click or field change can submit or autosave.
  Check the intended effect and authorization first.
- A screenshot takes either a target or a full page. Crop to relevant content.
  Keep personal data, headers, and unrelated requests out of shared evidence.
- Request numbers come from the network list. Tab indices come from the
  session's tab list and may shift after a close. `isolatedContext` creates
  a separate cookie context. Omit it for the signed-in profile.
- `browser_close` affects the whole session. Use per-tab cleanup instead.
  `browser_run_code_unsafe` can execute host code. Prefer scoped tools for
  page work. No browser command overrides the user's permissions.

## Launcher settings

The local launcher sets `--extension`, `--background`, `--profile-dir-name`
and `--session-name`. These are process options, never tool arguments.
Background mode leaves Chrome's current tab active. Selecting a tab changes
the MCP target and does not guarantee foreground focus. Leave the token
in the configured credential store.
