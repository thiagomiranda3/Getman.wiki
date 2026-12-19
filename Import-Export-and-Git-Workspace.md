# Import / Export and Git Workspace

Import OpenAPI, Swagger, Postman, Bruno or Insomnia collections from the
**IMPORT** menu in **COLLECTIONS**. You can export Postman collections or
mirror requests to a Git workspace. For HAR and .http files, see [[Request Tools]].

## OpenAPI / Swagger import

Turn an existing API specification into a ready-to-use collection in seconds —
the fastest way to migrate from another client.

**Supported:** OpenAPI **3.0 / 3.1** and **Swagger 2.0**, as **JSON or YAML**.

**Open it:** in the COLLECTIONS tab, open the **IMPORT** (upload) menu and choose
**FROM OPENAPI / SWAGGER**. The **IMPORT API SPEC** dialog offers three sources:

- **FILE** — pick a `.json`, `.yaml`, or `.yml` file (**PICK FILE**).
- **PASTE** — paste the raw spec text and press **PARSE**.
- **URL** — enter a remote spec URL (e.g. `https://api.example.com/openapi.json`) and press **FETCH**.

**Preview & select:** once the spec parses, you get a checkbox tree of folders →
requests. Untick anything you don't want; ticking/unticking a folder toggles all
its requests. A summary line shows how many environments will be created. Use
**LOAD ANOTHER** to start over, **IMPORT** to commit, or **CANCEL** to discard.

**What gets created:**

- **One collection** named after the spec's title. Requests are grouped into
  **folders by tag**; operations with no tag are grouped by their first path
  segment.
- **One environment per declared server**, each with a `{{baseUrl}}` variable;
  every request URL is templated as `{{baseUrl}}/path`. Switch the active
  environment to point the whole import at dev / staging / prod. See
  [[Environments and Variables]].
- **Path parameters** like `/users/{id}` become `{{id}}` tokens.
- **Query/header params and JSON bodies** are pre-filled from the spec's
  `example`/`default` values, or a small stub generated from the schema.
- **Auth:** the auth **type** (Bearer / Basic / API key) is set from the spec's
  security, with the secret **value left blank** and a labeled **secret
  variable** seeded into each environment for you to fill in. OAuth2 / OpenID
  schemes are recognized but left as **None** for now (a note appears after
  import). See [[Authentication]].
- Imported nodes get **fresh IDs**, so they never collide with what you already
  have.

### Open a public spec from a README

Add a link like this one, replacing the final URL with your own percent-encoded
HTTPS spec URL.

```markdown
[Open in Getman](https://thiagomiranda3.github.io/Getman/#/?openapi=https%3A%2F%2Fexample.com%2Fopenapi.yaml)
```

The link opens Getman Web and fills in the **URL** tab. Check the destination
and choose **FETCH** to download the document. Getman accepts public HTTPS
hostnames on port 443 without credentials, query strings or fragments. It
omits cookies and refuses redirects. If the server blocks cross-origin reads,
download the specification yourself and select **FILE**. Check the preview
before choosing **IMPORT**. Opening the link alone does not fetch the spec,
send a request to its API or save a collection.

### Link requests from an older collection or a Git checkout

1. Choose **IMPORT** → **Attach OpenAPI**, pick a collection and select the
   JSON or YAML specification file.
2. Enter the exact base URL used by the saved requests. For example, if a
   request uses `{{host}}/v1/pets/42?view=short` and the spec defines
   `GET /pets/{id}`, enter `{{host}}/v1`. Choose **PREVIEW**. Matching ignores
   the query and fragment. Getman leaves variable tokens unexpanded.
3. Review the checked one-to-one matches. When several saved requests or
   operations match, choose one for each link. Choose **Attach OpenAPI** and
   confirm to save the selected links locally. Cancelling leaves no links.

Attaching keeps your request IDs, bodies, scripts and examples. It creates
no duplicate requests. Links enable response checks and sync on this device.
Repeat the attachment after a fresh Git checkout on another device.

During import, attachment and sync, the preview shows both routes for a
duplicate operation ID, missing parameter declarations and unresolved
references with their operation. External references stay offline.

### Review changes to an imported specification

1. Import or attach the original specification as above. Getman stores local
   operation links for selected requests.
2. Choose **IMPORT** → **Sync OpenAPI**, pick a collection and open an updated
   JSON or YAML file. Review additions, removals and changed fields. Getman
   matches operations by unique operation ID, then by method and path.
3. Select changes, choose **Sync OpenAPI** and confirm. Local changes win on
   edited fields. Getman keeps request IDs, scripts, examples and notes. It
   adds new operations at the collection root. Accepting a removal keeps the
   request and detaches its link. Ambiguous matches require fixing the spec.
4. Reopen the saved requests to see changes. Existing editor tabs and
   environment values stay untouched. See [[Request Tools]] for response
   validation.

## Bruno and Insomnia import

- **Bruno · OpenCollection** opens a desktop folder picker. Select a directory
  with an OpenCollection 0.1 YAML manifest. Getman imports HTTP requests,
  nested folders, simple variables, headers and supported authentication.
  The sidebar remembers source order locally. Legacy `.bru` files are skipped.
- **Insomnia · YAML v5** opens a single collection export. Getman preserves
  nested HTTP requests and imports simple environments without activating
  them. Simple `{{ _.host }}` references become `{{host}}`.
