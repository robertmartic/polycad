# PolyCAD 0.9.12 guide

PolyCAD 0.9.12 combines the planned Parameters, local MCP, regeneration and 3D interaction improvements. Existing native projects, modeling, assemblies, drawings, STEP/DXF exchange and the signed updater remain available.

## Parameters table

Open **Parameters** in the header. Each variable occupies a separate row with **Name, Description, Expression, Unit, Value, Drives** and **Remove**. Description is optional and is saved with the native project. **Add parameter** appends a row below the existing rows, scrolls it into view and focuses its name. Scroll vertically for additional rows; resize the window for more room. Apply validates formulas, units and bindings as one transaction; Cancel discards the table edits.

Files containing descriptions require 0.9.12. Older projects without descriptions remain readable. Descriptions do not participate in formula evaluation.

## MCP / AI Connections

Use the vector connection icon in the header to open **MCP / AI Connections**.

1. Start PolyCAD and finish/cancel any interactive edit or preview.
2. Enable **local MCP session**. It starts read-only.
3. Click **Copy MCP client configuration**, then add that JSON to your MCP client's local stdio server configuration.
4. Allow model modifications only when you want the connected client to edit the active Part.
5. Save the document manually in PolyCAD after reviewing the result.

The copied configuration uses the installed PolyCAD executable with `--mcp-session` and the current session ID. It changes after restarting/re-enabling the session, so reconnect with the new configuration. No Python, Node, separate account or public HTTP endpoint is required by PolyCAD. Connected clients receive the requested model data; their provider and handling of that data depend on the client you choose.

The server implements newline-delimited JSON-RPC over stdio with MCP initialization, ping, tools/list and tools/call. It negotiates protocol 2025-11-25 or 2025-03-26. Other capabilities such as prompts, resources and remote HTTP access are not advertised.

### Available tools

| Tool | Purpose |
|---|---|
| `get_document` | Active document ID/revision, Sketches, geometry definitions, feature definitions, dimensions, parameters and errors, without B-Rep payloads. |
| `inspect_body` | Exact volume, area, bounds, centroid and edge/face metadata for a valid solid. |
| `get_dependencies` | Inputs and regeneration errors in dependency order. |
| `create_sketch` | Create a named or unnamed empty Sketch on XY, XZ or YZ. |
| `add_geometry` | Add lines, rectangles, circles and arcs with explicit coordinates; up to 256 shapes per call. Lengths use mm; input arc angles use degrees. |
| `add_dimension` | Add supported length, radius/diameter, point-distance or angle dimensions using real entity/point references. |
| `set_dimension` | Change an existing unbound driving Sketch dimension. |
| `set_parameter` | Create/update variables, formulas, optional descriptions, units and supported native bindings. |
| `extrude` | Create a body or Join/Cut an explicit target, with forward/reverse distance or Cut Through All. |
| `revolve` | Use a real Sketch, optional contour, sketch X/Y or Sketch-line axis, angle and Create/Join/Cut mode. Existing geometric limitations still apply. |
| `regenerate` | Retry regeneration and return its explicit validity/error list. |

Every mutation requires the exact `documentId` and `revision` returned by the previous tool response. A stale ID/revision is rejected. Operations prepare a separate candidate and commit only against the unchanged document. A successful modification is an Undo action. Interactive editing, revoked access, expired requests and document changes prevent a pending result from committing. The panel reports the last running/completed/rejected tool.

Modeling tools currently modify **Part documents only**. They do not execute arbitrary code, operate on arbitrary files, save/export automatically, control Assemblies/Drawings, or offer automatic face/work-plane Sketch creation. Use manual PolyCAD workflows for those operations. No actual external AI provider connection was used for release verification; local protocol, stdio process, same-user bridge, permissions and CAD results are tested with deterministic clients.

