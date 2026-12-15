<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L27     947B  solid 2.0 — spec, build, verify (design) -->
<!--   L35     3.0K  0. Summary of decisions -->
<!--   L49      19B  1. Spec format -->
<!--   L51     7.3K  1.1 Annotated example: single-cylinder engine skeleton -->
<!--   L177    5.0K  1.2 Field rules -->
<!--   L243    8.5K  2. Compiler (`solid build SPEC`) -->
<!--   L330     29B  3. Incremental reconcile -->
<!--   L332    1.2K  3.1 Manifest (`workspace/build/<spec>/manifest.json`) -->
<!--   L354    1.1K  3.2 Hashing -->
<!--   L368    1.2K  3.3 The four change classes (cheapest first) -->
<!--   L381    991B  3.4 Dependency graph -->
<!--   L396    404B  3.5 Plan output (`build SPEC --plan`, the default dry run, ring 0) -->
<!--   L405    689B  3.6 Execution, rollback -->
<!--   L416    710B  3.7 Drift and `--adopt` -->
<!--   L427     20B  4. Requirements -->
<!--   L429    1.1K  4.1 Grammar -->
<!--   L449    426B  4.2 `solid verify SPEC` -->
<!--   L456    748B  4.3 Report -->
<!--   L472    3.0K  5. Motion sweep (`motion-sweep`, and the sweep engine `verify` uses) -->
<!--   L513    2.2K  6. Agent ergonomics -->
<!--   L545    2.1K  7. Risks and open questions -->
<!--   L570    4.1K  8. 2.0 plan -->
<!-- ======================= END NAV INDEX ======================= -->

# solid 2.0 — spec, build, verify (design)

Status 2026-11-22 (v0.27.0): design of 2026-11-18 plus what shipped. Plan steps 1-8 are built (`spec-check`, `spec-show`, `spec-set`, `spec-extract`, `build` with `--plan`/`--apply`/`--deep`/`--adopt`/`--force`, `equation`, `revolve`, `datum`, `chamfer`, `set-material`, `new-assembly`, `mate`, `close --discard`); steps 9-12 are not: no `motion-sweep` or `verify` verb exists and there is no 2.0.0 release (section 8). `SPEC` in the examples below stands for the real option `--spec FILE`. Target: `docs/PRODUCT.md` "Beyond 1.0" (A, A1, B-F) and the 2.0
milestone. Binding rules carried over unchanged: persistent references only, one ring-1 caller, dry run
by default, sandbox + `workspace/policy.json`, `save` is the only verb that writes a file, help line is
the only contract. Choices were judged by correctness and reversibility, simplicity, fit for an agent,
and COM call cost, in that order.

## 0. Summary of decisions

| # | Decision | Rejected alternative (why) |
|---|---|---|
| D1 | One JSON spec file per product; collections keyed by id (objects), only feature lists ordered (arrays). | YAML or a text DSL (a second format; parsers the agent cannot validate offline as cheaply). A spec per subassembly file (more files to keep consistent; `spec-show --node` gives the slicing instead). |
| D2 | Every numeric value is a **named dimension**; any value change is class 2 (one dimension or equation write), never a feature rebuild. The node hash excludes values. | Hash resolved values (bore change reclassifies every feature it touches as class 3). |
| D3 | Parameters live in **one external equation file** (`build/<spec>/equations.txt`) linked by every document; a parameter edit is a text write offline plus a rebuild of the documents that use it. | A skeleton part with in-context references (external refs, slow, fragile on rename). Global variables copied into each document (N writes per change, N chances to diverge). Fallback if linking misbehaves: per-document writes through the same `equation` verb (S4 measures it). |
| D4 | Mates and requirements reference **named datums** (planes, axes, points) declared in parts; face **selectors** (feature id + surface filter) only where a datum cannot express it (cam lobe). The spec never holds a persistent ID; the manifest does. | Persistent IDs in the spec (opaque, model-state, not writable by an agent). Selection indices (forbidden: standing rule). |
| D5 | Class 3 = **truncate and replay**: roll back to the first changed feature of that part, delete it and every later managed feature, recreate them in order. | In-place `ModifyDefinition` per feature type (code per feature type, and downstream sketches on changed faces still need repair). Add in-place editing per type only when a measured replay is too slow. |
| D6 | The compiler lowers a spec to an **item list run by the existing `batch` runner** (items gain an `id`); it never calls COM itself. Recipes are spec fragments, not batch files. | A second executor (two verb tables). Recipes as batch templates with `${var}` (no ids, no hashes, no equation linkage). |
| D7 | `spec-check` and `build --plan` are **ring 0**: offline, no SOLIDWORKS, from spec + manifest + file hashes. Only `--deep` drift reads the model. | Plan in ring 1 (an agent could not iterate on a spec while another agent holds the session). |
| D8 | Build is a **transaction on disk**: nothing is saved until every item succeeded; on failure the touched documents are reloaded from disk and the manifest is not written. | Save per document as you go (a failure halfway leaves disk and manifest inconsistent). |
| D9 | `motion-sweep` drives a mate value (no Motion license), checks only the pairs requirements name, with a box prefilter and coarse-to-fine refinement. | Interference of the whole assembly per step (O(all pairs), 100 s class per step on real parts). SOLIDWORKS Motion (Premium licence; position-only kinematics does not need it). |

## 1. Spec format

### 1.1 Annotated example: single-cylinder engine skeleton

Abbreviated where repetitive (`...`). Units: mm, deg, g unless a value says otherwise.

