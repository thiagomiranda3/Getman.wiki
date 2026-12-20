# Settings

Open the **SETTINGS** dialog using the gear at the bottom of the side menu. Settings
are organized into five tabs across the top — **GENERAL**, **APPEARANCE**,
**NETWORK**, **WORKSPACE**, and **SHORTCUTS** — and the dialog opens on
GENERAL. Everything here saves immediately; number fields (limits, timeouts)
apply when you finish editing — press Enter or leave the field — so a
half-typed value never takes effect, and the field snaps to the actual stored
value if what you typed was out of range. On narrow widths the dialog opens
full-screen with the same tabs along the top.

## General

| Setting | Type | Default | What it does |
|---------|------|---------|--------------|
| **LANGUAGE** | dropdown | System default | Choose **English**, **Español**, or **Português**. The interface changes immediately and Getman remembers your choice on this device. |
| **HISTORY LIMIT** | number | 100 | Max [[History]] entries kept; lowering it trims older ones. |
| **SAVE RESPONSE** | toggle | off | Store response bodies in history (not just request metadata). |
| **ALWAYS PRETTIFY LARGE RESPONSES** | toggle | off | Auto-format large [[Responses|response]] bodies. Formatted output over ~3 MB uses a virtualized viewer without syntax highlighting. |
| **RESPONSE HISTORY (PER TAB)** | number | 5 | How many recent responses to keep per tab for [[Responses#response-history-time-travel|time-travel]]. Set to **0** to turn it off (max 50). |
| **SAVE LARGE RESPONSES IN HISTORY** | toggle | on | When off, responses over ~512 KB are kept in history as metadata only (no body), to bound storage. |
| **CHECK FOR UPDATES ON STARTUP** | toggle | on | Check GitHub for a newer version at launch and prompt if one's found. **Desktop only.** See [[Auto-Update]]. |

On first launch, **System default** uses the first supported language in your
system preferences. Regional variants work too, so Brazilian Portuguese and
European Portuguese both use **Português**. If none of your preferred
languages is supported, Getman uses English. Select **System default** again
to follow changes to your system language.

In Spanish, open **CONFIGURACIÓN → GENERAL → IDIOMA** and select **Idioma del sistema**.
In Portuguese, open **CONFIGURAÇÕES → GERAL → IDIOMA** and select **Padrão do sistema**.
The native macOS menu follows the system language at launch.

The General tab also has an **UPDATES** row showing the current version with a
**CHECK FOR UPDATES** button for an on-demand check (desktop only) — see
[[Auto-Update]].

## Appearance

**PREVIEW** shows a sample request and JSON response. Change the theme,
dark mode or compact mode to see the badges, colors, code font and spacing
update immediately. Getman builds the example locally without sending a
request or using your history.

| Setting | Type | Default | What it does |
|---------|------|---------|--------------|
| **DARK MODE** | toggle | off | Light ↔ dark variant of the active theme. |
| **THEME** | dropdown | CLASSIC | Choose one of 18 themes. See the gallery in [[Themes and Appearance]]. |
| **COMPACT MODE** | toggle | off | Denser spacing, smaller fonts/icons. |

## Network

The **NETWORK** tab holds the connection settings below plus the
**Client certificate (mTLS)** and **Cookies** controls. All timeouts are in
**milliseconds**.

| Setting | Type | Default | What it does |
|---------|------|---------|--------------|
| **CONNECT TIMEOUT (ms)** | number | 30000 | Max time to establish a connection. |
| **SEND TIMEOUT (ms)** | number | 30000 | Max time to send the request body. |
| **RECEIVE TIMEOUT (ms)** | number | 60000 | Max time to receive the response. |
| **FOLLOW REDIRECTS** | toggle | on | Follow HTTP 3xx redirects automatically. |
| **MAX REDIRECTS** | number | 5 | Redirect cap (shown when Follow Redirects is on; clamped to ≥ 1). |
| **VERIFY SSL** | toggle | on | Validate TLS certificates. Turn off **only for testing** self-signed/invalid certs. |
| **PROXY (host:port)** | text | — | Route traffic through an HTTP proxy, e.g. `127.0.0.1:8888`. Empty = no proxy. |

When **FOLLOW REDIRECTS** is enabled, authorization and manually entered cookie
headers are removed if the destination changes protocol, hostname, or port.
This includes HTTPS → HTTP redirects and another service on the same hostname.
Cookie-jar cookies are matched again for each destination.

### Client certificate (mTLS)

On desktop, give each HTTPS or WSS destination its own identity. The web
version uses the browser’s certificate settings.

1. In **NETWORK → CLIENT CERTIFICATE (mTLS)**, select **CHOOSE CERT** and
   **CHOOSE KEY** to pick a PEM certificate chain and its PEM private key.
   Enter **KEY PASSPHRASE (optional)** if the key requires one.
2. Select **Assign host**, enter a host such as `api.example.com` or
   `api.example.com:8443`, then choose **SAVE**. Omit the scheme and path.
   The port defaults to 443. Subdomains and other ports need separate entries.
3. Repeat for other destinations. Use the trash icon to remove an assignment.
   **UNDO** restores it for five seconds. **CLEAR** resets the draft.

**Upgrading from a single certificate?** Your previous files stay in the draft.
Choose **Assign host** to activate them. An unassigned draft sends no certificate.

Each HTTP redirect checks the new destination. When assignments exist, enter
the final URL for WebSocket, SSE and MCP connections. A matching certificate
that fails to load stops the connection. Keep the files accessible on this
machine. Getman stores the paths and optional passphrase locally. Workspace
backups omit these settings and the files.

### Cookies

- **MANAGE** — open the [[Cookies|cookie manager]] (inspect/delete per cookie).
- **CLEAR** — empty the whole cookie jar (confirmed).

## Workspace

Use **WORKSPACE** for local backups and Git workspace settings.

- **Workspace settings** — configure a [[Import Export and Git Workspace|git-friendly workspace]] folder (desktop only) that mirrors your collections to readable JSON files.

### Local vault

Choose **Enable on next launch** and confirm your password. On the next
launch, **Unlock** migrates collections, environments and editor metadata
to encrypted storage. **Change vault password** updates the password for
the next launch. See [[Data Privacy and Storage#Local vault|Local vault]]
for the exact scope, browser precautions and recovery limitations.

Choose **Inspect local storage** for record counts and vault coverage.
Before the first restart, the inspector shows the pending activation and
the current protection of each store. After unlocking, check the
**Protected by vault** and **Outside vault** labels. Editor metadata
includes snippets and trash. Open tabs, request journals, history and
cookies stay outside the vault. Physical file sizes include storage
overhead and appear only when available. External Git files appear
separately and are never scanned here.

**CLEAR ALL HISTORY** prompts for confirmation. Choose **CLEAR** to
remove history only. **CANCEL** preserves all records. The inspector
offers no cleanup action for vault keys or pending restores.

### Workspace backup

1. Choose **Create backup** and confirm a password of at least eight characters.
2. Save the encrypted `.getman` file. Keep the password separately. Getman
   cannot recover a forgotten password.
3. On the destination, choose **Restore backup**, select the file, enter its
   password and confirm replacement. Only restore files you trust.
4. Quit and reopen Getman. The restore replaces local data, including changes
   made between confirmation and quitting. Before quitting you can use
   **Cancel pending restore** to keep the current data.

The file includes collections, examples, scripts, environments and secrets,
history, panels, tabs, persisted responses, settings, cookies, learned
JSON field names, request checkpoints, response baselines, tab groups and snippets. Temporary
Playground tabs and Inspector traces are excluded. Save a backup of the
destination first if you need its current data. Git folder access, client certificates, external file contents
and previous script approvals are excluded. Reconnect local files and review
scripts on the new device.

## Other persisted preferences

A few things are saved automatically (no dialog control): the active [[Environments and Variables|environment]], the side-menu width, and the request/response split ratio (both set by dragging — see [[The Interface]]).
