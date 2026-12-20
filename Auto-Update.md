# Auto-Update

Getman can check for new versions on its own and walk you through installing
them. **Desktop only** (macOS, Windows, Linux) — the web build has nothing to
update, so these controls are hidden there.

## The startup check

When **CHECK FOR UPDATES ON STARTUP** is on (the default), Getman checks
[GitHub Releases](https://github.com/thiagomiranda3/Getman/releases) each time
it launches. If a newer version is available, the **UPDATE AVAILABLE** dialog
appears. If you're already up to date, the check is silent.

In builds using the older update flow since 1.13.1, if the GitHub API is unavailable or rate limited,
Getman checks the public release page automatically. If both checks fail,
Getman tries again once after five minutes while the app is open. You can
check manually during that time without waiting for the retry.

Turning the toggle **off** stops the automatic check entirely (no network call on
launch); you can still check by hand anytime with the button below.

## The update prompt

When a newer version is found, the dialog shows the new version number, the
release notes, and instructions for your build. The usual choices are

- **UPDATE NOW** — start installing the update. What happens next depends on
  your platform (see [Installing the update](#installing-the-update)).
- **SKIP THIS VERSION** — don't prompt about *this* version again. You'll still
  be told when an even newer version ships later.
- **LATER** — dismiss for now; you'll be asked again next launch.

## Checking manually

Open **SETTINGS → GENERAL** (see [[Settings]]). Under **UPDATES** you'll find:

- **CHECK FOR UPDATES ON STARTUP** — the toggle described above.
- **CHECK FOR UPDATES** — a button that checks right now. A manual check always
  reports its result: it shows the update dialog if one's available (**even a
  version you previously skipped**), or a **"You're on the latest version."**
  message if not. If the check can't reach GitHub you'll see **"Couldn't check
  for updates."**

The current version is shown next to the button (e.g. *Getman 1.0.0*).

## Installing the update

Choosing **UPDATE NOW** behaves differently depending on your platform.

### macOS

**Opt-in Sparkle builds** use the same **CHECK FOR UPDATES ON STARTUP**
toggle and **CHECK FOR UPDATES** button. On these builds Sparkle handles
the check, download and installation. An eligible update can download in
the background and install when you quit. A smaller download may be
available for your installed version. If it fails, Sparkle can retry with
the full archive. You do not need to replace the app by hand in this mode.

**Standard macOS builds** use the browser flow below.

With separate installers, **UPDATE NOW** chooses the architecture of the
running Getman app. Apple Silicon builds request `arm64`. Intel builds request
`x86_64`, including when running under Rosetta. If the matching installer is
missing, Getman opens the release page and stays open.

**Upgrading an older universal build on Intel?** The old updater always
looks for the `arm64` filename. Download `-macos-x86_64.dmg` manually from
[Releases](https://github.com/thiagomiranda3/Getman/releases/latest) for the
first upgrade. Subsequent updates select the Intel installer automatically.

The download opens in your **browser** instead of running in-app — Getman
can't safely download an update itself while unsigned, so it hands that off
to your browser. Once the **`.dmg`** finishes downloading, mount it and drag
**Getman** onto the **Applications** folder to replace your installed copy.

**Since v1.11.1:** after **UPDATE NOW** successfully opens
the installer link in your default browser (Chrome if that is your default),
Getman saves your open tabs and closes automatically so you can replace the
app. The browser continues downloading independently. The shutdown happens
when the operating system accepts the link; Getman cannot observe the
browser's download progress. If the browser cannot be opened, or Getman can
only open the release page because no installer asset was found, it stays
open. **LATER** and **SKIP THIS VERSION** do not close the app.

### Windows / Linux with signed updates

The first installation must come from a trusted source such as the
[official Getman releases](https://github.com/thiagomiranda3/Getman/releases).
Once you have a build with signed updates, Getman checks the publisher's
Ed25519 signature and the installer contents before opening the installer.
This check is separate from Windows code signing. If verification fails,
leave the installer closed and retry from Getman. Never install a file
from a message that asks you to work around a verification error.

If the dialog mentions a signed update, choose **UPDATE NOW** and then
**DOWNLOAD AND CLOSE**. Getman verifies the download in private storage,
saves your work, checks that the release is still available and opens the
Windows installer or replaces and restarts the running Linux AppImage.
Keep the AppImage in a folder you can write to. A required update hides
**SKIP THIS VERSION**.

The percentage includes data reused from a previous installer. The speed
measures network traffic. The time estimate assumes all remaining bytes
will be downloaded. Once verification finishes, Getman shows how much of
the full download you saved. Reopening an already verified download may
require no new installer data.

Stable installations only check stable updates. A Windows or Linux x64
numbered beta such as `1.15.0-beta.2` checks a separate beta feed.
To join, install an official numbered beta from Releases. To leave,
install a newer stable version. The app does not change channels on its own.

If verification or saving fails, Getman stays open. Retry from **SETTINGS →
GENERAL → CHECK FOR UPDATES**. Signed builds only accept the configured
publisher's releases. They do not switch to the unsigned download page.
If another instance is updating, close it before retrying. For disk errors,
free some space and check write permission in the installation folder.

### Offline portable edition

Open **GetmanLauncher** in the portable folder. The launcher manages
updates, so the in-app update controls are hidden. Keep the entire folder
together. Your portable profile is separate from the installed app.

After an offline update is staged, launch as usual. Unlock your vault
within 45 seconds so Getman can finish opening the editor. If the new
version fails during startup, the launcher can reopen the previous version
and its saved profile. External workspace files have their own history.

### Windows / Linux using the older updater

**UPDATE NOW** first opens a confirmation box titled **CLOSE AND UPDATE?**,
explaining that Getman will download the update to your **Downloads** folder
and then close itself so the installer can run:

- **CANCEL** — back out; you're returned to the update dialog.
- **DOWNLOAD AND CLOSE** — download the installer (**`getman-<version>.exe`**
  on Windows, **`getman-<version>.AppImage`** on Linux) to your Downloads
  folder behind a blocking **DOWNLOADING UPDATE…** dialog. There's no
  percentage shown — it's indeterminate. When the download finishes, the
  installer opens automatically and Getman closes itself so it can run.

If something goes wrong, Getman stays open instead of closing:

- If the download fails, you'll see **"Couldn't download the update."**
- If the downloaded installer can't be opened automatically, Getman shows you
  the file's path so you can run it yourself.

From there, follow the installer's prompts: on **Windows** it updates your
existing install and can relaunch Getman; on **Linux** the AppImage is a
portable app, so run it in place of your old one.

The older Windows and Linux builds use your **Downloads** folder.

## Unsigned-app warning (important)

Publisher verification is separate from operating system code signing. An
unsigned build may trigger a warning. Only open software from a source you trust.

- **macOS (Gatekeeper)** — if macOS cannot verify Getman, cancel and
  check the source of the download before proceeding.
- **Windows (SmartScreen)** — if Windows cannot verify the publisher,
  cancel and check the source of the download before proceeding.

## Notes

- Getman uses public GitHub release information and the changelog for the
  released version. No account or sign-in is needed.
- It uses its own connection, independent of your [[Settings#network|proxy / SSL]]
  settings, so your request configuration can't interfere with updates.
- Automatic checks run in the background and keep connection errors silent.