Example AI request: **Create a 100 × 60 × 10 mm plate and cut a central diameter-20 mm through hole.** The client should read the document, create an XY Sketch/rectangle, Extrude Create, create an XY circle centred at (50, 30) with radius 10, then Extrude Cut Through All using the returned target body ID and fresh revision after each write. Invalid geometry produces a tool error instead of a pretend result. A regeneration response with `valid: false` is explicitly an invalid model, even though the retry itself completed.

## Model Dependencies / Repair

Open **Dependencies** in the Part Reference ribbon group (or the Sketch Document group). It lists Sketches and bodies after their inputs, with actual dependency names and regeneration errors. Select an entry to select the corresponding document object. **Retry regeneration** rebuilds in dependency order.

Finish Sketch now rebuilds upstream bodies and projected geometry before dependent operations. Projection failures are associated with their actual branch rather than marking every projected Sketch as failed. Failed results retain the existing explicit error/stale-display behavior; last-good display geometry cannot silently be used as a valid modeling/export result.

The lower part of Dependencies lists captured edge/face references. Choose one to display its input body alone. Select a replacement from the actual source-body topology list: edges show length/curve type; faces show area and planar/curved classification. The candidate is highlighted in the preview. **Apply replacement** explicitly changes that reference, captures its signature and retries the model. Cancel/close preview changes nothing. A source change invalidates the preview; an invalid key or failed transaction leaves the original document unchanged. This is manual repair, not complete persistent topology naming.

## 3D selection, display and edge finishing

The viewport uses a spatial hierarchy to reduce triangle tests for face picking and edge visibility checks. Repeated hover at the same camera/cursor/scene reuses its pick result; document, camera and selection-mode changes invalidate it. Validity still comes from precise CAD geometry; the index accelerates display picking and does not replace the solid model.

Curved surfaces use finer tessellation (0.02 mm linear / 0.10 rad angular meshing settings); edge sampling stays at the existing 0.02 mm setting. These are display settings, not a change to model units or CAD tolerances. More triangles can cost additional rendering time on some models. Release measurements compare indexed/linear picking directly and do not claim a universal FPS increase.

Fillet/Chamfer panels show the number of selected edges. When a preview fails, **Preview half this size** explicitly tries a smaller value; Apply is still required. Ctrl multi-selection and original-edge picking remain available. Arbitrary invalid sizes or impossible edge combinations remain kernel errors and leave the body unchanged.

## Compatibility and update

Save native **.polycad** files to retain all Sketch/feature/parameter data. New optional parameter descriptions have a capability guard; older applications reject files they cannot interpret. Keep backups before replacing older projects. Update through **File → Updates**, saving work first. The installer remains independent and the application requires no .NET runtime.

## Current limitations

Nested assemblies, complete persistent topology naming, unsupported ellipse projections and the documented single-region Loft/Sweep limitations remain. Reference repair requires an explicit source edge/face choice and does not infer a different body. The MCP session is local, manually enabled and tied to the running application instance; it is not a cloud modeling service or built-in conversational AI.




## Part features

The **Modeling**, **Modify** and **Reference** ribbon groups expose the corresponding tools. Use **More** when groups are collapsed on a narrow window. Select an input body/sketch and open the desired operation. **Auto Preview** is on by default in advanced feature panels. Changing parameters refreshes the preview after a short delay. Superseded results are discarded. Turn Auto Preview off when choosing original faces, add them, then turn it on again. **Apply** computes a transaction in the background. Cancel or a failed operation leaves the original document unchanged. A result cannot overwrite a document changed while calculation was running.