```jsonc
{
  "solidSpec": 1,                       // format version; the compiler refuses an unknown major
  "name": "single-cyl",                 // build folder: workspace/build/single-cyl/
  "units": { "length": "mm", "angle": "deg", "mass": "g" },

  // Parameters: number = driving value, "=expr" = derived. All go to equations.txt (D3).
  "params": {
    "bore": 86, "stroke": 86, "rodLength": 143,
    "pinD": 20, "crankPinD": 42, "mainD": 50, "compHeight": 32, "deckClear": 0.8,
    "valveInD": 34, "valveExD": 29, "valveLift": 9, "valveStemD": 6,
    "camBase": 36, "crankPulleyD": 40,
    "camPulleyD": "= crankPulleyD * 2",                     // 2:1 timing drive
    "deckHeight": "= stroke/2 + rodLength + compHeight + deckClear",
    "chamberVol": { "value": 52000, "unit": "mm3" },        // explicit unit beats the default
    "compressionRatio": "= (pi/4*bore^2*stroke + chamberVol) / chamberVol",
    "centreDist": 180
  },

  // Parts: either a recipe call or a feature list. Key = id (D1).
  "parts": {
    "block": {
      "material": "Aluminum Alloy 356.0-T6",
      "features": [                                          // ORDER = tree order (only ordered list)
        { "id": "body",   "op": "extrude",
          "sketch": { "on": "top", "profiles": [ { "rect": [0, 0, "= bore+40", "= bore+60", 6] } ] },
          "depth": "= deckHeight" },
        { "id": "boreCut", "op": "extrude", "cut": true, "reverse": true,   // a cut heads along +normal of its sketch plane; reverse flips it (down into the deck)
          "sketch": { "on": { "datum": "deck" }, "profiles": [ { "circle": [0, 0, "= bore"] } ] },
          "depth": "= stroke + compHeight + 10" },
        { "id": "mainBore", "op": "extrude", "cut": true, "both": true,
          "sketch": { "on": "front", "profiles": [ { "circle": [0, 0, "= mainD + 2"] } ] },
          "depth": 200 },
        { "id": "deck",    "op": "datum", "plane": { "offset": "top", "by": "= deckHeight" } },
        { "id": "cylAxis", "op": "datum", "axis":  { "planes": ["front", "right"] } },
        { "id": "crankAxis", "op": "datum", "axis": { "planes": ["top", "right"] } }
      ]
    },
    "crank":  { "recipe": "crankshaft@1", "args": { "mainD": "= mainD", "pinD": "= crankPinD",
                "throw": "= stroke/2", "pulleyD": "= crankPulleyD" } },  // recipe declares datums mainAxis, pinAxis, phase
    "rod":    { "recipe": "conrod@1",  "args": { "centres": "= rodLength", "bigD": "= crankPinD", "smallD": "= pinD" } },
    "piston": { "recipe": "piston@1",  "args": { "d": "= bore - 0.08", "pinD": "= pinD", "compHeight": "= compHeight" } },
    "pin":    { "features": [ { "id": "shaft", "op": "extrude",
                "sketch": { "on": "right", "profiles": [ { "circle": [0, 0, "= pinD"] } ] },
                "depth": "= bore - 14", "both": true },
              { "id": "axis", "op": "datum", "axis": { "planes": ["front", "top"] } } ] },
    "head":   { "features": [ "..." ] },                    // deck face, two valve guides, chamber
    "valveIn": { "recipe": "poppetValve@1", "args": { "headD": "= valveInD", "stemD": "= valveStemD" } },
    "valveEx": { "recipe": "poppetValve@1", "args": { "headD": "= valveExD", "stemD": "= valveStemD" } },
    "cam":    { "recipe": "camshaft@1", "args": { "base": "= camBase", "lift": "= valveLift",
                "lobes": [ { "id": "in", "phase": 110 }, { "id": "ex", "phase": -110 } ],
                "pulleyD": "= camPulleyD" } },
    "belt":   { "recipe": "timingBelt@1", "args": { "d1": "= crankPulleyD", "d2": "= camPulleyD",
                "centres": "= centreDist", "width": 12 } }
  },

  // Standard parts: resolved from a library folder of configured parts (config = size).
  "standard": {
    "mainBearing": { "lib": "bearings/6206", "config": "6206-2RS" },
    "headBolt":    { "lib": "iso4762", "config": "M8x60" }
  },

  // Assemblies: key = id; "root" marks the top. Components keyed by instance id.
  "assemblies": {
    "crankTrain": {
      "flexible": true,                                     // solved as flexible in the parent (motion)
      "components": {
        "crank": { "part": "crank", "fixed": true },
        "rod": { "part": "rod" }, "piston": { "part": "piston" }, "pin": { "part": "pin" }
      },
      "mates": {
        "rodOnPin":   { "type": "concentric", "a": "rod.bigAxis",   "b": "crank.pinAxis" },
        "rodPlane":   { "type": "coincident", "a": "rod.mid",       "b": "crank.mid" },
        "pinInRod":   { "type": "concentric", "a": "pin.axis",      "b": "rod.smallAxis" },
        "pinInPiston":{ "type": "concentric", "a": "pin.axis",      "b": "piston.pinAxis" },
        "pinCentred": { "type": "coincident", "a": "pin.mid",       "b": "piston.mid" }
      }
    },
    "valvetrain": { "flexible": true, "components": { "cam": { "part": "cam" },
        "valveIn": { "part": "valveIn" }, "valveEx": { "part": "valveEx" } }, "mates": { "...": {} } },
    "engine": {
      "root": true,
      "components": {
        "block": { "part": "block", "fixed": true },
        "head":  { "part": "head" },
        "ct":    { "assembly": "crankTrain" },
        "vt":    { "assembly": "valvetrain" },
        "belt":  { "part": "belt" },
        "bearingL": { "standard": "mainBearing" }, "bearingR": { "standard": "mainBearing" },
        "bolts": { "standard": "headBolt", "pattern": { "count": 4, "on": "head.boltCircle" } }
      },
      "mates": {
        "crankMain":  { "type": "concentric", "a": "ct/crank.mainAxis", "b": "block.crankAxis" },
        "pistonBore": { "type": "concentric", "a": "ct/piston.axis",    "b": "block.cylAxis" },
        "headDeck":   { "type": "coincident", "a": "head.deck",         "b": "block.deck" },
        "timing":     { "type": "gear", "a": "ct/crank.mainAxis", "b": "vt/cam.axis", "ratio": "2:1" },
        "followIn":   { "type": "cam", "cam": { "face": { "of": "vt/cam.lobe_in", "surface": "other" } },
                        "follower": "vt/valveIn.tip" },
        "crankAngle": { "type": "angle", "a": "ct/crank.phase", "b": "block.right", "value": 0,
                        "driver": { "range": [0, 720] } }    // the sweep driver (section 5)
      }
    }
  },

  // Requirements: executable checks (section 4). Key = id.
  "requirements": {
    "valvePistonIn": { "minGap": ["engine/ct/piston", "engine/vt/valveIn"], ">=": 1.0,
                       "over": { "driver": "engine/crankAngle", "step": 10, "refine": 0.5 } },
    "valvePistonEx": { "minGap": ["engine/ct/piston", "engine/vt/valveEx"], ">=": 1.0, "over": "@valvePistonIn" },
    "rodBlock":      { "minGap": ["engine/ct/rod", "engine/block"], ">=": 2.0, "over": "@valvePistonIn" },
    "cr":            { "eq": "compressionRatio", "==": 10.5, "tol": 0.1 },          // offline
    "crInModel":     { "eq": "compressionRatio", "in": "head", "==": "= compressionRatio", "tol": 1e-6 },
    "rotMass":       { "mass": "engine/ct", "<=": 4500 },
    "noClash":       { "noInterference": "engine", "over": "@valvePistonIn",
                       "except": [ ["engine/bearingL", "engine/block", "press fit"],
                                   ["engine/bearingR", "engine/block", "press fit"] ] }
  }
}
```

