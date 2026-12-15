<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L18     662B  SolidWorks-CLI commercial edition: installation runbook for the AI agent -->
<!--   L28     1.2K  Rules -->
<!--   L48     806B  1. Location -->
<!--   L66     1.0K  2. Unblock the download -->
<!--   L89     1.2K  3. Prerequisites -->
<!--   L110    1.4K  4. Diagnose (read-only) -->
<!--   L141    668B  5. Install -->
<!--   L161    3.7K  6. License -->
<!--   L214    424B  7. Verify the installation -->
<!--   L224    1.3K  8. Smoke test with the human -->
<!--   L247    1.3K  9. Agent discovery and finish -->
<!--   L269    788B  10. Update -->
<!--   L287    1.1K  11. Uninstall -->
<!-- ======================= END NAV INDEX ======================= -->

# SolidWorks-CLI commercial edition: installation runbook for the AI agent

You are the AI agent on the buyer's machine. Run this runbook top to bottom. **Do every step that
works. Stop only at a step that needs a human or fails, say exactly what is needed, and resume from
that step when it is done.** Never ask the user to do something you can run yourself.

**Zero-friction user-space install:** SolidWorks-CLI requires **zero UAC / administrator elevation**,
**zero scheduled tasks**, **zero API whitelist**, and **no Python**. A **single x64 binary** works across
SOLIDWORKS versions via late-bound COM against the user's licensed SOLIDWORKS installation.

## Rules

- **Converge, do not track.** Every step has a *done when* check. Run the check first; if it holds,
  skip the step. After any interruption, restart at step 1: finished steps cost one command each.
- Reply to the user in their language. Keep commands, paths and error text verbatim.
- Do not install third-party software (such as `pwsh`) without telling the user first and getting a yes.
- Never open production CAD files or run `--apply` on client originals during installation.
- Never edit, patch, rename, or re-sign `solid.exe`, `Solid.Core.dll`, `solid.build.json`, or `solid.lic`.
  A refused file means a wrong package or license: report it, do not work around it.
- Run `solid` only through the shim (`scripts\solid.ps1`, `scripts\solid.exe`, or `solid` on User PATH),
  never `runtime\solid.exe` directly.
- Never run the CLI elevated (As Administrator) when SOLIDWORKS runs as a standard user: Windows isolates
  the Running Object Table (ROT) by elevation level, causing `no-session`.
- Report problems to the vendor (step 9), never to any public issue tracker.

**Vendor:** START Automação Industrial Ltda, `carlos@startautomation.com.br`. "The vendor" below means
this address.

`$repo` below is the folder that contains this file.

## 1. Location

First, compare the zip's SHA-256 hash (`(Get-FileHash <zip> -Algorithm SHA256).Hash`) with the hash
provided by the vendor. If they differ, stop and tell the user the file is corrupt or not the original.
The delivery may also carry a `SHA256SUMS.txt` next to the zip with the same hash; it is a convenience,
not the reference, and the download is not suspect when it is absent.

*Done when:* `$repo` is under `%USERPROFILE%\.agents\skills\solidworks-cli`.

```powershell
$repo = '<folder holding this INSTALL.md>'
Test-Path "$repo\scripts\init.ps1"          # must be True
```

If the folder sits elsewhere (Downloads, Desktop), propose moving it to
`$HOME\.agents\skills\solidworks-cli`, and move it only after the user agrees. Never overwrite an existing
folder of that name; ask first.

## 2. Unblock the download

**Installed with the one-line bootstrap?** `irm https://startautomation.com.br/solidworks-cli/install.ps1 | iex`
already verified the hash, cleared the download mark on the zip, extracted to
`$HOME\.agents\skills\solidworks-cli`, and ran step 5. Skip to step 4 to read the gates, then step 6.
The user double-clicked `install.cmd` instead? Same result (`scripts\install-from-zip.ps1`: copy to that
folder, unblock every file, run step 5).

A zip downloaded by a browser or received by email carries a `Zone.Identifier` stream, and PowerShell may
refuse blocked scripts. Clear it on the zip **before** extracting:

```powershell
Unblock-File <zip>            # before extracting
```

If the files are already extracted, sweep the folder instead.
*Done when:* the check below prints nothing.

