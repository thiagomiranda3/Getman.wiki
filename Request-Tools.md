# Request tools

Open **Request tools** using the grid icon next to GETMAN in the sidebar.
You can also press **Cmd/Ctrl + K** and type `>` followed by an action name.

Choose **Universal search** to find content in requests and responses.
Switch to **Smart collections** for saved filters or **Trash** to restore
deleted folders and requests. See [[Collections]] for query examples.

On desktop, choose **MCP server** to share selected HTTP tabs or grant a
trusted local AI agent **Full access** to the workspace. See [[MCP Server]] for connection and approval details.

## Organize your editors

- **Tab groups** assigns the current tab to an existing group. To create
  one, pick a color, choose **New group** and enter a name. Right-click a
  tab to group it directly. The colored strip identifies its group. Click
  a group name above the tabs to hide its inactive members. Click again to
  expand. **Remove from group** keeps the tab open.
- **Quick switcher** lists recently used tabs across panels. Hold **Ctrl**
  and press **Tab** to preview them. Use **Ctrl + Shift + Tab** to go
  backwards. Release **Ctrl** to switch, or press **Esc** to cancel.
- **Zen mode** hides the sidebar and tab strip for the current session.
  Use **Exit Zen mode** above the editor or in the command palette.

## Snippet library

Choose **New snippet**, name the snippet and pick a body, GraphQL, headers,
pre-request or post-response script. Type the text or choose **Use current
request** to start with the active editor. Write one header per line using
`Name: value`. Choose **SAVE**. Expand a snippet to review, edit or delete it.

Choose **Append or merge** to append text on a new line or merge headers
by name. Choose **Replace** to overwrite the selected section. Review JSON
after appending. Groups and snippets are stored locally and included in
encrypted backups. Literal secrets in snippets are saved. Prefer variables.

## Variable explorer

Filter by name and expand a variable to see **Defined in** and **References**.
The explorer lists names and locations without showing variable values.
**RENAME** changes the key across environments and collection folders and
updates matching `{{name}}` references in variable values, saved requests and
open tabs. Every definition with that name is affected, including overrides.
Review the scope before confirming. Secret flags follow the new key.
History, examples, snippets and JavaScript string keys remain unchanged.

The explorer also tracks transformed references such as `{{$base64:token}}`.
An exact name declared in the workspace has priority over a transformation.
A name collision cancels the entire rename. Restricted variables keep their
allowed origins.

## Request preflight

Choose **Request preflight** to check the active HTTP request locally.
**SEND**, Enter in the URL field and **Cmd/Ctrl + Enter** also run this
check. It flags invalid URLs, unresolved variables, duplicate or malformed
headers, invalid JSON or GraphQL variables and missing body inputs.
Checks run before scripts. If a pre-request script supplies a value, you
can choose **Send anyway**. Cancel to return to the editor.

## GraphQL explorer

Open **GraphQL explorer** from the tools menu or beside the GraphQL query.
**Load schema** sends an introspection POST to the configured endpoint
with the current headers, authentication and variables. It skips scripts
and request history. The server must allow introspection.

Pick a root operation. Start typing a field name for autocomplete. Select a
field to explore its return type, documentation and arguments. Use the back
arrow to move up. Choose **Use query** to review and insert the generated
operation. This changes the method to POST and the body to GraphQL.
Supply argument values in the variables editor before sending.

## Import and export

- **Import HAR** reads requests from a browser archive. Credential headers
  and cookies are excluded by default. Turn on **Include credentials and
  cookies from HAR headers** only when needed. Review URLs and bodies for
  literal secrets, especially if you share the collection.
- **Import .http or .rest** reads inline HTTP requests separated by
  `###`. It accepts file variables such as `@host = api.example.com`,
  template references, headers and multiline text bodies. Embedded client
  scripts, external file references and unsupported methods are skipped.
- In either importer, review the skipped count, select entries and choose
  **IMPORT**. Each file creates a new collection. Importing sends nothing.
- **Export HTTP file** writes the active HTTP request to a .http or .rest
  file. It includes the method, URL, enabled headers and inline text,
  URL-encoded or GraphQL body. Literal credentials in these fields are
  exported. Scripts, separate authentication settings, multipart and binary
  bodies are outside the supported format.

## Check a response against OpenAPI

Open a request linked to an OpenAPI or Swagger operation and send it.
For existing requests, use **IMPORT** → **Attach OpenAPI** to link a local spec.
Choose **Validate OpenAPI response** in the response toolbar. Getman uses the
response status and media type to choose a stored schema and checks the JSON
locally. A result such as `$.customer.id · integer ≠ string` shows the path,
expected type and actual type.

Checks cover JSON types, required properties, enums, nested objects, array
items and additional properties. For `allOf`, every branch must match.
For `anyOf`, one confirmed match is enough. For `oneOf`, exactly one branch
must match. A result such as `$ · oneOf (≥ 2)` means multiple branches matched.

Branches share a single evaluation budget. If an incomplete branch could
change the result, Getman reports **Unchecked**. This also covers unsupported keywords,
missing schemas, non-JSON responses and size or traversal limits. JSON checks
are limited to 4 MiB of text. A partial check cannot confirm full compliance.
To update the schema, use **Sync OpenAPI** under [[Import Export and Git Workspace|Import-Export-and-Git-Workspace]].

## Inspect responses

**Response insights** uses retained responses for this tab. View average
and peak latency, the status distribution and time and size bars for each
response, oldest first. The history setting determines how far back you can
look.

**Pagination navigator** recognizes same-origin GET links from the Link
header or JSON, including next and previous links, common cursor keys and
page counts. Choose **Next page** or **Previous page** to open a temporary
Playground tab. Review the URL and send when ready. The original request
stays open. See [[The Interface]] for merging selected changes.