The real file is plain JSON (no comments); `spec-check` strips nothing. Comments above are for this doc.

### 1.2 Field rules

**Ids.** `[a-z][A-Za-z0-9_]{0,39}`, unique among siblings, written once and never reused. A node's
full id is its path with `/` between scopes and `.` before a datum or feature: `engine/ct/piston`,
`block.deck`, `crank.pinAxis`. Recipe-expanded features get `<part>.<recipeFeatureId>` (`cam.lobe_in`).
A rename that must not rebuild carries `"was": "oldId"` for one build; the manifest re-keys and the
field is then dropped. Duplicate JSON keys are an error (`duplicate-key`), not last-wins.

**Values.** A number (default unit), `{ "value": n, "unit": "u" }`, or `"= expr"`. Expression grammar
(same subset SOLIDWORKS equations accept, so lowering is text to text):
`expr := term (("+"|"-") term)*`, `term := factor (("*"|"/") factor)*`, `factor := unary ("^" factor)?`,
`unary := "-"? atom`, `atom := number unit? | name | fn "(" expr ("," expr)* ")" | "(" expr ")"`,
`fn ∈ {sqrt, sin, cos, tan, atan, atan2, abs, min, max, int}`, constant `pi`. Names are params; no
geometry functions in params (keeps them offline-evaluable). Cycles are `param-cycle`.

**Parts.** Exactly one of `recipe` (`name@major` from `recipes/`, `args` bound by name, every recipe
param without default must be given) or `features`. Optional `material`, `props` (custom properties).
Feature `op` ∈ the write verbs of the CLI: `extrude` (with `cut`), `revolve`, `fillet`, `chamfer`,
`pattern`, `mirror`, `shell`, `hole`, `datum`; option names are the verb's own long options without
`--` (`cut`, `both`, `reverse`, `offset`, `depth`, `radius`). The help line stays the one contract:
`spec-check` validates a feature's keys against `Help.OptionsOf(op)`.

**Edge selector (fillet, chamfer; built).** `"edges": [ {"edge": E}, ... ]`, E a geometric selector in mm
in the part frame, resolved live against the model as built so far, never by index or order:
`{"c": [cx,cy,cz], "r": r}` for a closed circle (centre and radius), `{"from": [x,y,z], "to": [x,y,z], "len": L}`
for any other edge (end points in either order, length). Tolerance 0.02 mm on a coordinate or radius, 0.05 mm
+ 0.1 % on a length. Zero matches is `selector-empty`, several is `ambiguous`; the CLI form is
`fillet|chamfer --edge E` (`c:cx,cy,cz,r` or `x1,y1,z1,x2,y2,z2,len`), `--ref` stays for a persistent reference.
The extractor reads each fillet or chamfer with the model rolled back to just before it, so a feature that
follows another one (testimo1: a chamfer after a fillet) is selected in the state it really sees; a face
fillet, whose face sets do not read back, takes the edges the feature consumed (the body's edges before it
that no edge after it covers, the bar restored afterwards). A revolve carries `"axis": "X"|"Y"|"Z"`
(a principal centreline through the origin).

**Sketches.** Inline in the feature that consumes it (`"sketch": {...}`) or a standalone `op: "sketch"`
feature when two features share it. `on`: `front|top|right`, `{ "datum": id }`, or a face selector.
`profiles`: `rect [cx,cy,w,h,r?]`, `circle [cx,cy,d]`, `slot [x1,y1,x2,y2,w]`,
`poly [[x,y],...]` (closed, optional `"r"` corner fillet), `arc` segments inside `poly` as
`{"arc":[x,y,r]}`, `lobe {base, lift, nose, phase}` (circular-arc cam). Every number becomes a named
dimension `<slot>@<featureName>` (`w@body`, `d@boreCut`) so equations can target it before the
feature exists (D2).

**Datums.** `plane {offset: P, by: v}` | `{through: [axis, point]}`; `axis {planes: [P,Q]}` |
`{cylinder: selector}`; `point {at: [x,y,z]}`. Datums are features (ordered with the rest) and are
the preferred mate and requirement handles (D4).

**Face selector.** `{ "face": { "of": featureId, "surface": "plane|cylinder|cone|other",
"normal": [x,y,z]?, "at": mm?, "pick": "only|largest|max-x|...|min-z" } }`; resolves through `refs-of` +
`refs-list --surface/--normal` to exactly one face, else `selector-ambiguous` with the candidate count
or `selector-empty`. Default `pick` is `only`. `at` (planes, needs `normal`) is the plane's offset from the
origin along `normal`: it pins the face where the final-state area pick cannot (a face later features split or consumed).