```powershell
Get-ChildItem $repo -Recurse -File | Where-Object { Get-Item $_.FullName -Stream Zone.Identifier -ErrorAction SilentlyContinue } | Select-Object -First 3
Get-ChildItem $repo -Recurse -File | Unblock-File    # fix
```

## 3. Prerequisites

*Done when:* all three checks succeed.

```powershell
pwsh -NoProfile -Command '$PSVersionTable.PSVersion.Major'    # 7 or higher
Test-Path 'HKLM:\SOFTWARE\SolidWorks'                          # True (SOLIDWORKS installed)
Test-Path 'HKLM:\SOFTWARE\Classes\SldWorks.Application'        # True (COM server registered)
```

- **Windows 10/11 x64** with **.NET Framework 4.8** (preinstalled on Windows 10 1903+ and Windows 11).
- **No `pwsh`:** offer `winget install --id Microsoft.PowerShell`. Needs the user's yes. Open a new shell
  after installation.
- **No SOLIDWORKS / COM registration:** SolidWorks-CLI drives the user's own licensed SOLIDWORKS
  installation through its public COM API and ships zero SOLIDWORKS binaries. If SOLIDWORKS is not
  installed or its COM registration is broken, stop and ask the user to install or repair SOLIDWORKS first.
- **No extra runtime dependencies:** Python is not required, no Windows local group membership is required,
  no scheduled tasks are created, and no administrator (UAC) elevation is needed.
- **Multiple Windows accounts on one machine:** each user account installs cleanly in its own profile
  (`%USERPROFILE%\.agents\skills\solidworks-cli`) without interfering with other accounts.

## 4. Diagnose (read-only)

```powershell
pwsh -NoProfile -File "$repo\scripts\init.ps1" -Check -Json
```

Read the JSON by field name: `ok`, `nextAction`, and the first `gates[]` entry with `applicable=true` and
`ok=false`. Exit 1 still prints valid JSON. This output contains no user name, host name, or CAD model
name, so it is safe to share with the vendor.

| Failing gate | Action |
|---|---|
| `os` | Windows 10/11 x64 only. Stop; report. |
| `pwsh` | Step 3 (`winget install --id Microsoft.PowerShell` after user confirmation). |
| `solidworks` | No licensed SOLIDWORKS installation detected in the registry. Stop; inform user. |
| `com` | `SldWorks.Application` COM ProgID not registered. Ask user to repair SOLIDWORKS installation. |
| `runtime` | Binary missing or manifest mismatch. Do not patch; ask vendor for a clean zip. |
| `path`, `home` | Run step 5. |
| any other | Follow its `hint`; ask user before installing any external software. |

When the user needs to send diagnostics to the vendor, run:

```powershell
pwsh -NoProfile -File "$repo\scripts\support.ps1" -Apply
```

Without `-Apply`, `support.ps1` only previews what it would collect. The diagnostic bundle is **redacted by
default**: Windows user names, `C:\Users\<name>` paths, and CAD model names/paths become `<user>` /
`<model>`, including recent call arguments. `-Raw` keeps original text. The user inspects the file and
sends it manually; nothing is transmitted automatically.

## 5. Install

*Done when:* `init.ps1 -Check -Json` returns `"ok": true`.

No UAC prompt will appear. Everything runs strictly in user space: it adds `$repo\scripts` (containing the
`solid.exe` shim) to the User `PATH`, sets `SOLID_CLI_HOME`, verifies the runtime manifest, creates skill
junctions for Claude Code and Codex, checks for `solid.lic`, and prepares `./AGENTS.md` sync.

```powershell
pwsh -NoProfile -File "$repo\scripts\init.ps1"
```

Or, once `solid` is on User `PATH` (in a new shell, or immediately via the shim):

```powershell
& "$repo\scripts\solid.ps1" init
```

Run step 4 again to confirm `"ok": true`. `init` is idempotent and safe to re-run.

## 6. License

*Done when:* `solid version` reports `license.status` equal to `valid`.

