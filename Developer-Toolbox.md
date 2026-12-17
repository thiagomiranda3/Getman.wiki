# Developer Toolbox

Choose the tools icon beside the **Request tools** grid at the top of the side menu. Or press **Cmd/Ctrl + K** and type `>base64`, `>jwt`, `>uuid` or another tool name to open it directly. **Developer Toolbox** opens the full list with **JWT decoder** selected.

Choose a tool and type or paste its input. Results update as you type. **COPY** copies one complete result, including text beyond the preview. For reversible conversions, **Use result as input** moves the output into the input field and switches direction.

| Tool | What to try |
| --- | --- |
| JWT decoder | Paste a JWT with or without the Bearer prefix. Inspect the header, payload and UTC expiration when present. The decoder does not verify signatures. |
| Base64, Base64URL | Encode UTF-8 text or decode it. Base64URL encoding omits padding. |
| URL component | Encode a single value such as `a+b / c` for use in a URL. Decode percent escapes. |
| JSON formatter | **Format** or **Minify** JSON while preserving numbers and string escapes. |
| JSON string | **Escape** text as a quoted JSON string or **Unescape** a quoted string. |
| Unix timestamp | Choose **Now** or enter Unix seconds, milliseconds or an ISO 8601 date. Copy UTC, local time, seconds or milliseconds. Numeric values with an absolute magnitude of 100 billion or more are interpreted as milliseconds. |
| UUID generator | Copy a random UUID v4 or choose **Generate UUID** for a new one. |
| Text hashes | Copy the MD5, SHA-1, SHA-256 or SHA-512 digest of UTF-8 text. |
| HMAC | Enter a key and message to calculate HMAC-SHA-256 and HMAC-SHA-512 in hexadecimal. |

Conversions run locally. When opened from the sidebar or palette, changing tools clears the fields. Closing the dialog always clears them. The toolbox does not add data to requests, history or backups. Values you explicitly copy remain on the system clipboard.

## Convert selected text

Select a value in the URL, headers, parameters, visible authentication fields,
a body, a script, a text response or the Request Inspector. Right-click or open the text selection
menu and choose **Developer Toolbox**. Getman uses the selection directly and
suggests a tool such as **JWT decoder**, **Unix timestamp**, **URL component**,
**JSON formatter** or **Base64**. When opened this way, switching tools keeps
the input. For example, select a response string and choose **Text hashes**
to calculate its digests. The original editor stays untouched.