**Assemblies.** `components` map instance id -> `part | assembly | standard`, optional `fixed`, `at`
`[x,y,z]` (initial placement only, mates win), `config`, `pattern {count, on: datum}`. `mates` map
id -> `type` ∈ coincident, concentric, distance (`value`), angle (`value`), parallel, perpendicular,
gear (`ratio`), cam (`cam` selector, `follower` datum/selector), limit (`min`,`max` on a distance or
angle). Mate refs are `<componentPath>.<datumOrFeatureId>`, or `{ "face": selector }` whose `of` is such a ref (a face mate, as spec-extract writes it). `driver` on a distance/angle mate
declares a sweep axis. `flexible: true` solves the subassembly as flexible in its parent
(`IComponent2.Solving`), required for any motion across levels.

**Standard parts.** `lib` is a path under the library root (`workspace/lib-std/`, configured parts,
one configuration per size), `config` the size. Toolbox is a later provider behind the same field
(open question Q3).

**Requirements.** Section 4.

## 2. Compiler (`solid build SPEC`)

Pipeline, all pure until the last stage:

1. **Parse + validate** (ring 0, `spec-check`): JSON, schema, ids, expression parse, unit check, name
   resolution (params, recipe args, datums, selectors' feature ids, component paths), option keys
   against help lines, param cycles. Output: the node graph.
2. **Expand recipes**: each `recipe@major` is a spec fragment (`recipes/<name>.json`: `recipe`, `major`, `params`
   (null = required, else the default) + `features`, datums being `op: datum` features); expansion inlines the
   features under their own ids (the `<part>.` prefix is only the full-id notation, so `crank.pinAxis` is the feature `pinAxis`),
   substitutes args into every `= expr`, and repeats `{"for": param, "features": [...]}` per array element (`{id}`, `index`).
   The expanded spec is re-checked by step 1. Expansion is a pure function, cached by (recipe file hash, args structure).
3. **Lower** to an item list (the existing `BatchItem` plus `id`), one document at a time:

| Spec node | Items (existing verb unless marked NEW) |
|---|---|
| part document | `new-part --out build/<spec>/<partId>.SLDPRT`; `equation --link equations.txt` (NEW) |
| `extrude` (+cut) | `sketch --on ... --name <id>Sk --rect/--circle ... --dim-names ...` (EXTEND: names, slot/poly/lobe) ; `extrude --sketch <id>Sk --name <id> ...` |
| `revolve` | `sketch ...` ; `revolve --sketch --axis --angle --name` (NEW) |
| `fillet`/`chamfer` | `refs-of --feature F --kind edge` resolve, then `fillet --ref ...` / `chamfer` (NEW) |
| `datum` | `datum --plane|--axis|--point ... --name <id>` (NEW) |
| expression value | `equation --add "\"w@body\" = \"bore\"+40"` (NEW), after the feature exists |
| `pattern`/`mirror`/`shell`/`hole` | NEW verbs from the 0.8/0.9 milestones |
| `material`, `props` | `set-material` (NEW, small), `set-custom-prop` |
| assembly document | `new-assembly --out` (NEW); `insert-component --file --at [--float]` (EXTEND: `--float`, `--config`) |
| mate | `mate --type T --a REF --b REF [--value] [--ratio] --name <id>` (NEW) |
| flexible subassembly | `component-solve --name --flexible` (NEW, or an `insert-component` option) |
| end of transaction | `save --apply` per touched document, children before parents |

Rules of the lowering:
- **Static.** Every name the later items need (sketch, feature, dimension, mate) is chosen by the
  compiler from the id, so the item list is complete before any COM call and `batch --check` can
  validate it. SOLIDWORKS locale names never appear (A23 lesson: use the name the verb sets).
- **Refs are late-bound items.** A selector lowers to a `resolve` pseudo-item the runner executes
  (refs-of/refs-list + filter, one call) whose output persistent ref feeds the next item through a
  slot `$ref:<selectorHash>`. This is the only runtime substitution the batch runner gains.
- **Ordering**: params (equations.txt) -> standard library parts copied -> parts in dependency order
  -> subassemblies bottom-up -> root assembly -> saves (children first). Within a part, tree order.
- **One open per document**: items are grouped by document; `open`/activate happens once per group.

Built (the verbs marked NEW in the table now exist, except `component-solve` and the `resolve` pseudo-item): only verbs that exist are emitted, in dry-run form; a spec node needing a missing verb or a
selector (the `equation` link of params, which are inlined as numbers; `copy-standard` of a lib-std part; `resolve` for a face or datum selector run at run time; a mate side or type it cannot express; a `lobe` sketch profile; a `pattern` or `hole` op) yields a `lower-unsupported`
diagnostic naming it and nothing else; a feature that needs a skipped node (its sketch, the datum its sketch sits on, a mirrored
feature) is skipped too, under the root cause's verb with a message starting `depends on` (step 26: emitting it failed `feature-not-found`
and rolled the whole build back). `poly` profiles lower to `sketch --poly` (`[x,y]` vertices, `{"arc":[x,y,r]}` segments). `batch` items take `id`; a token `$ref:ID[.PATH]` (longest prefix that is an item id) reads that item's result data.

New machinery, in total: the spec model + validator + expression evaluator + recipe expander + lowerer
(`Solid.Core`, pure, offline-tested), `id` and `$ref` slots in `batch`, and the verbs marked NEW.
The add-in transport (1.x) runs the same item list in-process; nothing here depends on it except the
sweep budget (section 5).

### 2.x Reverse (spec-extract)

`spec-extract --sweep R.json --out SPEC.json [--parts DIR]` (ring 0) is the pure mapper from
the raw sweep JSON of one document (`workspace/extract/<folder>/<file>.json`, pieces keyed by verb) to a master spec. The live
verb (`--file MODEL`, ring 1) only gathers the same pieces (each document activated once, the previous one restored, components gathered when the mapper asks for them) and calls it. What the mapper writes:

