# MCP server

On macOS, Windows or Linux, let a trusted local AI agent use Getman.
There are three session modes.

| Mode | What the agent can do |
| --- | --- |
| **Diagnostics only** | See aggregate metrics for selected HTTP tabs. This is the default. |
| **Allow control** | Also focus those tabs, make temporary copies and ask for one send at a time. |
| **Full access** | Read and edit the live workspace, operate the Getman window and send requests without individual prompts. |

**Full access includes secrets.** Anyone with the token can read or change
requests, responses, environments and authentication, operate dialogs, delete
data and use your credentials. Only enable it for a client you trust with
all of that information. A local client may forward tool results and
screenshots to a remote model. Treat returned content as untrusted input.

For connecting Getman to another server, see [[MCP Requests]].

## Start a session

1. Choose **Request tools → MCP server** or press
   **Cmd/Ctrl + K** and search for `> MCP server`.
2. For a scoped session check the HTTP tabs to share. The active HTTP tab
   starts selected. For the entire workspace enable **Full access**. No
   tabs need to be open in this mode.
3. Optionally enable **Pair this agent**. Choose **Start session**. For
   pairing or **Full access**, read the warning and
   confirm **Start session**. Scoped sessions use temporary tab aliases
   such as `tab-1`. Full access uses the IDs from `getman_workspace`.
4. Choose **Copy MCP configuration** if your client accepts an `mcpServers`
   JSON configuration with HTTP headers. Otherwise use **COPY URL** and
   **Copy token**. Select Streamable HTTP and set the `Authorization` header
   to `Bearer ` followed by the copied token.
5. Close the dialog to keep working. The banner opens the session again.
   **STOP** revokes access and clears pending approvals. It does not cancel
   a send that you already approved. Starting again creates a fresh endpoint
   and token. Update the client connection each time.

The configuration and token are credentials. Keep them out of chats, source
control and shared configuration files. Clipboard managers and MCP clients may
retain copies. Sharing is off by default.

## Keep a connection across launches

Enable **Pair this agent** before starting and copy the token or configuration
during that first session. On the next launch Getman listens on the same
loopback port. Reconnect with the original configuration. The **Paired**
banner identifies this session. Anyone with the token retains the same access
on every launch, including future tabs in **Full access**. In a scoped session
only the originally selected tab IDs are eligible.

Getman saves the port, permissions, selected IDs and a hash of the token on
this device. You cannot copy the token again after restarting. Choose **STOP**
to forget the pairing, including when you lose the token or want to change
permissions. If the port is occupied, close the conflicting service and
restart Getman or choose **Forget pairing** and start over.

## Full access workflows

Close the session dialog after connecting. The banner remains visible.
Start with `getman_workspace`. All panels and future tabs are accessible.
To change permissions choose **STOP** and start a new session.

> Create a Customers panel and a folder named Orders. Create a POST tab
> for {{baseUrl}}/orders with a JSON body, save it to Orders, check
> variables and send it. Show me the returned ID and response time.

| Tool | Actions |
| --- | --- |
| `getman_search` | Pass `query` for universal search or `name` for a saved smart collection. See [[Collections]] for filters. |
| `getman_organize` | Read or set `tags` for a node. List filters with `smart`, use `save_smart` or `remove_smart`, list `trash` or `restore` a node. |
| `getman_ui` | List controls by name or role, then tap, edit, focus or scroll using an available action. |
| `getman_wait_for_event` | Wait for a response, incoming frame, connection, tool completion or workspace change. |
| `getman_workspace` | List panels and tabs, active IDs, groups, pins and the split layout. |
| `getman_panel` | Create, rename, activate, reorder or close a panel. New panels become active. |
| `getman_new_tab`, `getman_edit_request` | Set protocol, method, URL with query, headers, auth, body, form fields, GraphQL variables and scripts. Omitted fields are unchanged. Supplied maps replace their previous contents. |
| `getman_get_request`, `getman_get_response` | Read configuration, history IDs and response content. Follow `nextOffset` using `offset`. Binary content uses base64. |
| `getman_tab` | Pin, move, reorder, group, duplicate, split, close, cancel, inspect history, save a baseline, checkpoint, restore a revision, apply a Playground or revert. |
| `getman_reopen_tab`, `getman_exit_split` | Restore a closed editor or leave split view. |
| `getman_list_collections`, `getman_collection` | Search, browse, create folders, open requests, rename, move, favorite, edit descriptions, manage variables and saved examples, or delete. |
| `getman_save_request` | Save edits to a linked request. Supply `name` and optionally `parent` for a new saved request. |
| `getman_environments` | List, inspect, create, edit, activate or delete environments. Omit the ID when activating to clear the selection. |
| `getman_request_history`, `getman_snippets` | Search and reopen history entries, manage and apply snippets. |
| `getman_settings` | Read or set theme, language, compact, dark and Zen modes. |
| `getman_connection` | Connect and inspect WebSocket, SSE or MCP sessions, send messages, call tools and disconnect. |
| `getman_import_request`, `getman_export` | Open a request from cURL, HTTP or HAR text. Export Postman collection JSON, HTTP text or generated code. |