- Review the request count, environments and skipped features, including
  unsupported template tags, plugins and scripts. Choose **IMPORT** to add a
  separate collection with fresh IDs or **CANCEL** to leave the tree untouched.
  Check URLs, request bodies and imported credentials before sharing.

## Postman import

### Review a Postman v3 directory

Choose **IMPORT** → **Postman v3 directory** on desktop. Select the collection
root containing `*.request.yaml` files and any nested folders. Getman also
accepts `.yml`. Optional `.resources/definition.yaml` files supply scope names,
variables, ordering and inherited Basic, Bearer or API key authentication.

Review the HTTP request count and skipped paths before choosing **IMPORT**.
Text and JSON bodies, GraphQL, URL-encoded fields and multipart text fields
are supported. Disabled query rows and headers remain disabled. Getman skips
scripts, examples, file references, links and unsupported resources. It never
runs imported scripts. **CANCEL** leaves the collection list unchanged.

Rename sibling files and folders whose names differ only in case before
importing. Directory scans are limited to 12,000 entries, 60 levels and
32 MiB of input. Source ordering is saved locally.

### Import a Postman v2.1 JSON file

OAuth 2.0 client credentials and authorization code settings can be imported. Review the callback and configure PKCE for authorization code. Postman exports preserve secret variable references and omit literal OAuth client secrets and session tokens.

Choose **Review Postman import** for a v2.1 file with scripts. The preview
lists omitted hooks and descendants affected by collection or folder scripts.
Review the affected paths before confirming **IMPORT**. No external script is
downloaded, translated, trusted or executed. Malformed hooks still block
the file. The regular **FROM POSTMAN** option keeps strict batch import.

- **Collections:** in the COLLECTIONS tab, open the **IMPORT** (upload) menu and choose **FROM POSTMAN**, then pick one or more `.json` files. Each file is parsed and added; failures are reported per file.
- **Environments:** import Postman environment exports the same way (single object or an array).
- Imported nodes get **fresh IDs**, so they never collide with what you already have.
- Body types are preserved: `raw`, `urlencoded`, `formdata` (multipart, including file rows), and `file` (binary).
- **Collection & folder variables** are imported from the Postman `variable` arrays (collection-level and per-folder); `secret`-typed values come in masked. See [[Environments and Variables#Collection variables]].
- The JSON importer accepts Postman **v2.1** and reports malformed files.
- Empty pre-request/test hooks exported by Postman (for example, `script.exec: [""]`) do not block import. Hooks with missing or whitespace-only source are ignored. Actual Postman scripts remain unsupported.
- Postman exports leave its auto-generated `Content-Type` out; the import adds the row the body implies (the raw editor's language hint — json / xml / html / javascript / text — is honoured), so the HEADERS tab and generated code show it.

## Postman export

- **A collection or request:** from a node's menu, choose **EXPORT TO POSTMAN**. You get a `*.postman_collection.json` (schema v2.1) you can hand to anyone using Postman.
- **Environments:** export a single environment or all of them.
- **Secret variables** are masked on export (empty value, `type: "secret"`). See [[Environments and Variables]].
- **Collection & folder variables** are exported into the Postman `variable` arrays (collection-level and per-folder); secret values are masked the same way. See [[Environments and Variables#Collection variables]].
- **Saved examples are not exported** — they're a local convenience that carries captured response data. See [[Collections]].

## Git-friendly workspace (desktop)

Mirror a collection to a folder of **readable JSON files** you can commit and review in pull requests.

### What it is
- **Hive is the source of truth** while the app runs; the workspace folder is a mirror.
- On **open**, the folder is read into Getman. During the session, every change is written back out (debounced, so a burst of edits is one write).
- It's **best-effort** — write failures are logged, never crash your session.

### Layout
Each request is a `*.req.json` file; each folder is a directory with a `.folder.json` (name, favorite, child order, and any **collection variables** — secret values masked); a `.getman/workspace.json` records the root order. Names are slugified into stable, collision-free filenames.

### What's omitted (on purpose)
- **Response data** (body/headers/status/duration) — to avoid leaking responses into git and creating churny diffs.
- **OpenAPI links and schemas** and imported Bruno and Postman v3 ordering remain local.
- **Saved examples** — same reason; they're local-only.

So the committed files describe **requests and structure**, not captured responses — clean diffs your team can review.

### Using it
1. Configure the workspace folder under **[[Settings]] → WORKSPACE → CHOOSE FOLDER** (desktop).
2. Commit the folder (including `.getman/`) to git.
3. Teammates pull, open the same folder, and Getman loads the collections.
4. You can hand-edit the JSON files and reload the workspace to pick up changes.

You can also **commit, branch, pull, push, and stash** without leaving the app —
see [[Version Control]].

## Which should I use?

- **Share with Postman users / one-off handoff:** Postman export.
- **Version-control collections with your team / review in PRs:** git workspace.
- **Move quickly between machines you own:** either works; the workspace keeps history in git.

## Scripts in shared requests

Workspace files include request-owned script source and per-stage enablement. Postman round-trip stores Getman source in inert `x-getman-scripts`; it is not an executable Postman event. Empty Postman event placeholders are ignored. In strict import, events containing script code, external source references or malformed data are rejected atomically with `Postman scripts are not supported` and their location, including folder and collection events. Getman does not translate `pm.*`. Local script trust and execution logs/results are never exported. Diff/merge handles each stage independently and never concatenates conflicting code.

## Request tools

See [[Request Tools]] for **Import HAR**, **Import .http or .rest** and **Export HTTP file**.
