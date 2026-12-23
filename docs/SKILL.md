---
name: solid
description: SOLIDWORKS COM CLI (JSON, R0/1).
allowed-tools: Bash(solid init:*) Bash(solid help:*)
---

> **Reference mirror** — Operating manual shipped inside the official SolidWorks-CLI installer package (https://startautomation.com.br/solidworks-cli/). Do not run commands from this showcase repository without installing SolidWorks-CLI first.

<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L14     405B  solid -->
<!--   L20     1.5K  0. The working loop: boot, map, dry run, apply on a sandbox, verify -->
<!--   L48     770B  Feedback loop (`solid feedback`) -->
<!-- ======================= END NAV INDEX ======================= -->

# solid
Boot: shell `solid init --brief`; `codyte` MCP daemon `env`/`sessions`. Docs: `AGENTS.md`, `references/operations.md`.
Ring-0 offline (SOLIDWORKS closed): `offline-info`, `offline-props`, `offline-configs`, `offline-refs`, `offline-bom`, `offline-thumb`, `offline-scan`.
`help --json` | `help --search` | `help <v> --schema`.
Shim only; 1 R1 call; dry-run; exit 0/1/2/3/4.
<!-- BEGIN AGENTS-0 -->
## 0. The working loop: boot, map, dry run, apply on a sandbox, verify

1. **Boot**: run `solid init --brief` (Ring 0) and follow its `nextActions` in order.
2. **Classify**: read-only (`info`, `features`, `dims`, `bom`, `spec-show`) vs write (any edit or build).
3. **Map**: run `solid help --search "<intent>"` (PT/EN, Ring 0) or `solid help --index` to pick verbs, then one `solid batch --inline "..."`
   (or `info` / `doctor`) to gather open docs, features, components, and dims in one attach.
4. **Dry run first**: run every write verb without `--apply` (or `build --plan`) to verify targets
   and options before touching the model.
5. **Apply on a sandbox**: copy the model with `solid sandbox --file <model> --apply` (or
   `pack-and-go`), then pass `--apply` (prefer one `batch --inline` for multi-step edits).
6. **Verify**: read back the changed state (`check`, `features`, `dims`, `mass-props`) in the same
   batch or one follow-up read.
7. **Pace & budget**: one ring-1 call at a time (§4.1); keep output small (`--pick`, `--digest`,
   `--out-file`, §2, §8) so the session stays well within the context window.
<!-- END AGENTS-0 -->
<!-- BEGIN AGENTS-MAP -->
- §0 The working loop: boot, map, dry run, apply on a sandbox, verify
- §1 Always call the shim
- §2 Output contract
- §3 Rings
- §4 Invariants
- §5 Option contract
- §6 Verb count
- §7 Sandbox and test models
- §8 Encoding and paths
- §9 COM quirks
<!-- END AGENTS-MAP -->
<!-- BEGIN START-CLI FEEDBACK -->
## Feedback loop (`solid feedback`)

Log real CLI bugs, gaps, and workarounds in `workspace/feedback.md` while working, never agent typos, never interrupting. At the end of a block offer to send. When the user asks to send feedback (also from the trial e-mail): run `solid feedback --draft --apply` (or `--draft` alone to preview read-only), read the draft, drop false positives, add the user's own opinion in `## O`, then run `solid feedback --file workspace/feedback.md --archive --apply`. The request is the approval, unless the user asked to read it first: then show the preview text and wait. For one remark use `solid feedback --note "..."`. Never invent an opinion for the user; ask for it in one short question if they gave none.
<!-- END START-CLI FEEDBACK -->