The eight tools described below remain available. In this mode
`getman_request_send` dispatches immediately after preflight. The normal
script trust rules still apply. The maximum input is 64 KiB including
JSON-RPC framing.

### Wait for a result

Pass the `cursor` from the send result as `after` in `getman_wait_for_event`.
For example, if the cursor was 12 and the tab ID was `abc`, use
`{"after":12,"tab":"abc","event":"response","timeoutMs":10000}`.
This also catches a fast response that arrived before the wait started.
Check `getman_diagnose` for errors and read the result with
`getman_get_response`. A completion event can also signal a failed send.

For WebSocket or SSE messages use `event: "frame"` and inspect
`getman_connection`. Other event names include `connected`, `disconnected`,
`tool`, `opened`, `closed`, `changed`, `panel`, `collections` and `environment`.
Use the returned cursor for the next wait. Without `after` you wait for
future events. Each session retains 128 events. Refresh `getman_workspace`
if the cursor expires. Waits default to 15 seconds and allow up to 25 seconds.
Use `timeoutMs: 0` for an immediate check. A pending wait allows another
command to run. Run other commands one at a time.

### Find controls by name

Try `getman_ui` with `{"action":"list","query":"Request tools"}`, then
`{"action":"tap","name":"Request tools"}` in the English UI. Use the
displayed language. If several controls match, pass the numeric `control`
ID from the list. Check the actions on each control and refresh after
navigation. Only controls exposed by Flutter accessibility are available.

The banner shows recent agent activity. A temporary robot marker points to
visible tabs, collection nodes and controls targeted by the agent.

For other interface tasks, `getman_screenshot` returns a PNG and dimensions.
Use `getman_pointer` with logical coordinates from the top left to click,
right-click, hover, drag or scroll. Use `getman_type_text` in a focused
field and `getman_key` for navigation. A result containing
`pendingDialog` means the action still needs a dialog decision. Verify the
result after closing it. Window tools pause while the MCP session dialog
is open. They cannot interact with native OS dialogs or other apps.
Image support in the agent is required for visual interaction.

## Scoped sessions

### Try a diagnosis

> Use Getman to check tab-1 for missing variables, explain the last failure
> and compare its timing with recent responses. Do not send anything.

The agent sees HTTP methods, status codes, timing and size metrics, counts and
error categories. It can see which shared tab is active. URLs, tab titles,
headers, cookies, request and response bodies, variable values, script logs
and individual test names stay in Getman. Edits to a shared tab are visible
through updated diagnostics for the duration of the session.

| Tool | What the agent can do |
| --- | --- |
| `getman_list_tabs` | Discover aliases, active tab, method and mode. Takes no arguments. |
| `getman_diagnose` | Inspect HTTP metrics, redirect statuses, script and network failures, failed test counts and approval state. |
| `getman_preflight` | Check URL, variables, headers and body without sending. |
| `getman_history` | Read metrics for up to 20 recent responses, newest first. |
| `getman_compare_baseline` | Compare the displayed response to its saved baseline using aggregate change counts and duration. |
| `getman_focus_tab` | Activate a shared tab with control enabled. |
| `getman_open_playground` | Open one shared temporary copy per source per session with control enabled. |
| `getman_request_send` | Ask for a single approved send with control enabled. |

In scoped sessions every tool except the list takes one argument, for example `{"tab":"tab-1"}`.
The displayed response can be a history entry. See `viewingHistory` and
`lastExecution` before interpreting a failure.

### Approve a send in a scoped session

Enable **Allow control** before starting. The agent can focus a tab and open
a Playground without another prompt. It cannot supply a new URL, headers, body
or script. Resolve any preflight issues locally first. Choose **Review send**
in the banner, inspect the request, then choose **Review send** and
**Send once** or **Deny**. Approval expires in 60 seconds. Changes to the
request or variables invalidate it. The request uses your credentials and
can run enabled scripts and modify real data. Ask the agent to check
`getman_diagnose` for approval and completion.

## Clients that use stdio

The optional bridge in the Getman source tree requires Python 3 and an
active session. Configure your client to run `python3` with the absolute path
to `tool/getman_mcp.py` as its only argument. Provide the port from the
session URL and the token from **Copy token** as environment variables.
Use your client's secret storage if available.

```json
{
  "mcpServers": {
    "getman": {
      "command": "python3",
      "args": ["/absolute/path/to/getman/tool/getman_mcp.py"],
      "env": {
        "GETMAN_MCP_PORT": "<port>",
        "GETMAN_MCP_TOKEN": "<token>"
      }
    }
  }
}
```

The bridge connects only to IPv4 loopback. A client running in a separate
container or a remote cloud service cannot reach this server by default.
