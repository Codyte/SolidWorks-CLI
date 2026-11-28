# SolidWorks-CLI — Public Verb Reference (v0.34.0)

Summary of all **92 verbs** grouped into 9 engineering families. Each entry lists only its command signature and a one-sentence summary.

For the searchable web reference and task comparisons, visit [startautomation.com.br/solidworks-cli/verbos/](https://startautomation.com.br/solidworks-cli/verbos/). Full operational contracts ship inside the commercial package via `solid help <verb>`.

## Families

| Family | Verbs | Web reference |
|---|---:|---|
| [Open, create, save and sandbox SOLIDWORKS files from the command line](#session-and-files) | 13 | [verbos/session-and-files/](https://startautomation.com.br/solidworks-cli/verbos/session-and-files/) |
| [Inspect SOLIDWORKS feature trees, dimensions, mass, holes and configurations](#inspect-and-measure) | 15 | [verbos/inspect-and-measure/](https://startautomation.com.br/solidworks-cli/verbos/inspect-and-measure/) |
| [Create, read, constrain and edit 2D SOLIDWORKS sketches by command](#sketch-authoring) | 10 | [verbos/sketch-authoring/](https://startautomation.com.br/solidworks-cli/verbos/sketch-authoring/) |
| [Build and edit 3D SOLIDWORKS part features, datums and materials](#part-features) | 17 | [verbos/part-features/](https://startautomation.com.br/solidworks-cli/verbos/part-features/) |
| [Automate SOLIDWORKS assemblies, mates, BOM and interference checks](#assemblies-and-mates) | 10 | [verbos/assemblies-and-mates/](https://startautomation.com.br/solidworks-cli/verbos/assemblies-and-mates/) |
| [Generate SOLIDWORKS drawings, section views, hole callouts and CAD exports](#drawings-and-export) | 7 | [verbos/drawings-and-export/](https://startautomation.com.br/solidworks-cli/verbos/drawings-and-export/) |
| [Validate, inspect and transactionally build SOLIDWORKS specs from JSON](#spec-and-build) | 5 | [verbos/spec-and-build/](https://startautomation.com.br/solidworks-cli/verbos/spec-and-build/) |
| [Address SOLIDWORKS faces and edges by persistent reference and inspect COM APIs](#geometry-refs-and-api) | 7 | [verbos/geometry-refs-and-api/](https://startautomation.com.br/solidworks-cli/verbos/geometry-refs-and-api/) |
| [Check SOLIDWORKS installations, ROT sessions, health, paths and batch runs](#environment-and-safety) | 8 | [verbos/environment-and-safety/](https://startautomation.com.br/solidworks-cli/verbos/environment-and-safety/) |

<a id="session-and-files"></a>
## Open, create, save and sandbox SOLIDWORKS files from the command line

Every CAD workflow starts with document control. These verbs attach to a live SOLIDWORKS session via the Running Object Table, open or create parts and assemblies, make safe sandbox or Pack and Go copies, check rebuild health, and save or close cleanly without touching production originals by accident. ([Web page](https://startautomation.com.br/solidworks-cli/verbos/session-and-files/))

- **`info`** — `info [--file FILE] [--expect FILE] [--brief] [--pid N]`  
  Revision, the list of open documents (the open-document list: path, title, kind, saved) and the active document of one session
- **`open`** — `open --file FILE [--rebuild] [--reload] [--pid N] [--confirm]`  
  Makes FILE the active document
- **`activate`** — `activate --file FILE|NAME [--pid N]`  
  Makes an already-open document active quietly without triggering a rebuild.
- **`close`** — `close --file PATH|TITLE [--index N] [--all-unsaved] [--with-open] [--pid N] [--discard] [--confirm]`  
  Closes one open document, never saving
- **`save`** — `save [--as FILE] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  The only verb that saves: the active document in place, or with --as a COPY under FILE
- **`rebuild`** — `rebuild [--file FILE] [--force] [--pid N] [--confirm]`  
  Rebuilds the active document (or an open document by path) with a normal or forced rebuild.
- **`check`** — `check [--file FILE] [--expect FILE] [--pid N] [--digest] [--rebuild] [--confirm]`  
  Rebuild errors and warnings of the active part: features with a non-zero code and its text, featureCount, ok
- **`new-part`** — `new-part --out FILE [--template FILE] [--pid N] [--confirm]`  
  Creates a new part from --template or the installation's default part template
- **`new-assembly`** — `new-assembly --out FILE [--template FILE] [--pid N] [--confirm]`  
  Creates an empty assembly from --template or the installation's default assembly template
- **`sandbox`** — `sandbox --file FILE [--new] [--pid N]`  
  Copies a model into workspace/scratch/ and opens the copy so edits never touch the original file.
- **`pack-and-go`** — `pack-and-go --out DIR [--file FILE] [--expect FILE] [--imports SUB] [--suffix S] [--detail] [--open] [--pid N] [--confirm]`  
  Packs the active document and its references into a target directory with rewritten references, verifying no external links remain.
- **`scratch-part`** — `scratch-part [--out FILE] [--size X,Y,Z] [--pid N] [--confirm]`  
  A throwaway part with one unconsumed sketch in one call: new-part --out FILE
- **`scratch-asm`** — `scratch-asm [--parts N] [--part FILE] [--out FILE] [--open-part] [--pid N] [--confirm]`  
  A throwaway assembly in one call: new-assembly --out FILE

<a id="inspect-and-measure"></a>
## Inspect SOLIDWORKS feature trees, dimensions, mass, holes and configurations

Read-first engineering inspection. Before changing any geometry, an AI agent or script can read the feature tree, measure distances and bounding boxes, inspect mass and material assignments, list holes, and manage configurations, equations and custom properties with structured JSON output. ([Web page](https://startautomation.com.br/solidworks-cli/verbos/inspect-and-measure/))

- **`tree`** — `tree [--file FILE] [--expect FILE] [--all] [--digest] [--limit N] [--pid N]`  
  START HERE: outlines the active part
- **`features`** — `features [--file FILE] [--expect FILE] [--pid N] [--digest] [--type T[,T]]`  
  Lists the features of the active part or assembly as structured JSON, with optional type filtering.
- **`feature-def`** — `feature-def --feature NAME [--file FILE] [--expect FILE] [--edges] [--members A,B] [--pid N]`  
  Read-only API exploration of one feature's definition (Fillet, Chamfer, Revolution, Extrude...): members = its readable scalar properties
- **`part-dims`** — `part-dims [--feature NAME] [--limit N] [--min-mm X] [--max-mm Y] [--file FILE] [--expect FILE] [--pid N] [--digest]`  
  Dimensions of the active part: full name (D1@Sketch1) and value in SI (m, rad), optionally only those of one feature
- **`bbox`** — `bbox [--components] [--deep] [--limit N] [--file FILE] [--expect FILE] [--pid N] [--digest]`  
  Axis-aligned bounding box of the active part (visible bodies) or assembly (union of the top-level component boxes), SI (m) and mm: min, max, size, in the document frame
- **`measure`** — `measure --ref A --ref B | --component NAME --component NAME [--file FILE] [--expect FILE] [--pid N]`  
  Minimum distance between two faces or edges of the active part, each a persistent reference from refs-list or refs-of: distance and normalDistance in SI (m) and mm, delta xyz (touching or coincident entities: those fields are null and…
- **`mass-props`** — `mass-props [--file FILE] [--expect FILE] [--pid N] [--digest]`  
  Mass, volume, area, centroid and moments of the active part, always SI
- **`holes`** — `holes [--limit N] [--min-mm X] [--max-mm Y] [--raw] [--file FILE] [--expect FILE] [--pid N] [--digest]`  
  Cylinder faces of the active part grouped by axis line, diameter and sense: kind hole or boss, diameterMm, depthMm (axial extent of the face boxes), axis, positionMm (axis point at mid-depth), faces, through
- **`custom-props`** — `custom-props [--file FILE] [--expect FILE] [--pid N]`  
  Custom properties of the active part or drawing: document level and active configuration
- **`set-custom-prop`** — `set-custom-prop --name N [--value V | --delete] [--config C] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Adds, changes or deletes a custom property of the active part or drawing
- **`configs`** — `configs [--file FILE] [--expect FILE] [--pid N]`  
  Configurations of the active document and which is active
- **`config-add`** — `config-add --name NAME [--from BASE] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Adds a configuration NAME to the active part, starting from BASE
- **`config-delete`** — `config-delete --name NAME [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Deletes the configuration NAME of the active part (the undo of config-add)
- **`config-switch`** — `config-switch --to NAME [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Switches the active configuration of the active part
- **`equation`** — `equation [--add EQ] [--set NAME=VALUE [--config NAME]] [--link FILE] [--update] [--rebuild] [--remove N] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Equations of the active part or assembly (the document is not opened or closed): with no action it lists them as {index, text, value} with linked and file

<a id="sketch-authoring"></a>
## Create, read, constrain and edit 2D SOLIDWORKS sketches by command

Parametric 2D sketching driven by data instead of mouse clicks. Create closed, constrained profiles (rectangles, circles, slots, polygons and cam lobes), read every segment and relation back as JSON, and edit dimensions, offsets, mirrors, patterns and trims with dry-run previews. ([Web page](https://startautomation.com.br/solidworks-cli/verbos/sketch-authoring/))

- **`sketch`** — `sketch --on PLANE|B64|datum:NAME|face:FEATURE[:PICK][:nx,ny,nz][:at=MM] --name N [--rect cx,cy,w,h[,r] ...] [--circle cx,cy,d ...] [--slot x1,y1,x2,y2,w ...] [--poly x,y;x,y;a:x,y,r[,1];... ...] [--lobe base,lift[,nose[,phase[,flank]]] ...] [--dim-names OLD=NEW,...] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  One sketch named N on the active part with closed, related and dimensioned profiles
- **`sketch-read`** — `sketch-read --feature NAME [--full-ref] [--edit-view] [--file FILE] [--expect FILE] [--pid N]`  
  Reads every segment, geometric relation, dimension, and persistent handle of a sketch as JSON.
- **`sketch-dim`** — `sketch-dim --feature SKETCH --name DIM --value V [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Sets a dimension owned by one sketch of the active part
- **`sketch-relation`** — `sketch-relation --feature SKETCH --type horizontal|vertical|parallel|perpendicular|coincident|tangent|equal|concentric|collinear [--segment NAME | --ref B64|@fN] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Adds one relation between segments of one sketch of the active part, each named by its sketch-segment name or a persistent reference/handle from sketch-read, never an index (horizontal and vertical take one segment, the others two)
- **`sketch-offset`** — `sketch-offset --feature SKETCH [--segment NAME | --ref B64|@fN ...] --distance LEN [--both] [--reverse] [--no-chain] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Offsets selected sketch segments by a specified distance, addressed by segment name or persistent reference.
- **`sketch-mirror`** — `sketch-mirror --feature SKETCH [--segment NAME | --ref B64|@fN ...] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Mirrors segments of one sketch of the active part about another line of the same sketch
- **`sketch-pattern`** — `sketch-pattern --feature SKETCH [--segment NAME | --ref B64|@fN ...] --count N [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Creates a linear step-and-repeat pattern of sketch segments by count, spacing, and angle.
- **`sketch-trim`** — `sketch-trim --feature SKETCH --at X,Y[,Z] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Trims one sketch segment to its nearest intersections at a specified model-space pick point.
- **`delete-relation`** — `delete-relation --feature SKETCH [--segment NAME | --ref B64|@fN ...] [--point point:KIND(x,y) ...] [--type TYPE|CODE] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Deletes one relation of one sketch of the active part: the relation whose entities are exactly the named segments
- **`delete-segment`** — `delete-segment --feature SKETCH [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Deletes one segment of a sketch on the active part, addressed by persistent reference or sketch-read name.

<a id="part-features"></a>
## Build and edit 3D SOLIDWORKS part features, datums and materials

3D solid modeling over late-bound COM. Every write verb previews its plan by default and only modifies the part when `--apply` is passed, verifying rebuild health and volume changes before reporting back. ([Web page](https://startautomation.com.br/solidworks-cli/verbos/part-features/))

- **`extrude`** — `extrude --sketch N --depth D [--cut] [--both|--reverse] [--offset O] [--name NAME] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Creates a boss or cut extrusion on the active part from the named sketch.
- **`cut`** — `cut --sketch N --depth D | --through-all [--both|--reverse] [--offset O] [--name NAME] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Removes material: the extruded cut of `extrude --cut` as its own verb
- **`revolve`** — `revolve --sketch N --axis AXIS [--angle DEG] [--cut] [--name NAME] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Creates a boss or cut revolve on the active part from the named sketch about a datum axis or sketch line.
- **`fillet`** — `fillet [--ref B64|@fN ...] [--edge E ...] --radius R [--name N] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Constant-radius fillet on the edges named by persistent references
- **`chamfer`** — `chamfer [--ref B64|@fN ...] [--edge E ...] --distance D [--distance2 D2 | --angle DEG] [--name N] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Chamfer on the edges named by persistent references, or by geometry with --edge E
- **`shell`** — `shell --faces B64|@fN [--faces B64|@fN ...] --thickness T [--name N] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Hollows the active part inward, removing the faces named by persistent references
- **`mirror`** — `mirror --features NAME [--features NAME ...] --plane front|top|right|B64 [--name N] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Mirrors features of the active part about a reference plane (front, top, right: the first, second and third plane of the tree whatever the locale) or a planar face (its persistent reference, refs-list), merged into the body
- **`linear-pattern`** — `linear-pattern --features NAME [--features NAME ...] --count N --spacing LEN [--reverse] [ --count2 N --spacing2 LEN [--reverse2]] [--name N] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Repeats features of the active part N times (seed included, 2 to 1000) along a direction, an edge or face persistent reference (refs-list) or its handle @fN, or a model axis (--axis x|y|z: the normal of the default plane, no lookup), LEN…
- **`circular-pattern`** — `circular-pattern --features NAME [--features NAME ...] --axis B64 --count N [--angle DEG] [--reverse] [--name N] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Repeats features of the active part N times (seed included, 2 to 1000) around an axis, a circular edge or cylindrical face persistent reference (refs-list), spread equally over --angle degrees in total (default 360, above 0 up to 360)
- **`datum`** — `datum --name N --plane P --by MM | --plane P --angle DEG --about AXIS [--toward x,y,z] | --through R,R[,R] | --axis P,P | --axis-face REF | --point x,y,z`  
  Makes one datum of the active part named N (the spec id): a reference plane offset MM from plane P (--by, negative = the other side, 0 = coincident), at DEG (0..180) about the datum axis --about
- **`datum-geom`** — `datum-geom --ref R[,R...] [--file FILE] [--expect FILE] [--pid N]`  
  Reads datum geometry (plane normal and origin, axis direction and origin, or point coordinates) back from SOLIDWORKS in mm.
- **`set-dim`** — `set-dim --name N --value V [--config NAME] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Sets a dimension of the active part
- **`set-extrude`** — `set-extrude --feature F [--offset O] [--end blind|through-all|through-next|mid-plane] [--depth D] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Edits an existing extrude or cut of the active part: --offset O moves its start (0 = from the sketch plane, negative = the offset reversed), --end sets the end condition of direction 1, --depth its depth
- **`set-material`** — `set-material --material NAME [--database FILE] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Assigns a material to the active part for the active configuration.
- **`suppress`** — `suppress --feature NAME [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Suppresses a feature of the active part, found by name
- **`unsuppress`** — `unsuppress --feature NAME [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Unsuppresses a feature of the active part, found by name
- **`delete-feature`** — `delete-feature --feature NAME [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Deletes one feature of the active part, found by name (only it: not its children, not its absorbed sketches)

<a id="assemblies-and-mates"></a>
## Automate SOLIDWORKS assemblies, mates, BOM and interference checks

Assembly automation without fragile UI clicks. Insert parts, inspect constrained status, mate datums or persistent faces, audit interference volumes and component pairs, diff two assembly states, and extract a flat bill of materials in JSON. ([Web page](https://startautomation.com.br/solidworks-cli/verbos/assemblies-and-mates/))

- **`components`** — `components [--file FILE] [--expect FILE] [--pid N] [--digest]`  
  Top-level components of the active assembly: name, path, configuration, suppressed, and for an unsuppressed one fixed and defined
- **`insert-component`** — `insert-component --file FILE [--at x,y,z] [--float] [--fix] [--config NAME] [--flexible] [--expect FILE] [--pid N]`  
  Inserts a part or subassembly into the active assembly at an optional position, with fix/float and configuration options.
- **`move-component`** — `move-component --component NAME [--at x,y,z] [--float] [--expect FILE] [--pid N] [--confirm]`  
  Moves a top-level component of the active assembly
- **`mates`** — `mates [--detail] [--component NAME] [--ref-type plane|face|edge] [--file FILE] [--expect FILE] [--pid N] [--digest]`  
  Mates of the active assembly
- **`mate`** — `mate --a COMP:REF --b COMP:REF --type coincident|parallel|perpendicular|distance|concentric|angle|gear|cam [--distance MM] [--angle DEG] [--ratio N:M] [--min V --max V] [--align aligned|anti|closest] [--flip] [--hold] [--name N] [--expect FILE] [--pid N] [--confirm]`  
  One mate between two datums of two components of the active assembly
- **`delete-mate`** — `delete-mate --name MATE [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Deletes one mate of the active assembly, found by its name in mates.
- **`bom`** — `bom [--file FILE] [--expect FILE] [--pid N] [--digest]`  
  Flat bill of materials of the active assembly, or of the assembly an active drawing shows: path, configuration, quantity (suppressed excluded)
- **`review`** — `review [--file FILE] [--expect FILE] [--pid N] [--digest]`  
  The whole assembly review in one call: counts first (mates, interferences, interferingPairs), then components (path, configuration, suppressed, bbox mm, massKg, material, materialAssigned), envelope, mass total, mates summary
- **`interference`** — `interference [--limit N] [--detail] [--faces-all] [--file FILE] [--expect FILE] [--pid N] [--digest]`  
  Interfering top-level component pairs of the active assembly
- **`asm-diff`** — `asm-diff --a ASM --b ASM|@active [--interference] [--pid N]`  
  Read-only diff of two assembly files

<a id="drawings-and-export"></a>
## Generate SOLIDWORKS drawings, section views, hole callouts and CAD exports

From 3D model to manufacturing deliverables. Generate standard drawings with overall dimensions, section views and hole callouts, inspect sheets and dimensions, and export STEP, STL, Parasolid, PDF, DXF or DWG files in one repeatable call. ([Web page](https://startautomation.com.br/solidworks-cli/verbos/drawings-and-export/))

- **`new-drawing`** — `new-drawing --file PART|ASM [--template DRWDOT] [--format NAME|PATH|none] [--views std3|std3+iso|none] [--dims overall|none] [--bom] [--save-as FILE] [--pdf FILE] [--close] [--pid N] [--confirm] [--apply]`  
  Write verb, dry run by default (plans template, views, dims): opens PART|ASM (a part or an assembly) if needed, a new drawing from --template or the default drawing template, the 3 standard views
- **`sheets`** — `sheets [--file FILE] [--expect FILE] [--pid N] [--digest]`  
  Sheets of the active drawing: name, scale, width and height in m
- **`views`** — `views [--file FILE] [--expect FILE] [--pid N] [--digest]`  
  Views of the active drawing: sheet, name, type code, scale, referenced model, orientation (front, top, right, isometric, section, detail, auxiliary ...), holes (full circles facing the view: the ones drawing-dim --holes would dimension)
- **`dims`** — `dims [--file FILE] [--expect FILE] [--pid N] [--digest]`  
  Drawings only (for a part use part-dims, for an assembly mates or components): dimensions of the active drawing by view, full name and value in SI, kind dimension or callout (a hole callout from drawing-dim --callout)
- **`drawing-view`** — `drawing-view --view NAME --section h|v [--offset MM] [--label L] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Adds a section view to the active drawing from its view NAME (views lists the names): a horizontal or vertical cut line through the center of that view, moved by --offset
- **`drawing-dim`** — `drawing-dim --view NAME --holes [--callout] [--min-dia X] [--max-dia Y] [--limit N] [--file FILE (open, writable)] [--expect FILE] [--pid N] [--confirm]`  
  Adds diameter dimensions (--callout: hole callouts) to the full circular edges of view NAME that face the viewer, one per distinct circle (the two rims of a through hole count once), up to --limit (20)
- **`export`** — `export --format F --out FILE [--pid N]`  
  Export the active document

<a id="spec-and-build"></a>
## Validate, inspect and transactionally build SOLIDWORKS specs from JSON

Declarative mechanical CAD as code. Validate specifications offline with SOLIDWORKS closed, inspect or change parameters cleanly, extract specs from existing assemblies, and execute transactional builds with automatic backup and rollback. ([Web page](https://startautomation.com.br/solidworks-cli/verbos/spec-and-build/))

- **`spec-check`** — `spec-check --spec FILE`  
  Validates a solid 2.0 spec JSON
- **`spec-show`** — `spec-show --spec FILE [--outline | --node ID] [--depth N]`  
  Ring 0, no SOLIDWORKS: reads a solid 2.0 spec so the file is never read whole
- **`spec-set`** — `spec-set --spec FILE --param NAME=VALUE [--apply] [--confirm]`  
  Ring 0, no SOLIDWORKS: changes the value of one top-level param of a solid 2.0 spec (a number or `= expression`) keeping every other byte of the file, and refuses a result that spec-check rejects
- **`spec-extract`** — `spec-extract --out FILE [--parts DIR] [--skip-types T1,T2] [--timing] [--pid N]`  
  Extracts a declarative solid 2.0 JSON specification from a live SOLIDWORKS model or an offline sweep JSON file.
- **`build`** — `build --spec FILE [--plan] [--apply] [--deep] [--adopt] [--force] [--inject-fail ID] [--pid N] [--emit FILE]`  
  Ring 0 unless --apply: expands the recipes of a solid 2.0 spec (recipes/ next to the spec or under the home folder), lowers it to batch items that use only verbs that exist

<a id="geometry-refs-and-api"></a>
## Address SOLIDWORKS faces and edges by persistent reference and inspect COM APIs

Reliable geometry addressing is the foundation of headless CAD automation. Faces and edges are tracked with persistent references (`GetPersistReference3`) instead of brittle selection indices, alongside Ring-0 COM typelib reflection and live read-only probing. ([Web page](https://startautomation.com.br/solidworks-cli/verbos/geometry-refs-and-api/))

- **`refs-list`** — `refs-list [--file FILE] [--expect FILE] [--kind K] [--surface S] [--normal x,y,z] [--fingerprint SUBSTR] [--sort area] [--full-ref] [--limit N] [--digest] [--pid N]`  
  Faces or edges of the active part with a persistent reference each, base64
- **`refs-of`** — `refs-of --feature NAME [--file FILE] [--expect FILE] [--kind K] [--surface S] [--fingerprint SUBSTR] [--full-ref] [--limit N] [--digest] [--pid N]`  
  Faces or edges the feature NAME made (edges: of those faces, de-duplicated), each with a handle @fN and a fingerprint, same shape as refs-list
- **`refs-resolve`** — `refs-resolve [--file FILE] [--expect FILE] --ref B64|@fN [--pid N]`  
  What a persistent reference from refs-list names in the active part: kind, owning feature, fingerprint
- **`geom`** — `geom --ref B64|@fN [--file FILE] [--expect FILE] [--pid N]`  
  Geometry facts of one face or edge named by a refs-list/refs-of reference, SI (m, m2, rad): face = surface type, area, normal and origin (plane) or axis and radius (cylinder), box and box centre
- **`api-sig`** — `api-sig INTERFACE.MEMBER | MEMBER | --member SPEC [--brief]`  
  Ring 0: reflects COM method and property signatures directly from the locally installed SOLIDWORKS typelib without copying files.
- **`api-enum`** — `api-enum NAME | --name NAME`  
  Ring 0: lists the integer values of a SOLIDWORKS swconst enum reflected from the local installation.
- **`api-probe`** — `api-probe --member NAME | --chain A.B[0].C(arg) [--on app|doc|ext] [--component NAME | --mate NAME] [--arg V ...] [--set VALUE] [--file FILE] [--expect FILE] [--pid N]`  
  Reads a live COM property or member chain on the SOLIDWORKS application, active document, extension, component, or mate.

<a id="environment-and-safety"></a>
## Check SOLIDWORKS installations, ROT sessions, health, paths and batch runs

Ring-0 diagnostics that answer before SOLIDWORKS is even open, plus session health checks, model path lookup and single-attach multi-step batch execution for fast, repeatable workflows. ([Web page](https://startautomation.com.br/solidworks-cli/verbos/environment-and-safety/))

- **`version`** — `version`  
  Version of this build and of the CLI contract
- **`env`** — `env`  
  SOLIDWORKS installations, COM registration and interop on this machine
- **`help`** — `help [VERB] [--usage] [--option NAME] [--full] [--all]`  
  Task index
- **`sessions`** — `sessions`  
  Live SOLIDWORKS sessions in the Running Object Table: moniker and pid
- **`doctor`** — `doctor [--all] [--pid N]`  
  Is the environment sane: sessions, revision vs the tested 34.x, active document, every open document, plus unsavedCount and an unsaved list of at most 10 documents with pending changes
- **`where`** — `where NAME | --name NAME`  
  Ring 0: resolves the full path and path policy (readOnly, writable, other) of a model by file name or stem.
- **`kb`** — `kb FILE | --file FILE [--full]`  
  Ring 0: reads a sealed knowledge-base file (solid-kb1) under a valid commercial license
- **`batch`** — `batch --script FILE | --inline "verb args; verb args" [--check] [--fail-fast] [--digest] [--pid N]`  
  Runs the verbs of a JSON file one after another (batch/ holds the shipped ones), one result per item

---

Copyright © 2026 START Automação Industrial Ltda. Proprietary software — see [LICENSE](../LICENSE).