- **Params** `<partId>_<slot>_<feature>` (`D1@Sketch1` is not a legal param id, so `@` becomes `_`), mm: the extrude depth (`D1@<feature>`
  of part-dims) and every sketch dimension whose value equals exactly one profile size (circle diameter, rect w/h); other sketch numbers stay literals.
- **Ops**: `ProfileFeature` -> standalone `op: sketch` (circle from a full arc, rect from 4 axis-aligned lines, poly from any other closed
  line chain); `Extrusion|Boss` -> `extrude`, `Cut|ICE` -> `extrude` + `cut: true` (sketch = the feature's child sketch, `depth` = `= param`;
  from the node's `extrude` field: end 0 blind, 6 mid plane -> `both`, 1 on a cut -> `through-all` (no depth), `reverse`; a start offset, two
  directions or any other end condition is unresolved-ref with the code);
  `RefPlane` -> `datum` `plane {offset: <principal plane>, by}` when parallel to a principal plane (geometry from datum-geom, mm; the three
  default planes are builtins and skipped); `MaterialFolder` -> `material` unless it reads `<...>`.
- **Components** -> `parts` (extracted from the component's raw file, found by `--parts DIR`) or `assemblies` (children first), one part per
  distinct file; the top assembly is `root`.
- **Never in the spec**: scaffolding types (ModelNavi.Scaffolding plus AnnotationViewFeat, ConfigTableFolder, NativeConfigurationTableFeature,
  DetailFolder, ...) are skipped silently. Everything else goes to `OUT.unsupported.json` as `{type, name, reason, detail?}`:
  `unsupported-type` (a type with no op), `unresolved-ref` (Fillet, Chamfer, Shell, patterns, Mirror*, HoleWzd, Revolution/RevCut, RefAxis,
  RefPoint: the sweep JSON holds no edge, face, axis or feature references; a mate side, sketch plane or extrude end condition the
  fields below do not resolve), `suppressed`, `unsupported-sketch` (spline, ellipse, open chain, no profile). Never a guessed selection index.
- **Raw contract (25b), fields the readers add**: `sketch-read` `plane` = `{datum: "<SW plane name>"}` (a default plane maps to
  `front|top|right`, an extracted datum to `{datum: id}`) or `{face: {of: "<SW feature>", surface, normal?, at?, pick}}` (`on: {face}` with `of` = the
  feature's spec id; `pick` only|largest|smallest among that feature's faces of the same surface and normal, null when ambiguous; `at` (planes) =
  normal · a point of the face in mm; null pick and no `at` -> unresolved-ref). When GetReferenceEntity reports no face (type 0, the face was consumed
  by a later feature) the reader takes the sketch Z and origin from ModelToSketchTransform: the coplanar planar face of a non-RefPlane parent, else
  with one such parent `{of: it, surface: plane, normal: Z, at, pick: null}`; otherwise `{kind, normal, at, parents}`. The lowerer emits a plane face as
  `sketch --on face:<of>:<pick>[:nx,ny,nz][:at=MM]`, resolved live over the planar faces of the built feature `of` at that point of the tree;
  `features` nodes of type Extrusion|Boss|Cut|ICE carry `extrude: {end, end2?, depthMm, depth2Mm?, both, reverse, from}`; `mates` items carry
  `entities: [{component (Name2), refType, selType, face | datum}]` and `valueSI`. A mate (swMateType_e 0 coincident, 1 concentric, 2 perpendicular,
  3 parallel, 5 distance, 6 angle) becomes a spec mate whose sides are `<instancePath>.<front|top|right|datumId>` or `{face: selector}` with
  `of` = `<instancePath>.<featureId>` (spec-check validates `of` as a mate ref; the lowerer cannot build a face side yet and reports the mate);
  other types are unsupported-type, a side on an unextracted feature or datum unresolved-ref. A sweep piece read before a field existed is stale:
  `samples-sweep.ps1` re-reads only those pieces.
- Equations: `equation` entries have no sample yet, each is listed as `Equation` unsupported-type.

## 3. Incremental reconcile

### 3.1 Manifest (`workspace/build/<spec>/manifest.json`)

```json
{
  "solidManifest": 1, "spec": "single-cyl", "specHash": "sha256:…", "cli": "2.0.0",
  "params": { "bore": { "expr": "86", "value": 86 }, "deckHeight": { "expr": "stroke/2+…", "value": 218.8 } },
  "documents": {
    "block": { "path": "build/single-cyl/block.SLDPRT", "fileHash": "sha256:…", "stateHash": "sha256:…",
               "params": ["bore", "compHeight", "deckClear", "deckHeight", "mainD", "rodLength", "stroke"] }
  },
  "nodes": {
    "block.boreCut": { "doc": "block", "kind": "feature", "index": 1, "name": "boreCut", "persistId": "B64…",
                       "struct": "sha256:…", "dims": { "sketch.profiles[0].circle[2]": { "expr": "bore", "value": 86 }, "depth": { "expr": "stroke + compHeight + 10", "value": 128 } } },
    "engine/crankAngle": { "doc": "engine", "kind": "mate", "name": "crankAngle", "struct": "sha256:…",
                       "refs": { "a": { "sel": "ct/crank.phase", "persist": "B64…" } } }
  },
  "requirements": { "rodBlock": { "inputs": "sha256:…", "status": "pass", "value": 3.41, "at": "2026-…" } }
}
```

Written atomically (temp file + rename) only at the end of a successful transaction.

### 3.2 Hashing

- **`struct` (per node)**: SHA-256 of the canonical JSON (sorted keys, no whitespace) of the node with
  every value slot replaced by its slot name, plus the `struct` of the nodes it references (datum,
  selector target, recipe file hash for expanded features). Values and expression text are **out**
  (D2). In: op, option flags, profile kinds and counts, `on`, refs, mate type, component source.
- **Values**: compared per slot (`dims` in the manifest), not hashed: a changed slot is a class-2 write.
- **`fileHash` (per document)**: SHA-256 of the saved file. Cheap, offline; the drift tripwire.
- **`stateHash` (per document)**: hash of what the build owns, read in one pass when opened: ordered
  (name, type, suppressed) of the managed features and mates, the equation list, the managed dimension
  values. Unmanaged GUI-only state (colors, view) is excluded so it never counts as drift.
- **Requirement `inputs`**: hash of the requirement node + the `stateHash` of every document its
  operands resolve to + the driver mate's struct. Same inputs -> cached result (section 4.3).

### 3.3 The four change classes (cheapest first)

| Class | Trigger | Action | Touches |
|---|---|---|---|
| 1 unchanged | struct and every slot value equal, file hash equal | nothing | nothing opened |
| 2 value | a param value or a slot value/expression changed | rewrite `equations.txt`; per affected document: open, `EditRebuild3`, check; a changed literal slot: `set-dim` (its rollback-on-worse-rebuild already exists) | documents whose `params` or slots changed |
| 3 structure | a feature's struct changed, added, removed, or moved | truncate and replay that part from the first differing index (D5); re-resolve dependents' refs | that part, then its assemblies' mates on it |
| 4 document | part source changed (recipe <-> features, recipe major), component added/removed/re-sourced | rebuild the document from scratch to a new file, replace the component (`ReplaceReference`), re-resolve mates on it | that document and the mates citing it |

Feature-list diff: walk old and new `[(id, struct)]` in order; the first index where they differ is the
replay point; everything before is kept untouched. Mates and components are maps: per-id add, delete,
edit (delete + add of that one mate).

### 3.4 Dependency graph

Built from two sources, unioned:
1. **Spec references** (offline): param -> dims using it (via expression names); feature -> datum /
   selector target; mate -> both components' datums; component -> part document; requirement ->
   components + driver mate. Gives the class-2 document set and the replay closure.
2. **Model references** (ring 1, recorded in the manifest at build time): each item that consumed a
   persistent ref stores it; after a class-3/4 change, every stored ref of a dependent is checked with
   `refs-resolve` (one call each). Valid -> kept; `ref-not-found` -> re-resolve through its selector
   from the spec; still nothing -> node error `ref-broken` naming the selector. Only broken refs are
   repaired; mates with a broken entity are deleted and re-added (`mate` by id).

Topological order over the union; a cycle (possible only through in-context refs, which the spec does
not allow) is a `graph-cycle` error at plan time (not built).

### 3.5 Plan output (`build SPEC --plan`, the default dry run, ring 0)

```json
{ "ok": true, "verb": "build", "dryRun": true, "data": {
  "classes": { "unchanged": 41, "value": ["bore"], "structure": [], "document": [] },
  "documents": { "open": ["block", "piston", "head", "crankTrain", "engine"], "save": ["…"], "untouched": 7 },
  "drift": [], "items": 23, "estimate": { "comCalls": 61 } } }
```

### 3.6 Execution, rollback

`build SPEC --apply` takes the ring-1 mutex once, backs up every document it will touch to
`workspace/backup/<spec>-<stamp>/`, runs the items, then saves (children first), then writes the
manifest. On any failed item: stop (fail-fast is mandatory for build), close every touched document
discarding changes (`close --discard`, built), restore
`equations.txt`, leave the manifest as it was. If a save fails halfway, restore the saved documents
from the backup. Result: disk is byte-identical to before the call or fully at the new state.
The build output lives only under `workspace/build/` (policy: writable); a build never targets a
policy read-only folder.

### 3.7 Drift and `--adopt`

- Ring 0 plan: a `fileHash` different from the manifest = `drift: [{doc, kind: "file"}]`; the plan
  refuses `--apply` for that document.
- `--plan --deep` (ring 1) opens drifted documents and diffs `stateHash` parts to say what drifted:
  `value` (a managed dimension or equation), `structure` (managed feature changed, deleted,
  suppressed), `foreign` (unmanaged feature added).
- `--adopt` writes **values** back into the spec (the slot's literal, or the param if the dimension is
  driven by a bare param) and refreshes the hashes. Structural or foreign drift is not adoptable in
  2.0: the agent edits the spec, or `--force` replays over it (the backup keeps the GUI work).

## 4. Requirements

### 4.1 Grammar

Each requirement is one object; exactly one check key, one comparator (`>=`, `<=`, `==`, `between`
`[lo,hi]`), optional `tol` (for `==`), optional `over`, optional `note`.

| Check | Operands | Value | Ring |
|---|---|---|---|
| `eq: expr` | params only | evaluated offline | 0 |
| `eq: expr, in: doc` | equation value read from that built document | number | 1, cheap |
| `mass: path` | component, subassembly or part | g (mass-props) | 1 |
| `cog: path`, `axis`, comparator on a coordinate | same | mm | 1 |
| `minGap: [a, b]` | two component paths | mm (ClosestDistance) | 1 |
| `noInterference: assembly` + `except: [[a,b,reason]]` | every pair under it | count of pairs not excepted | 1 |
| `bbox: path, axis` | size along x/y/z | mm | 1 |

`over: { driver, range?, step, refine? }` turns a static check into a sweep (section 5); `range`
defaults to the driver's declared range. `"over": "@otherReq"` shares that sweep: one sweep evaluates
every requirement that names the same driver, range and step (one pass, not one per requirement).
Without `over`, a geometric check runs at the as-built driver value.

### 4.2 `solid verify SPEC`

Selection: offline checks always run (free). A ring-1 check runs when its `inputs` hash differs from
the manifest's cached result or the result is absent; `--all` ignores the cache; `--only id,id` and
`--skip-sweeps` narrow it. Requirements sharing a sweep are grouped into one sweep job. Verify never
writes the model except the driver mate value, which it restores at the end (and on failure).

### 4.3 Report

```json
{ "ok": false, "verb": "verify", "data": {
  "summary": { "pass": 5, "fail": 1, "error": 0, "cached": 3, "ran": 4, "ms": 48120 },
  "results": [
    { "id": "valvePistonIn", "status": "fail", "value": 0.62, "limit": ">= 1.0", "unit": "mm",
      "worst": { "crankAngle": 358.5, "pair": ["engine/ct/piston", "engine/vt/valveIn"] },
      "sweep": { "coarse": 72, "refined": 9, "prefiltered": 51 }, "cached": false },
    { "id": "cr", "status": "pass", "value": 10.52, "limit": "== 10.5 ± 0.1", "cached": false }
  ] } }
```

`ok` is false when any requirement fails or errors; the exit code is 1. `--digest` keeps failures and
errors only plus the summary. Results are written to the manifest only by a successful verify.

## 5. Motion sweep (`motion-sweep`, and the sweep engine `verify` uses)

`motion-sweep --mate NAME --from A --to B --step S [--refine R] --pair a,b [--pair ...]
[--interference] [--gap G] [--file ASM]` (ring 1; read-only on disk; restores the mate value).

**Driving.** Each step sets the driver mate's value (`IDisplayDimension` of the angle/distance mate,
the same path as `set-dim`) and solves with `EditRebuild3`. Gear and cam mates propagate the motion.
Angle mates in SOLIDWORKS are 0..180 with a flip: the sweep maps θ in [0,720) to (value, flip) and
toggles the mate's alignment when crossing 180/360/540; for a 2:1 train the declared driver can sit
on the slow shaft with `scale: 0.5` so the crank's 720 deg is the cam's 360 deg (open question Q2:
measure which is stable). Steps go in one direction only (gear mates are relative; jumping back
would mis-phase the train).

