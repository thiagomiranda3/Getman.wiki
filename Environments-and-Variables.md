# Environments and Variables

Environments let you reuse values (`API_HOST`, `TOKEN`, …) across requests and
switch between setups (dev / staging / prod) in one click.

## Import a .env file

Open the destination environment and choose **Import .env** beside
**VARIABLES**. Pick a UTF-8 file up to 1 MiB. On macOS, press
**Command + Shift + .** in the file picker to show hidden files.

The preview masks values. New keys start selected. Existing keys show
**Keep existing** until selected, then **Replace existing**. A repeated
key uses its last assignment. Names reserved for restricted secrets
cannot be selected. Choose **IMPORT** and confirm to merge the
selection as masked secrets. **CANCEL** leaves your environment unchanged.

Use one assignment per line, including empty values such as `EMPTY=`.
Single and double quotes, `export` and comments are supported. Shell
expressions and `${NAME}` are stored literally. Getman reads only the
file you choose and never runs a shell for this import.

## Variable syntax

Reference a variable anywhere a value is accepted with double braces:

```
{{name}}
```

- Names can be almost anything that isn't a brace — letters, digits, `_`, `-`, `.`, and even spaces or symbols (`{{api key}}` works). A leading `$` marks [[#Dynamic variables|dynamic variables]].
- Whitespace inside the braces is ignored: `{{ baseUrl }}` == `{{baseUrl}}`.
- Names are **case-sensitive**: `{{BaseUrl}}` ≠ `baseurl`.
- **Unknown variables are left verbatim** — a missing `{{token}}` stays as `{{token}}` in the request rather than becoming blank, so breakage is visible.
- **Variables can reference other variables** (Postman-compatible): `baseUrl = https://{{host}}/api` resolves `{{host}}` too, recursively (up to 10 levels — reference cycles stop there instead of looping).

## Where variables resolve

At send time, variables are substituted into:

- the **URL** (base + query-param **values**),
- **header values**,
- the **body** (raw text; urlencoded and multipart field **names and values**),
- **auth** credentials (token / username / password / API-key name & value).

They are **not** substituted into: header keys, query-param keys, the HTTP method, or file paths.

> **History keeps the un-resolved request.** A history entry stores `{{token}}`, not the resolved value — so you can re-send it under a different environment. See [[History]].

## Managing environments

Open the **environment selector** (top toolbar) → **Manage environments…** to open the Environments dialog.