- **14-day free trial (`solid.lic`):** requested at `https://startautomation.com.br/solidworks-cli/` with a
  verified corporate email. The first gated verb activates it on this machine for **14 days**
  (`license.trial` and `license.remaining` in `solid version`). When the trial ends, every gated call
  refuses with this machine's `machineId` and `carlos@startautomation.com.br`.
- **Perpetual license (`solid.lic`):** purchased at `https://startautomation.com.br/solidworks-cli/`
  (launch batch: R$ 850 per machine, limited to the first 20 licenses). A self-activating perpetual grant
  carries no `machineId` and **binds on its one online activation** (`license.activation: server`). A machine-bound perpetual grant already lists your `machineId`. Either way, a paid
  license **never expires**; it activates online once, then needs no network. One license covers
  **one machine** under the EULA; hardware replacement is a free reissue (up to twice per license year:
  email `license.machineId` from `solid version` to `carlos@startautomation.com.br`).

**A `machine=any` licence (trial or paid) is activated online once, then runs fully offline.** The install
or the first gated verb sends one HTTPS `POST` to `https://startautomation.com.br/solidworks-cli/activate`:

```json
{ "v": 1, "machineId": "0123456789ABCDEF", "serial": "<licence serial>", "nonce": "<32 hex>", "board": "<16 hex>", "kind": "trial" }
```

`board` is a hash of the mainboard UUID and `kind` is `trial` or `perpetual`. That is the whole request: no
file name, path, user name, hostname or drawing/model content. The signed answer is stored in
`%LOCALAPPDATA%\solid-cli\activation.json`; while it is valid nothing else is sent. A trial asks again only if
its clock record is lost. Without one successful activation nothing runs. A licence issued for a listed
machine id never makes a network call.

Check the current status:

```powershell
& "$repo\scripts\solid.ps1" version
```

Place `solid.lic` unchanged in `$repo` (or set the `SOLID_LICENSE` environment variable to its full path).

| `license.status` / message | Action |
|---|---|
| `solid.lic not found` | Show the user `license.machineId` (16 hex chars) and direct them to `https://startautomation.com.br/solidworks-cli/` (trial or purchase) or the vendor. Copy the received `solid.lic` unchanged into `$repo` and re-check. |
| `issued for another machine` | The file belongs to another PC. Show this PC's `license.machineId` for reissue. Do not edit the file. |
| `expired on <date>` | Inform the user the license expired; direct them to the vendor for renewal or purchase. |
| `signature does not match` | File altered or wrong issuer. Ask for a fresh original copy. |
| `requires one internet connection to activate` | Allow outbound HTTPS to `startautomation.com.br` once and run `solid env`. |
| `already used a trial` / `already activated on another machine` | Show the message and `license.machineId`; only the vendor can resolve it. |
| `carries no serial` | Grant predates activation v1. Ask the vendor for a current grant. |
| `system clock is behind` | Inform the user the Windows clock is set behind. Do not alter the clock or registry. |

- **`solid version` reports; it does not activate.** Run `solid env` once (Ring 0, touches no CAD
  document) and then `solid version` reads `activation: server`.
- **Sealed Knowledge Base (`solid-kb1`):** `docs/COM-QUIRKS.md`, `docs/SPEC-DESIGN.md`, and `recipes/` are
  encrypted for licensed users (first line starts with `solid-kb1`). Read them through `solid kb <file>`
  (add `--full` for long files). They unlock automatically once this step passes.

## 7. Verify the installation

*Done when:* all three commands succeed and `solid version` shows `license.status: valid`.

```powershell
pwsh -NoProfile -File "$repo\scripts\init.ps1" -Check -Json     # "ok": true
& "$repo\scripts\solid.ps1" version                              # license.status: valid, verbs count
& "$repo\scripts\solid.ps1" env                                  # Ring 0: SOLIDWORKS installs, COM ok
```

## 8. Smoke test with the human

Ask the user to open a **disposable test part** (a copy, never a production original) in SOLIDWORKS under
the **same Windows user and same elevation level** as this shell.

*Done when:* all four commands below exit 0 and leave the original model untouched.

```powershell
& "$repo\scripts\solid.ps1" sessions                                         # Ring 0: lists the live PID
& "$repo\scripts\solid.ps1" info                                             # Ring 1: revision + active doc
& "$repo\scripts\solid.ps1" features                                         # Ring 1: feature tree (read-only)
& "$repo\scripts\solid.ps1" set-custom-prop --name ZZ_Smoke --value 1        # dry-run: writes nothing
```