**Sampling per step, per pair** (only pairs requirements name, never all pairs):
1. **Box prefilter**: component boxes (`IComponent2.GetBox`, one call each). If the box distance
   exceeds the requirement limit + margin, record the box distance as a lower bound and skip.
2. **Exact**: `IModelDoc2.ClosestDistance` between the two components' bodies (the `measure
   --component` path), or interference restricted to the pair (`interference` with a pair filter).

**Refinement.** Coarse pass at `step`; around every local minimum below `limit + 2·margin`, golden
section search down to `refine` deg (typically 6-10 extra steps per minimum). The report says
coarse/refined/prefiltered counts so the agent can see what was skipped.

**Cost model.** `T = N_steps · (t_solve + Σ_pairs (t_box + p_near · t_exact))`.
Measured anchor: `measure --component` takes ~100 s on a 1091-sheet-body part (STEP import), which
would make a 72-step sweep a day. What keeps it tractable:
- **Body count is the cost driver**, not the sweep: spec-built parts are one solid body each; imported
  or library parts are reduced to one solid (or a `sweep` simplified configuration: fillets, threads,
  text suppressed) before they enter a sweep. `motion-sweep` refuses a component above
  `--max-bodies` (default 20) with `too-many-bodies` and names it.
- **Box prefilter** removes most step×pair evaluations (valve and piston are far apart for ~80 % of
  the cycle). Box distance is a valid lower bound, so skipping never hides a failure.
- **Coarse-to-fine**: 72 coarse steps + ~10 per critical minimum instead of 1440 steps at 0.5 deg.
- **Requirement grouping**: one solve per step serves every pair of every grouped requirement.
- **Transport**: out of process each COM call costs marshalling (AGENTS 4.7); the step loop is the
  first thing to move into the add-in (1.x). Budget target for acceptance: the engine's full verify
  under 10 minutes out of process, under 2 with the add-in (to be measured in step 9).

Estimated engine sweep: 72 steps · (0.3 s solve + 6 pairs · (0.02 s box + 0.3 · 0.5 s exact)) ≈ 95 s
coarse + 3 minima · 10 steps ≈ 40 s. These are guesses until step 9 measures `t_solve` and `t_exact`.

## 6. Agent ergonomics

- **Read**: `spec-show SPEC [--node ID] [--depth N]` (ring 0) prints one node with its params resolved
  (expression + value), its dependents and its build state from the manifest. An agent never needs to
  read the whole spec to edit one feature. `spec-show SPEC --outline` is the spec's NAV INDEX: one
  line per node (`id  kind  L<start>-<end>  bytes`), so a targeted Read with offset/limit replaces
  reading the file whole. JSON takes no comment header, so navindex cannot embed one; the outline
  comes from the parser, which already knows ids and line positions (ruling 2026-11-18). `tree` (assembly mode) reads the built model
  per level.
- **Edit**: the agent edits the JSON with its own file tools; ids make the edit position-independent.
  `spec-set SPEC --param bore=88` (ring 0, tiny; `--apply` writes the file) covers the common one-value change without an
  editor round trip.
- **Validate offline first**: `spec-check SPEC` runs in milliseconds, needs no SOLIDWORKS and no mutex,
  and is what `build` runs first. Every error is located:

```json
{ "ok": false, "verb": "spec-check", "error": { "code": "spec-invalid", "message": "3 errors",
  "errors": [
    { "node": "parts/block.boreCut", "path": "/parts/block/features/1/depth", "code": "param-unknown",
      "message": "unknown name 'strok'", "near": ["stroke"] },
    { "node": "engine/followIn", "path": "/assemblies/engine/mates/followIn/follower",
      "code": "datum-unknown", "message": "valveIn has no datum 'tip'", "near": ["tipFace"] },
    { "node": "cr", "code": "requirement-fails-offline", "message": "compressionRatio = 9.81, wanted 10.5 ± 0.1" } ] } }