- **Extrude Options** supports Create, Join and Cut, forward/back distances, symmetric total distance, Through All and Up To Face. Choose the real target body and the supported stopping face. Use a closed valid profile; Sweep/Loft have stricter single-region requirements.
- **Hole** uses a planar face, its local center coordinates, diameter and blind depth or through extent.
- **Shell** removes the selected opening faces and uses inward wall thickness. **Draft** uses selected faces, pull direction, neutral plane and angle.
- **Loft** uses ordered closed sketch sections without inner holes. **Sweep** uses a closed profile and a separate connected open line/arc path. These tools report unsupported/self-intersecting configurations.
- **Mirror Body** and **Move Body** use explicit planes or translation/rotation. An associative work plane can drive Mirror.
- **Rectangular/Circular Pattern** includes the seed in the instance count and supports up to 256 instances. **Repeat feature changes only** repeats the additive/subtractive solid changes of a modifying seed, such as Hole, Cut, Fillet or joined Extrude, on its existing body. Leave this off for whole-body copies. A base body has no prior modifying delta and uses a body pattern.

Edit a feature from Model Browser or Properties. Suppression is available for modifying features, with normal dependency validation. Base features cannot be suppressed if no replacement input body exists. Delete dependent operations first. Invalid/missing/ambiguous references produce an error; PolyCAD does not silently select another edge.

**Work Features** creates named planes, axes and points. Plane offset/orientation drives associated sketches. Parameters can bind supported advanced measurements, pattern counts and work-plane offsets. Parameter units and integer counts are checked before committing.

## Inspection and materials

**Inspect** opens a read-only section view with an origin-plane direction, offset and reverse side. Turn Section view off before selecting geometry for modeling. Section topology is temporary and never becomes a modeling reference. Select model edges to measure exact curve length, circular radius/diameter, minimum edge-to-edge distance and the angle between straight edges.

Properties provides volume, surface area and centroid. Assign Material sets density in kg/m³; mass uses the solid volume in mm³. These are geometric/density calculations, not a structural or manufacturing simulation. Assembly BOM mass is unknown when a source Part has mixed or unassigned materials.

## Assemblies

Create an Assembly from File. Insert saved native Parts or STEP files and duplicate/place instances. The first inserted component is fixed; adjust fixed/free placement and local translation/rotation in the Assembly panel.

Add Plane, Axis, Distance or Angle constraints between component references. Select planar faces for Plane/face-distance constraints, cylindrical faces for axes, or enter local points/axes. The solver reports actual remaining rigid degrees of freedom. Conflicting constraints are rejected transactionally.

Refresh links explicitly after saving source changes. Changed source identities or ambiguous references are rejected. Run Interference to calculate intersecting solid volume; use BOM for quantities and available material/mass values. Nested assemblies and a complete persistent topology naming system are not supported in this release.

## Engineering drawings

Save a Part/Assembly first, then create an engineering Drawing from it. Drawing stores a linked source snapshot. Refresh it after saving source changes. Add sheets, adjust title/revision, and configure orthographic or isometric views, scale, hidden edges and center marks.

Add section views with a true solid cut and hatch, or cropped detail views. Select generated model-edge geometry for linked length/radius/diameter/angle dimensions. Values come from the model, not paper scale. Use a view normal to a circular edge for radius/diameter. Missing or ambiguous source references are reported on refresh.

Generated view geometry is protected. Add ordinary notes on the sheet's editable notes layer. For Assemblies, add BOM tables and balloons referencing actual component instances. Export all sheets to one PDF; print the active sheet with the existing physical-scale/orientation checks. DXF exchanges supported generated drawing geometry and does not preserve the linked feature model.

## Save, exchange and portable projects

Save **.polycad** for sketch/feature history, parameters, links and drawing definitions. Older versions reject capabilities they do not understand; keep a backup before replacing an older native file. STEP preserves precise solids without the PolyCAD feature tree. Multi-solid STEP imports as separate body entries. DXF solid output remains triangulated.

**File → Pack project with linked files** makes a ZIP without modifying original files. Refresh/save linked changes first: packing rejects outdated fingerprints and cyclic/unsupported links. Extract the entire ZIP into a new folder and open **Project.polycad**. Keep its **Links** folder beside it. The ZIP contains local CAD documents, not application source code.

Use **File → Updates** to install the official update. Save work before updating. The installer and updater preserve the PolyCAD application identity and do not update other Poly applications.
