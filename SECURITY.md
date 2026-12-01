# Security Policy

## Scope

This repository (`Codyte/SolidWorks-CLI`) is the **public showcase and documentation repository** for
**SolidWorks-CLI**, a proprietary commercial product by **START Automação Industrial Ltda**
(CNPJ `67.756.261/0001-07`). Source code is private and is not hosted here.

This policy covers security issues affecting:

- Public documentation and distribution links published in this repository;
- The commercial SolidWorks-CLI Windows x64 binary package (`solid.exe`, `scripts/solid.ps1`, installers,
  and update mechanisms);
- License verification and the trial-only activation endpoint at `startautomation.com.br`.

## Trust Boundaries

The following behaviors are explicit security and safety boundaries in SolidWorks-CLI. Any verified
bypass of these boundaries is treated as a security vulnerability:

1. **Dry-run default on every write verb:** No write verb may mutate an open CAD model or write a file
   on disk unless `--apply` is explicitly passed.
2. **Sandbox and `workspace/policy.json` enforcement:** Write verbs with `--apply` must refuse targets
   outside `workspace/` (and configured `writable` paths) unless `--confirm` is explicitly passed.
   Any path under a `readOnly` folder in `workspace/policy.json` must be refused unconditionally —
   even with `--confirm` and even in dry-run mode (`read-only-path`).
3. **ROT same-user / same-elevation boundary:** SolidWorks-CLI attaches exclusively through the Windows
   Running Object Table (ROT) under the caller's own user session and elevation level, never elevating
   privileges and never spawning hidden sessions via `CreateObject`.
4. **Command and argument injection:** Untrusted paths, feature names, or options passed through
   `solid.exe`, `scripts/solid.ps1`, `batch`, or the install/update scripts must not allow shell or
   argument injection.
5. **Clean packaging guarantee:** Shipped commercial archives must never contain Dassault Systèmes /
   SOLIDWORKS binaries or interop libraries, private signing keys, or unredacted customer/development data.
6. **Offline perpetual license promise & minimal trial payload:**
   - A **paid perpetual `solid.lic`** must **never** make any network call at any point in its life.
   - A **14-day free trial `solid.lic`** makes at most **one** HTTPS `POST` call on first run to
     `https://startautomation.com.br/solidworks-cli/activate` with strictly four JSON fields:
     ```json
     { "v": 1, "machineId": "0123456789ABCDEF", "serial": "<grant serial>", "nonce": "<32 hex>" }
     ```
     No CAD file name, model content, local path, Windows username, or hostname may ever be transmitted.
     Any unexpected network call or extra payload field is a security bug.

## Out of Scope

- Vulnerabilities inside SOLIDWORKS itself or other Dassault Systèmes software (report directly to
  Dassault Systèmes).
- Intentional destructive edits performed by an authorized local user who explicitly passes
  `--apply --confirm` on a writable path.
- Trial abuse relying on provisioning a fresh VM with a new verified corporate email address,
  or on restoring old local clock records (documented design tradeoff to run offline after activation).

## Reporting a Vulnerability

Please do **not** open a public GitHub issue for security vulnerabilities. Report privately via either:

- **GitHub Security Advisories:** [https://github.com/Codyte/SolidWorks-CLI/security/advisories/new](https://github.com/Codyte/SolidWorks-CLI/security/advisories/new)
- **Email:** `carlos@startautomation.com.br`

Please include:

- SolidWorks-CLI version (`solid version`), Windows version, and SOLIDWORKS version;
- Minimal steps to reproduce;
- Expected vs. observed behavior.

Do **not** attach proprietary client CAD models. Use minimal synthetic geometry or a redacted diagnostic
bundle generated with `pwsh scripts/support.ps1 -Apply`.

We aim to acknowledge security reports within **2 business days** and coordinate remediation before any
public disclosure.