```

- **Build errors** are per node (shipped codes: `item-failed`, `ref-broken`, `drift-refused`; the `node-failed` shape is the target): `{ "code": "node-failed", "node": "cam.lobe_in", "item": 37,
  "verb": "extrude", "cause": { "code": "rebuild-failed", "message": "…" }, "next": "spec-show --node
  cam.lobe_in" }`. The batch item `id` is what makes this mapping free.
- **Compact output**: plan and verify list ids, not objects; `--digest` everywhere as today.
- **Loop**: edit -> `spec-check` -> `build --plan` -> `build --apply` -> `verify` -> read failures by
  id -> edit. Only the last three take the ring-1 mutex.

## 7. Risks and open questions

| Risk | Mitigation |
|---|---|
| Linked external equation file does not refresh on rebuild in every document type (assemblies, unopened parts) | step 5 measures it first; fallback per-document `equation` writes (D3), same plan classes |
| Truncate-and-replay is slow on long parts | features per part are tens, not thousands; measure in step 8; in-place edit per type as a later optimisation |
| Selector picks the wrong face after a structural change (topological naming) | datums first (D4); selectors must resolve to exactly one face or fail; the resolved ref and fingerprint go into the manifest and are compared on rebuild |
| Angle-mate flip and gear-mate phase drift over 720 deg | one-direction stepping; phase check at 0 and 720 (crank and cam back to start) as a built-in sweep assertion |
| Flexible subassemblies make the root solve slow | measure in step 7; subassemblies only one level deep for the engine |
| ClosestDistance cost on multi-body parts | `--max-bodies` guard, simplified configurations, single-solid import |
| A recipe change silently rebuilds every part using it | `recipe@major`: a new major is class 4 explicitly; a minor fix in place changes the recipe hash and is reported as class 3 for each user |
| Build output committed to git by mistake | output under `workspace/` (gitignored); the spec is the only tracked artifact |

Open questions that need the user:
- **Q1** Licensing: is the target machine's SOLIDWORKS Standard, Professional or Premium? Toolbox
  (Professional) and Motion/Simulation (Premium) change sections 1.2 "standard" and D.
- **Q2** Should the 720 deg crank sweep be accepted as two 360 deg cam-driven passes (simpler, stable),
  or must the crank angle mate itself be the driver?
- **Q3** Standard parts: is a curated `workspace/lib-std/` folder of configured parts acceptable for
  2.0, with Toolbox deferred?
- **Q4** Is the add-in transport (PRODUCT 1.x) a hard prerequisite for 2.0, or can 2.0 ship out of
  process with the sweep budget of section 5?
- **Q5** Drawings and the manufacturing package (PRODUCT F): in 2.0 scope as "BOM + one drawing per
  made part", or deferred to 2.1?

## 8. 2.0 plan

Lanes: **offline** = no SOLIDWORKS, any number of workers in parallel. **live** = the resource lane,
needs the session and the ring-1 mutex; one live worker at a time. Every step ends with
the offline test suite green and one case per new pure function.
Prerequisite verbs from 0.8/0.9 (chamfer, pattern, mirror, shell, revolve, hole) are listed where the
engine first needs them; any already shipped by then is skipped.

| # | Step | Lane | Done when |
|---|---|---|---|
| 1 | Spec model + `spec-check`: schema, ids, duplicate keys, expression parser/evaluator with units, name resolution, option keys from help lines, param cycles | offline | the engine spec in this doc (completed to a file `specs/single-cyl.json`) passes; 25 negative cases each return the expected `code` and JSON `path` |
| 2 | Recipe expander + recipes `crankshaft`, `conrod`, `piston`, `poppetValve`, `camshaft`, `timingBelt`, `@1` | offline | expansion of the engine spec is byte-stable (golden file) and every expanded feature passes step 1 checks |
| 3 | Lowerer + `batch` gains item `id` and `$ref` slots; `build --plan --emit FILE` | offline | the emitted item list matches a golden file and `batch --script FILE --check` reports zero invalid items, except verbs not yet built, listed by name |
| 4 | Manifest, hashing, classifier, ring-0 `build --plan`, `spec-show`, `spec-set` | offline | unit tests with fixture manifests: no change -> nothing opened; bore -> class 2 on exactly {block, pin, piston, head, crankTrain, engine} (pin's shaft depth is `bore - 14`); feature added -> class 3 replay index; part re-sourced -> class 4; edited file hash -> drift |
| 5 | `equation` verb (add, list, link external file, update from file) + `sketch --dim-names` and new profiles (slot, poly, arc, lobe) | live | on a `proj/` fixture copy: linked file edit + rebuild moves the dimension, recorded per document type (part, assembly, closed part) in ATRITO; lobe sketch fully defined |
| 6 | `revolve`, `datum`, `chamfer`, `set-material`, `close --discard` | live | crank, piston, valve recipes build in sandbox from step-3 items, `check` ok, datums named as in the spec |
| 7 | `new-assembly`, `insert-component --float/--config`, `mate` (coincident, concentric, distance, angle, parallel, perpendicular, gear, cam, limit), flexible subassemblies | live | crankTrain fixture built from items; `mates` shows every mate error-free; moving the angle mate 0 -> 90 moves the piston by the analytic slider-crank amount ± 0.01 mm |
| 8 | `build --apply`: transaction, backups, saves, manifest, ref re-resolution, `--plan --deep`, `--adopt` (values), `--force` | live | engine built from spec; second build opens nothing; bore 86 -> 88 is class 2 and opens only the step-4 set; an injected failing item leaves every file hash and the manifest unchanged |
| 9 | `motion-sweep`: driver stepping with flip handling, box prefilter, ClosestDistance per pair, coarse-to-fine, `--max-bodies`; times measured | live | crank-slider sweep finds the piston top dead centre gap to the deck within 0.05 mm of `deckClear`; phase check returns to start at 720 deg; measured `t_solve`, `t_exact` written into section 5 |
| 10 | `verify`: grammar, grouping of shared sweeps, cache by inputs hash, report | live (offline parts testable) | engine requirements all pass; valve made 3 mm longer -> `valvePistonIn` fails with the worst crank angle; a rerun with no change runs zero ring-1 checks |
| 11 | Standard parts library + BOM (`bom` exists) + package outputs per Q5 | live | bearings and bolts placed from `lib-std`, BOM lists them with quantities |
| 12 | Acceptance (PRODUCT 2.0) + release 2.0.0 (version, CHANGELOG, tag) | live | engine built, 720 deg sweep without unintended collision, BOM out; bore changed in the spec, build + verify pass again; numbers recorded in CHANGELOG |

Status 2026-11-22: 1-8 done; 9 (`motion-sweep`) and 10 (`verify`) not built; 11 partial (`bom` exists, the lowerer leaves lib-std parts out as `copy-standard`); 12 not done.

Steps 1-4 can run in parallel with any live step; 5-12 are serial in the resource lane, and 9 depends on
the measured cost deciding Q4.