- **Create:** click **+**; you're prompted for a name (**CREATE**). It starts empty.
- **Edit:** select an environment to edit its **NAME** and **VARIABLES (JSON)** (a key/value editor — type in the last row to add another; trash to delete). Every row also gets a **drag handle** to reorder it and a **duplicate button** that inserts a copy directly below (the copy's key gets a `-copy` suffix, incremented until unique — duplicating a secret variable keeps the copy secret too). Changes save immediately.
- **Delete:** remove an environment — confirmed first ("Delete environment? Deletes \"&lt;name&gt;\" and its variables."), then a 5-second **UNDO** snackbar restores it exactly as it was. If the deleted environment was the **active** one, Getman switches to **No Environment**; hitting **UNDO** restores it as the active environment too, not just as an entry in the list.

## The active environment

The **environment selector** shows the current environment (icon + name on wide screens, icon-only on phones). Its menu lists:

- **No Environment** (a synthetic "none" option),
- your environments (a ✓ marks the active one),
- **Manage environments…**.

Pick one to make it active. With **No Environment**, only [[#Dynamic variables|dynamic variables]] resolve; your named variables stay verbatim. The active environment is remembered across restarts.

### Quick switch (Cmd/Ctrl + E)

For a keyboard-fast switch without opening the menu, press **`Cmd/Ctrl + E`** to open the **SWITCH ENVIRONMENT** overlay:

- An arrow-key navigable list of **No Environment** plus every environment, with the **active one marked**.
- **↑ / ↓** moves the highlight (it opens on the currently-active row); **Enter** or a **click** switches the active environment; **Esc** closes without changing anything.

This is a third way to change the active environment, alongside the dropdown selector and the [[Command Palette]] (`Cmd/Ctrl + K`).

## Collection variables

Beyond environments, **any folder** in your [[Collections]] tree can define its own variables — handy for values that belong to a specific collection or sub-folder (a base URL, an API version) rather than a global environment.

- **Edit them:** open a **folder's** menu (right-click / three-dot on desktop, long-press on phone) → **VARIABLES (JSON)**. You get the same key/value editor as environments, including per-row **secret** toggles. Press **SAVE** to apply.
- **Scope & inheritance:** a request inherits the merged variables of **every folder on its path** — a variable set on a parent folder is visible to requests in its sub-folders. When the same name is set at more than one level, the **deepest (nearest) folder wins**.
- **Precedence vs. environments:** the **active environment wins** over collection variables (matching Postman), so collection variables act as built-in defaults an environment can override. Resolution order, highest priority first: **active environment → nearest folder → … → outermost folder → [[#Dynamic variables|dynamic variables]]**.
- **Secrets:** collection variables support the same **lock / reveal** affordance as environment variables, and are masked the same way on export.
- **Sharing:** collection variables travel with the collection — they're included in **Postman v2.1 export/import** and in the **git workspace mirror** (secret *values* are masked in both; key names and non-secret values round-trip). See [[Import Export and Git Workspace]].

Only **folders** hold variables; to give a single request its own value, set it on the folder that contains it.

## Dynamic variables

These built-ins resolve at send time **without any environment** (a leading `$`). Each occurrence resolves independently.

| Variable | Resolves to |
|----------|-------------|
| `{{$guid}}` | A random v4 UUID |
| `{{$randomUUID}}` / `{{$randomUuid}}` | A random v4 UUID (aliases of `$guid`) |
| `{{$timestamp}}` | Current Unix time in **seconds** |
| `{{$isoTimestamp}}` | Current UTC time, ISO-8601 |
| `{{$randomInt}}` | A random integer `0`–`1000` |

If you define an environment variable with the same name (e.g. `timestamp`), **your variable wins** over the built-in.

## Secret variables

Mark a variable secret to hide its value:

- In the variables editor, click a row's **lock** icon to toggle secret.
- A secret row's value is **masked** with a reveal (eye) toggle to peek.
- Secrets are **masked on Postman export** (empty value, `type: "secret"`).
- Send-time resolution is unaffected — a secret resolves like any other variable.
- Secret flags follow renames and are pruned when a key is deleted.

## Secret destinations

1. In the environment editor, mark a variable as secret using the lock.
2. Select the shield **Secret destinations** beside **VARIABLES** and choose
   the variable. Use a nonempty literal value.
3. In **Allowed HTTPS origins**, enter one or more exact origins separated by
   commas, such as `https://api.example.com, https://qa.example.com:8443`.
   Choose **SAVE**. The secret moves out of the regular variable list.
4. Reference it as usual, for example `{{token}}`. To change the origins,
   reopen the shield. **Remove restriction** asks for confirmation before
   returning the value to the ordinary masked list.

Getman checks the final URL and every redirect. An omitted port means 443.
All referenced secrets must allow the same destination. Paths, wildcards,
custom Host headers, disabled TLS verification, OAuth exchanges and browser
HTTP sends cannot be used with these restrictions. Only the native HTTP send
path can access the value. Scripts, previews and generated snippets see a mask.
The secret stays out of the Git mirror and Postman environment export.

These rules limit where a value can be sent. Enable the [[Data Privacy and Storage#Local vault|local vault]]
to protect stored environments. Existing backups and past responses remain
unchanged. Getman masks direct echoes of a restricted value. A server can
return the data in another form that Getman cannot recognize.

## Encode a variable

Type `{{$u` or `{{$b` in a variable-aware field to see suggestions. For a
variable named `term` containing `A + B`, `{{$url:term}}` yields `A%20%2B%20B`
and `{{$base64:term}}` yields `QSArIEI=`. Both work with nested references.
Use URL encoding where a component needs explicit escaping. The query and
form editors already encode their rows on send.

Exact names take priority. If an environment defines a key literally named
`$url:term`, its value wins. Unknown inputs remain visible as templates.
Secret-derived previews stay masked. Encoding provides no encryption.

## Live highlighting

In the URL bar (and other variable-aware fields), `{{tokens}}` are coloured as you type:

- **Resolved** (defined in the active environment, in a [[#Collection variables|collection variable]] for the open request, or a dynamic variable) → the "resolved" colour.
- **Unresolved** (unknown name) → the "unresolved/warning" colour.

Colours follow the active theme. This makes it obvious at a glance whether a variable will resolve.

## Hover to see the resolved value

Hover the mouse over a `{{variable}}` token — in the **URL bar** or in a **params / headers value** field — to see, in a small popover, exactly what it will resolve to under the active environment:

- **Resolved** → the value, with a source line: *from &lt;Environment&gt;* for an environment value, or *from Collection* for a [[#Collection variables|collection variable]].
- **Secret** → the value is **masked** (`•••••• (secret)`) with an eye toggle to reveal it, so secrets aren't exposed on a casual hover.
- **Dynamic** (`{{$timestamp}}`, `{{$guid}}`, …) → labelled *Generated per request* with a freshly-generated sample.
- **Unresolved** → *Not defined in &lt;Environment&gt;*, or *No active environment* when none is active.

The popover reads the current active environment, so switching environments updates what you see. (Hovering is a desktop/mouse affordance.)

## Body autocomplete and JSON templates

In the request-body code editor, type `{{` to open variable suggestions beside
the caret. You can also use **Complete body**: **`Cmd + Space`** on macOS or
**`Ctrl + Space`** on Windows/Linux. Use **↑ / ↓** to select, **Enter** or **Tab**
to insert, and **Esc** to dismiss. Suggestions include the active environment,
inherited collection variables, and dynamic variables. Environment values
continue to take precedence over collection values, and secret previews stay
masked. Completion inserts the `{{name}}` token; substitution still happens
when you send.

JSON syntax feedback in JSON raw bodies and GraphQL **VARIABLES (JSON)** accepts both
quoted placeholders and complete unquoted placeholders used as values:

```json
{
  "name": "{{user}}",
  "count": {{count}}
}
```

This example is a JSON **template**. Its **JSON syntax: … (line …, column …)**
advisory checks the surrounding syntax without resolving variables or checking
their resulting types. A variable used as an unquoted value must resolve to
valid JSON when sent; for example, `count` could resolve to `3`, whereas plain
text needs JSON quotes. An unquoted placeholder cannot replace a property name
or arbitrary JSON punctuation.

An undefined variable can still form a valid template. The warning beside SEND
reports unresolved names separately, and neither warning prevents sending.
JSON property-name suggestions store names and counts only; request values and
variable values are not added to that dictionary. See [[Building Requests]]
for field learning and size limits.

## Unresolved-variable warning

Next to the SEND button, a small warning chip appears whenever the active request references one or more `{{variables}}` that don't resolve in the current environment + collection chain — a count with a warning triangle (e.g. `⚠ 2`). Click it to see the names (up to 10, with a "+N more" for the rest) and an **Open environment editor…** shortcut straight into [[#Managing environments|the environments dialog]]. The chip is purely advisory: it never blocks **SEND**, and it disappears entirely once every referenced variable resolves.

## Capturing values automatically

You can extract values from one response into environment variables to chain requests together — see **[[JavaScript Scripts]]**.

## Script variable captures

[[JavaScript Scripts]] provides temporary `gm.variables` overlays and persistent `gm.environment` patches. Patches target the environment captured at SEND and commit before the next request; changing the selected environment does not redirect an in-flight script.

## One-time input

Use `{{$prompt:OTP}}` in an HTTP request to enter a code only when sending.
For example, put `{"code":"{{$prompt:OTP}}"}` in the JSON body. Replace
`OTP` with a name meaningful to you. Use quotes for a JSON string.

After pre-request scripts finish, **One-time input** shows the destination
host and asks once per distinct name. Check the host before entering a value.
Cancel to stop the HTTP call. A subsequent send asks again. The original
template remains in the tab, collection and request history. Pre-request
scripts may already have changed variables when you cancel.

Getman omits the outgoing Inspector trace, uses a fresh OAuth exchange,
and skips storing new cookies in the desktop jar for these calls. It masks
direct, URL-encoded and JSON-escaped echoes in text responses. Binary previews
are unavailable on these sends. A server can still record or transform what
you send. Browser cookies follow browser policy. Avoid placing secrets in URLs.
