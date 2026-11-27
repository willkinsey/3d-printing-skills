---
name: no-ams-split
description: Convert a multicolor (AMS) 3MF or STL into single-color parts that print without an AMS and fit together, with fit clearances, joints, plate layout, and support-risk checks.
---

# No-AMS Split

Turn a multicolor model into single-color parts that print one color per plate and assemble cleanly. Default printer: Bambu Lab P1S, 0.4 mm nozzle, PLA, Bambu Studio. Adjust if the user says otherwise.

Use Python with trimesh, manifold3d, numpy, shapely (pip install as needed). Work on copies; never overwrite the user's original file.

## 1. Triage the file

Open the file and report what kind it is before doing anything else:

- Separate parts (easy): a 3MF where each color is its own object or part. Check Metadata/model_settings.config for per-part extruder assignments. In Bambu Studio these can often just be split and put on per-color plates, but still check fit (step 4): exact-fit parts printed separately usually will not go together, because printed plastic squishes slightly larger on every mating face.
- Painted (hard): one mesh with color painted on triangles. In Bambu 3MFs, look for paint attributes on triangles in 3D/Objects/*.model (paint_color; PrusaSlicer uses slic3rpe:mmu_segmentation). Verify the attribute name against the file rather than assuming.
- Plain STL: no color data. Ask the user which regions are which color, or have them paint it in Bambu Studio and save as 3MF (STL export drops paint).

List each color region with its size and rough location.

## 2. Pick a method per color

- Colors stacked by height (a base, a band, a top): use a pause and filament swap at that layer. No split needed.
- Colors side by side on the same layers (eyes on a face, spots): split into separate parts.
- Mixed: swap for stacked colors, split for small details.
- The color with the most surface becomes the main body; others are cut out of it.
- Ignore painted specks too small to print as parts (roughly under 2 mm2); leave them as paint or drop them.

## 3. Choose the joint for each part

Place seams on existing color borders or natural edges so the seam hides where the color already changes.

Joint types and starting clearances (per side, PLA, P1S). These come from measured prints that worked plus published guides; tell the user they are starting points.

- Glue-in plug or inlay (default for faces, eyes, stems, logos): straight walls at least 2.5-3 mm tall, flat floor, 0.1-0.2 mm per side. Extend the plug at least 1.6 mm below the deepest point of the visible surface so thin edges stay printable. Visible top can be domed or follow the surface.
- Snap plug with crush ribs (best real snap seen so far): round peg with 0.1 mm per side clearance, plus 3-4 small vertical bumps that interfere about 0.05-0.1 mm per side. Hole at least about 4 mm deep. Good for pegs about 4-8 mm diameter.
- Shape-matched socket (large round parts like eyeballs): socket follows the part's curve with about 0-0.1 mm clearance. Give the part a flat base so it prints without supports.
- Undercut lip snap: hole narrows about 0.25 mm per side just inside the mouth, then opens back up; peg has a matching bulge. Only for parts with some flex.
- Alignment pin on a flat cut: about 5 mm square or round pin with a socket in both halves, placed at the thickest part of the cut. 0.1-0.15 mm per side. Pair with glue.
- Channel: long thin or curved pieces (ribbons, trim) sit in a groove. Locating only; plan on glue.

Adjustments:
- Any mating face printed on supports or as an overhang: add about 0.1 mm more clearance there.
- Chamfer the bottom edge of plugs about 0.3-0.5 mm to absorb elephant's foot.
- Round or chamfer peg tips and tight corners.
- Apply clearance by offsetting one mating side only (shrink the plug or grow the pocket), not both.

## 4. Build the parts

- Boolean-subtract each insert (grown by its clearance) from the body to make pockets, using manifold3d.
- Confirm every part is watertight and manifold after booleans. Repair or report if not.
- Check walls around pockets: at least about 1.2 mm (3 lines at 0.4 mm) or warn.

## 5. Printability check for every part (required)

For each part, find the best orientation and flag trouble:

- Try candidate orientations (each large flat face down, plus the original). For each, measure downward-facing area steeper than 45 degrees from vertical that is not on the bed, bed-contact area, and height.
- Prefer: a flat face on the bed, visible surfaces up or vertical, mating surfaces not touching supports.
- Flag a part as awkward if no orientation has a usable flat base, if supports would touch a visible or mating surface, if bed contact is tiny compared to height (tip-over risk), or if it has unsupported horizontal spans over about 15 mm.

When a part is awkward, try fixes in this order and say which you used:
1. Move the cut so the part gains a flat face to print on.
2. Split the awkward part in two along a hidden line, each half with a flat base, joined by a pin.
3. Merge it with the piece above or below so the combined piece prints well, and give the joint to a simpler part instead.
4. Add a keyed plug on the awkward part that fits into its neighbor, so the plug face becomes the print base.
5. If none work, keep it and warn the user clearly: which part, why, what supports it will need, and where support scars will show. Suggest tree supports and a support interface layer.

## 6. Plates and output

- Group parts by color, one plate per color in a single Bambu Studio 3MF if possible, oriented per step 5. Also export per-part STLs.
- Suggest a quick fit test first: print one small plug and pocket pair (or a 3-clearance coupon at 0.1 / 0.15 / 0.2 mm) before committing to full plates.

## 7. Report to the user

Keep it short:
- Parts list: name, color, plate, orientation, joint type, clearance used.
- Awkward-part warnings and what was changed.
- Assembly order and glue notes: dry-fit first; small drop of CA glue in the pocket bottom, not on the walls; if tight, sand the plug sides, never the visible top.
- Anything you were not sure about.

## Field-tested reference fits

Measured from no-AMS models that were printed in PLA on a P1S:

- Figurine (turkey): pupil pegs with crush ribs and shape-matched eyeball sockets snapped in very well. Feet were decent but needed glue. A rainbow ribbon in a channel fit nicely but needed glue.
- Figurine (pumpkin): stem, eyes, and mouth were straight-walled plugs at about 0.1-0.2 mm per side. Clean fit, but no snap, so all were glued.
- A past no-AMS print failed because one piece was too awkward to support. Never skip step 5.
