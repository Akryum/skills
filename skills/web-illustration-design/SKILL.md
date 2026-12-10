---
name: web-illustration-design
description: Use when drawing or reviewing SVG illustrations, logos, layered parallax art or illustrated sections for a website, including agent-generated SVG
---

# Web Illustration & Design Work

General craft, common failures and verification for illustrated web pages.

## Drawing good-looking art

- **Limit the system, not the detail.** A few flat colors plus ink, one outline weight, one detail weight, one light direction, one shadow offset, one shading texture. Richness comes from many objects obeying few rules; inconsistency looks amateur faster than lack of detail.
- **Silhouette first.** Each object must be recognizable as a flat black shape. Block in big forms, then secondary shapes, then small marks. Stop adding detail once the silhouette reads at page size.
- **Hierarchy of scale.** One dominant form, a few medium, many small. Equal-sized parts look like a catalog. Vary rhythm: big/small, dense/empty.
- **Overlap and depth.** Let shapes pass in front of and behind each other; give bodies a hard offset drop shadow. Flat non-overlapping shapes read as icons, not scenes.
- **Shading with one vocabulary.** Halftone dots (size ramp along the surface normal), hatch lines (one angle, one pitch) or flat tone. Dots on curved bodies, hatch on flat faces, always on the same side.
- **Curves from geometry.** Cylinders, spheres, rings, hills from exact ellipses/arcs, not freehand beziers. Wobbly curves look wrong immediately.
- **Negative space.** Give the subject room, put the focal point off-center, fill the rest with sparse accents in clusters with gaps, never an even scatter.
- **Accent color as a pointer.** Use the hot color sparingly on focal parts so the eye lands there.
- **Detail where the eye lands.** Believable small details on focal objects, simple shapes for distant ones.
- **Hint of motion or story.** Something happening (approaching, connecting, in use) beats a static arrangement and gives parallax layers a reason to move.
- **Check small and large.** Screenshot at page size and in zoomed crops: composition flaws show small, construction flaws show zoomed.
- **Iterate on named flaws** (cropped edge, uneven shading, empty area), not by adding decoration.

## Frictions and pitfalls

- **Concept explosion.** Don't render many full-size ideas. Make many small cheap thumbnails, let the user pick, then polish one. If the user rejects all, change direction rather than tweaking.
- **Metaphor that doesn't read.** If you can't name the object in one word, don't draw it. Check the art actually illustrates the section's message.
- **Cropped subject.** Art touching or cut by the edge of its box looks broken. Design the edge: shapes that exit the canvas cleanly (e.g. a large arc continuing off-canvas) plus a CSS extension strip, not cropping or scaling.
- **Shared generator for a set.** Parameterized generators make sets samey and brittle. Hand-draw each piece against a short style sheet (palette, weights, light direction, shadow offset, shading rule); coherence comes from the sheet.
- **Wrong scale for the layout.** Art drawn small inside a big empty column. Size the canvas to the real column, let it bleed past the container on wide screens, and test wide viewports.
- **Heavy strokes at scale.** Strokes in a large viewBox scale with the image. Use `vector-effect: non-scaling-stroke` for uniform on-screen weight (e.g. 3px outlines, 2px details).
- **Heavy strokes on phones.** Non-scaling strokes stay the same CSS px when the art shrinks, so small phone renders look heavy. Inside each SVG add `@media (max-width: <fraction of viewBox width>)` rules that rescale `[stroke-width="N"]` (media queries in an SVG used as `<img>` match the image's own box), e.g. 80% below 55% scale and 65% below 40%.
- **Unsupported SVG features.** Some canvases/editors ignore `clipPath`, `mask` and `pattern`: shading built with them disappears. Compute halftone/hatch geometry (e.g. shapely) and cut it exactly on shape edges.
- **Inconsistent shading.** Different offsets, dot sizes or light sides per object. Decide once, re-check every object after edits.
- **Line artifacts.** Doubled outlines where a ring crosses a body (draw one band, redraw only the near half), stray seam lines inside shaded areas, notches at joins, small missing structural lines.
- **Unions break curves.** When boolean-merging a curved band (arc, ring, cradle) with a neighbouring shape (pedestal, bracket), the other shape's edge can poke into the curve and leave a visible notch or kink. Subtract the curve's inner circle from the neighbour before merging so the curved edge stays one clean primitive. Zoom 3-4x on every join; full-size renders hide it, and check all repeated instances, not just the one the user pointed at.
- **Palette leaks.** Off-palette fills, mood-clashing semantic colors (callouts that don't fit the theme), decorative colored accent borders.
- **Logo swaps.** A CSS `mask` on a parent clips its own pseudo-children; give each color part its own element/pseudo with its own mask. Inline-flex containers with `gap` split adjacent text/spans into separate items (wrap the word in one span). Convert wordmark text to outlines (fonttools on the real font) so exports don't depend on installed fonts. Replace every derived asset (favicon, raster exports, README images, devtools icons) and fix image size attributes to the new aspect ratio.
- **Hover vs active.** A hover rule can override the active item's colors through specificity; scope hover with `:not(.is-active)`.
- **Alignment.** Marquees, chips and lists should align to the page container gutters.
- **Script hygiene.** Read inputs before opening an output file for writing: a merge script truncated a file by opening it with `'w'` before reading it. Keep the generator outside the repo and the outputs in it.

## Parallax rules

- Layers are `<img>` with a per-layer rate, `translate3d` only, rAF, IntersectionObserver gate with a large rootMargin, `prefers-reduced-motion` static, SSR-safe (set up on mount).
- Rate model: offset = rate × scrolled distance. Far layers lag (positive), near layers run ahead (negative), ground glued (0). Wrong order (far moves faster than near) and layers that stay locked until half the screen scrolled both read as broken. Measure from window scroll or element center with generous clamps, not clamped section progress.
- Parts that wrap or attach to an object (orbit halves in front/behind a body, cables into plugs, arms docking) must live in the SAME layer as that object, or within a few px at both scroll extremes.
- Fill the depth: several background layers at distinct rates plus loose pieces at small negative rates, spread across the full section width including empty sides. One sparse layer reads as "no parallax".
- Starfields/dust must look organic: clustered gaussian centers plus thin scatter, mixed sizes/colors, size-scaled min spacing. Keepouts only on real text/art footprints, never whole regions; extend to the viewport edge on wide screens.
- Don't let two agents edit shared parallax files at once; one owner.

## Verification loop

1. Always do visual verification (for example with screenshots).
2. Parallax scenes at scroll extremes, not only at rest; stacked layers must equal the combined scene (ImageMagick AE 0).
3. Lint touched files; publish a review artifact for the user.
4. Never claim a visual result is right without looking at a screenshot; state unchecked breakpoints.

## File hygiene

- Layers named `<scene>-<layer>.svg`, back to front, same scene coordinates, padded viewBox for moving layers, plus a combined scene. Document layers and rates in an `illustrations/README.md`.