Notes:
- If `sessions` returns an empty list while SOLIDWORKS is visibly open, check elevation: SOLIDWORKS and
  the CLI must run at the same privilege level (both standard user, never one elevated).
- If two SOLIDWORKS sessions are open, pass `--pid <PID>` (shown by `solid sessions`).
- Ring 1 takes a machine-wide mutex (`Global\SolidWorksCli.Ring1`): run one Ring-1 call at a time; a
  concurrent call returns `ring1-busy` (exit 1).
- Never run `--apply` during the smoke test unless the user explicitly created a sandbox copy first with
  `solid sandbox --file "<test part>.SLDPRT" --apply`.

## 9. Agent discovery and finish

- This folder holds `SKILL.md` and `AGENTS.md`. Running `solid init` automatically creates junctions in
  host skill roots (`~\.claude\skills\solidworks-cli` for Claude Code, `~\.codex\skills\solidworks-cli` for
  Codex) without copying the folder or overwriting existing directories.
- **Sync `AGENTS.md` into the user's CAD project folder** so every future agent session automatically loads
  SolidWorks-CLI's operational invariants (rings, ROT, persistent geometry references, dry-run/sandbox):

```powershell
solid init --project          # run from the user's project folder (or: solid init --dir <path>)
```

  This is safe and idempotent: it creates `./AGENTS.md` if absent, updates only its managed
  `<!-- BEGIN SOLIDWORKS-CLI AGENTS -->` block when refreshed, or appends that block to an existing
  `./AGENTS.md` without modifying the user's own rules.
- Deliver a concise final report to the user (one line each): steps completed, steps waiting on the human,
  and next action. State "installation complete" only when steps 7 and 8 pass.
- For unresolved failures, run `pwsh -NoProfile -File "$repo\scripts\support.ps1" -Apply` and ask the user
  to send the redacted bundle to `carlos@startautomation.com.br`.

After installation, read `SKILL.md` and `AGENTS.md` before the first real engineering task.

## 10. Update

Update in place with a single command:

```powershell
solid update
```

`solid update` fetches the latest signed/verified package (or applies a local zip with
`solid update --zip <path>` for offline machines), verifies its SHA-256 hash, replaces the binaries and
scripts cleanly, and preserves `solid.lic`, `workspace/`, and user policies (`workspace/policy.json`).
Refresh active project folders afterwards with `solid init --project`.

Manual fallback (air-gapped stations): extract the new zip to a clean folder under
`%USERPROFILE%\.agents\skills\`, copy `solid.lic` (and `workspace\policy.json` if used) from the old folder,
run `pwsh scripts/uninstall.ps1 -Apply` in the old folder, then run `pwsh scripts/init.ps1` in the new
folder and delete the old folder last.

## 11. Uninstall

No terminal: double-click `uninstall.cmd` (next to `install.cmd`). It shows what will go, asks `S/N`, then runs the `-Apply` below. The folder and the license file stay, so `install.cmd` later finds the license in place.

Preview what will be removed (dry-run, changes nothing):

```powershell
pwsh -NoProfile -File "$repo\scripts\uninstall.ps1"
```

Apply clean user-space removal (zero UAC):

```powershell
pwsh -NoProfile -File "$repo\scripts\uninstall.ps1" -Apply
```

`uninstall.ps1 -Apply` removes, for the current Windows account only:
- the User `PATH` entry pointing at `$repo\scripts`;
- the User environment variable `SOLID_CLI_HOME`;
- the skill junctions (`~\.claude\skills\solidworks-cli`, `~\.codex\skills\solidworks-cli`);
- local logs (`workspace\telemetry.tsv`; pass `-KeepLogs` to preserve them);
- `%LOCALAPPDATA%\solid-cli`.

The license clock witness in `HKCU:\Software\solid-cli` remains so uninstalling cannot reset a trial clock.
`uninstall.ps1` never deletes the installation folder itself, `solid.lic`, or your CAD files; delete the
folder manually afterwards. A second run reports nothing left.
