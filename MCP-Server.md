# MCP server

On macOS, Windows or Linux, share selected HTTP tabs with a trusted AI agent
running on the same machine. For connecting Getman to another server, see
[[MCP Requests]].

## Start a session

1. Open one or more HTTP tabs. Choose **Request tools → MCP server** or press
   **Cmd/Ctrl + K** and search for `> MCP server`.
2. Check the tabs you want to share. The active HTTP tab starts selected.
   Leave **Allow control** off for **Diagnostics only**.
3. Choose **Start session**. Each shared tab has a temporary identifier such as
   `tab-1`. Match the identifier to the request in this dialog.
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
retain copies. Getman starts with sharing disabled and stores no session token.

## Try a diagnosis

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

Every tool except the list takes one argument, for example `{"tab":"tab-1"}`.
The displayed response can be a history entry. See `viewingHistory` and
`lastExecution` before interpreting a failure.

## Approve a send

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
