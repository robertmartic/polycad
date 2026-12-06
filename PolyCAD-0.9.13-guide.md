# PolyCAD 0.9.13 guide

- Accelerate 3D viewport rendering with cached GPU geometry, antialiased edges and a CPU fallback; preserve precise CAD solids and selection.
- Improve Sketch selection contrast, enlarge Fillet/Chamfer glyphs, replace the Trim icon and keep Finish Sketch prominent at the start of the ribbon.
- Preview Sketch Fillet/Chamfer immediately after picking two individual Rectangle/polyline edges; update the preview as values change and simplify Fillet radius editing while preserving tangencies and constraints.
- Make edge picking easier, add contextual body/face/edge/feature filters and allow Pattern source selection directly on model surfaces or in the Browser.
- Default rectangular and circular Patterns of modifying features to repeating the feature change, preserve subsequent Cuts and distinguish source/new surfaces in previews with clearer failed-instance feedback.
- Hide consumed Sketch contours until selected or edited, support direct feature editing and improve numeric focus, Enter/Escape handling and cancellable previews.
- Feature Patterns retaining a later target body require 0.9.13. Existing projects remain readable; complex or ambiguous geometric references may require an explicit feature choice.

## Sketch corners

Choose Sketch Fillet or Chamfer, pick two adjacent straight segments and enter the radius or distance. Rectangle and polyline segments are individually pickable. The first segment is highlighted; the second displays a live preview. Apply or Enter commits one Undo step. Escape or Cancel leaves the original unchanged.

To edit an existing Sketch fillet, choose its radius editor. Enter Radius and Apply. Tangent neighbouring lines, stable arc identity and supported constraints are retained. Parameter-driven radii are edited in Parameters. Conflicting or impossible values are rejected without changing the model.

## Patterns and selection

Rectangular and Circular Pattern distinguish Feature Pattern from Body Pattern. A modifying feature such as Cut defaults to Feature Pattern: only its change is repeated, preserving later dependent Cuts. Select the source from the Browser, dropdown or model. Ambiguous shared surfaces offer candidate features with highlighted changes. Source surfaces are amber and new repeated surfaces cyan. A Cut instance which removes no material reports its index and a red marker.

Auto, Bodies, Faces, Edges and Features selection filters help target objects. Near an edge, Auto prioritises the nearest visible edge in an 11-pixel capture area. Used Sketches are hidden in 3D until selected or edited. Double-click supported model features to edit parameters.

## Viewport and compatibility

The GPU viewport caches model geometry across orbit/zoom and uses antialiased edges. CPU rendering remains available as a fallback. Rendering does not change precise CAD geometry or tolerances. Performance depends on model complexity and graphics hardware.

Existing project files remain readable. Projects whose Pattern retains a later target body declare the required patternTargetBody capability and require 0.9.13 or newer; earlier versions reject those files instead of dropping references. Keep a backup before saving important projects with a new version.

Imported solids without feature history remain body selections. Substantially merged or rebuilt surfaces can require choosing a candidate or Browser feature explicitly. Constraint edits can fail to converge; failed operations preserve the previous model.

## Install and update

Use the in-app Updates action, or download the Windows x64 installer from the official PolyStudio download link. Save your work before installing. The installer preserves PolyCAD paths, documents, settings and shortcut choices. All current tools remain free. The local MCP feature remains opt-in; this update does not add complete MCP coverage for every existing CAD command.
