**For readers who want to check our work.** This page sets out what we built, how we measured, how we checked it, the
fold test, and what we did not test. If you only want the fix, the short version is
[Quads, triangles and textures](Quads-Triangles-and-Textures).

**We built small test [meshes](Glossary#user-content-mesh) in Blender 5.3.0, exported them to Unity 2022.3.22f1, and
worked out, for every quad, which diagonal each program split it along. Then we made textures of straight stripes on
one set of [triangles](Glossary#user-content-quad-triangle-and-triangulating), and measured how far the stripes bent
when they were shown on the other.** Unity 2022.3.22f1 is the version VRChat avatars are built
in.<sup>[[1]](#user-content-sources)</sup> Blender ran in the background with its factory settings, plus one short run
with its window open for the interface checks. Unity ran in batch mode on Windows, with Direct3D11 and linear colour
space, in a new project holding only our test scripts. We used no avatar files at all: only meshes made for these
tests, and Blender's built-in monkey. All numbers on these pages are ours unless a source says otherwise.

The picture below shows the bend on our test strap: straight stripes on the diagonals the texture was made on (top),
and bent stripes on the other diagonals, in Blender (middle) and in Unity (bottom).

![Three pictures of a curved strap with diagonal stripes, with the diagonal that splits each four-sided face drawn in
orange. In the top one, split along the diagonals the texture was made on, the stripes are straight. In the middle
(Blender) and at the bottom (Unity), each face is split along its other diagonal, and every stripe kinks inside every
face.](images/triangulation-wobble.png)

## What we built: test quads, a strap, a creased patch and the monkey

Throughout, we number each quad's corners 0 to 3 from its first corner, so "0-2" is the diagonal from the first corner
to the third, and "1-3" is the other one. [Quad splitting in detail](Quad-Splitting-in-Detail) explains corner order.

**The test quads.** We made 15 quad shapes, and built each one four times, with its first corner in each of its four
places: 60 quads in all, each with its own [vertices](Glossary#user-content-vertex). Each quad has a
[UV](Glossary#user-content-uv) map made from its own outline, so the diagonal that's shorter on the model is also
shorter in the UV map, except on one shape built to test the opposite, and on the folded quads, where the fold shortens
one diagonal on the model but not in the UV map. In the table, "folded by 80°" means that the two 0-2 triangles'
[*normals*](Glossary#user-content-normal) are 80° apart.

| Shapes | What they test |
| --- | --- |
| Five convex quads, none of them a parallelogram, with diagonals 2 % to 30 % different in length | the basic rule |
| The first of those, with UVs that make its other diagonal the shorter one | whether the UV map matters |
| A rectangle, a square and an isosceles trapezoid | ties: two diagonals of the same length |
| A concave dart | a quad with one diagonal outside it |
| Quads folded along 0-2 by 80° and by 100°, each one folded up and folded down | sharp folds |
| A mildly twisted quad, its 0-2 triangles 30° apart | a quad that isn't flat |

**The strap.** It has seven quads, each 5 cm long along the strap's centre line (its two edges are 4.6 and 5.4 cm)
and 5 cm wide, wrapped around a cylinder of 16 cm radius. The strap also curves in its own plane, with a 30 cm radius
when it's laid flat, so each quad is a trapezoid, with its first corner at the bottom left. Its UV map straightens it
into a strip of equal rectangles. The texture is 2048 pixels across, so a [texel](Glossary#user-content-texel) is
0.19 mm on the strap.

**The stripes.** They are 12 mm wide, one every 30 mm, at 60° from the horizontal, seen from the front. Each stripe is
the band between two parallel planes, so it's straight on the model, and its edges are exactly straight lines in a
front view without perspective.

**The creased patch.** It is 8 × 6 quads, each 3 cm across, on a cylinder of 30 cm radius. A ^-shaped crease runs along
the quads' diagonals; we made it by pushing 9 vertices out by 15 mm, and 22 quads touch it.

**The monkey.** This is Blender's built-in monkey, Suzanne, at size 2, with its own UVs and smooth shading, as in our
[*normal-map* tests](How-We-Tested-Normal-Maps).

## How we made a texture on a chosen set of triangles

We don't have Substance 3D Painter, so we made the textures ourselves, following our own model of how a program paints
on a given set of triangles. For each texel, we found which triangle of the chosen split it falls in, in the UV map,
worked out the matching point on the model, and coloured the texel if that point lay inside a stripe. On the strap,
split A uses the 1-3 diagonal on every quad, and split B uses 0-2, which is how Unity splits the strap's quads and how
Blender displays them.

## How we matched Unity's triangles to Blender's quads

These steps tell us, for every quad, which diagonal Unity actually used.

1. **Export.** We exported each mesh with Blender's [FBX](Glossary#user-content-fbx) exporter at its defaults, so
   with **Triangulate Faces** off. We also exported a copy with **Triangulate Faces** on.
2. **Import.** In Unity, we imported each file with the default import settings except two: **Keep Quads**, off in
   one copy and on in a second, and **Read/Write Enabled**, turned on so that our script could read the mesh.
3. **Matching.** Unity's positions map back to Blender's as (x, y, z) → (−x, −z, y), and the worst mismatch was
   6.1 µm. We matched each of Unity's triangles to its quad and its corners by position, which shows which diagonal
   Unity split along.
4. **The graphics card check.** As an independent check, we had the graphics card draw the mesh from above with each
   triangle's ID number in place of a colour (Direct3D's `SV_PrimitiveID`), and read which triangle it had drawn just
   inside the middle of each side of each quad. This agreed with Unity's list of triangles on all 49 quads it could test
   with **Keep Quads** off, and on all 50 testable quads of the **Triangulate Faces** file, where the right answer is a
   mix of 0-2 and 1-3. It couldn't test the 8 quads folded by 100°, whose two halves overlap seen from above, or 3 of
   the 4 darts, where the samples fell outside the dart or where its triangles overlap.
5. **Keep Quads on.** Unity's mesh then held quads, each listed as Blender's corners 0, 3, 2, 1: the same first
   corner, with the rest reversed. Even so, Unity's own list of its triangles (`Mesh.GetTriangles`) gave 0-2 on all 60
   quads, and the graphics card drew 0-2 on all 49 it could test.
6. **Blender's side.** For the same quads, we recorded Blender's own triangles and the split each **Quad Method** gives,
   and checked the **Triangulate Faces** export by importing it back into Blender.
7. **The round trip.** To see whether the FBX file keeps corner order, we exported with the defaults, imported the file
   back into Blender and matched the two by position. The first corner, and the whole corner order, survived on all 60
   test quads and on all 500 [*faces*](Glossary#user-content-face) of the monkey, with positions within 6 µm.

The table gives the results for each shape, with its first corner in each of its four places, in turn, written as
"02" for the 0-2 diagonal and "13" for the other:

| Shape | 0-2 shorter? | Blender's own triangles | **Beauty** | **Shortest Diagonal** | Unity, **Keep Quads** off or on |
| --- | --- | --- | --- | --- | --- |
| Convex quad a | yes, no, yes, no | 02 02 02 02 | 02 13 02 13 | 02 13 02 13 | 02 02 02 02 |
| Convex quads b, c, d and e | no, yes, no, yes | 02 02 02 02 | 13 02 13 02 | 13 02 13 02 | 02 02 02 02 |
| Quad a with UVs that disagree | yes, no, yes, no | 02 02 02 02 | 02 13 02 13 | 02 13 02 13 | 02 02 02 02 |
| Rectangle, square | tie in all four | 02 02 02 02 | 13 13 13 13 | 13 13 13 13 | 02 02 02 02 |
| Isosceles trapezoid | tie, tie, tie, no | 02 02 02 02 | 13 13 13 13 | 13 13 13 13 | 02 02 02 02 |
| Concave dart | no, yes, no, yes | 13 02 13 02 | 13 02 13 02 | 13 02 13 02 | 02 02 02 02 |
| Folded 80°, up and down | no, yes, no, yes | 02 02 02 02 | 13 02 13 02 | 13 02 13 02 | 02 02 02 02 |
| Folded 100°, up and down | no, yes, no, yes | 13 02 13 02 | 13 02 13 02 | 13 02 13 02 | 02 02 02 02 |
| Mildly twisted | yes, no, yes, no | 02 02 02 02 | 02 13 02 13 | 02 13 02 13 | 02 02 02 02 |

The other methods are simpler to sum up. **Fixed** gave 02 and **Fixed Alternate** gave 13 on all 60 quads. **Longest
Diagonal** gave the opposite of **Shortest Diagonal**, except on exact ties, where both gave 13. On the isosceles
trapezoid with its first corner in the fourth place, rounding made 0-2 the longer diagonal by 0.4 µm, so there
**Longest Diagonal** gave 02 while **Shortest Diagonal** gave 13. The FBX exporter's **Triangulate Faces** gave the
same split as **Beauty** on all 60 quads.

## How we measured the bend

We measured the bend on the strap in two independent ways: by arithmetic, and from renders.

- **By arithmetic.** For every texel, we worked out where its point lands on the model when the texture made on split A
  is shown on split B. Each quad's largest movement was between 4.1 and 5.3 mm (4.7 mm on average), and in every quad,
  4.1 mm of that was sliding along the surface. Seen from the front, the stripes' edges ended up as much as 3.44 mm
  from where they belong, which is 29 % of the stripe width.
- **From the renders.** We rendered the strap from the front without perspective, found each stripe's edges along every
  row of pixels (one pixel is 0.21 mm on the strap), and compared them with where the edges should be:
  - Blender, split 0-2, against Blender, split 1-3: up to 3.41 mm, with 99 % of the edge points within 3.17 mm and
    0.76 mm on average.
  - Unity, with the strap exported as quads and **Keep Quads** off: up to 3.38 mm.
  - Blender's own display of the quads was identical, pixel for pixel, to its render of the 0-2 triangles.

So Blender, Unity and the arithmetic agree to within one pixel.

## Checks that the measurement is right

A measurement like this is only useful if it measures the right thing, so we checked it in several ways.

- **The same split shows no bend.** Making the texture on one split and showing it on the same split gives exactly 0
  in the arithmetic.
- **The reference is straight.** The reference edges in the renders are straight to within 0.09 mm.
- **Unity shows exported triangles as they are.** Unity showing the strap exported as 1-3 triangles was within
  0.15 mm of Blender's 1-3 render.
- **Unity shows a 0-2 texture straight.** On Unity's quads, a texture made on split 0-2, Unity's own split, stayed
  straight to within 0.20 mm.
- **Trying to prove it wrong.** We gave the strap UVs that match its exact unrolled shape. Then the texture slid only
  0.02 to 0.03 mm along the surface. A difference of up to 3.2 mm across the surface remained, because the strap's quads
  aren't flat, so its two splits are two different surfaces. Seen from the front, near the strap's ends, that still
  showed up as up to 1.8 mm. So the slide comes from each quad having a different shape in the UV map from its shape on
  the model. The middle quad shows this cleanly: with the straightened UVs, it is flat and symmetric, and its texture
  moved 0.0 mm across the surface but 4.1 mm along it.
- **Repeated from scratch.** A second full run reproduced the analysis, the render measurements and the bend
  arithmetic, byte for byte.
- **The pictures line up.** The orange lines in the pictures are drawn from the mesh data, and the drawn *faces* match
  the rendered ones with an intersection over union of 0.997 to 0.998, where 1 would be perfect.

## The fold test: choosing the diagonals, and what Unity does with them

This test shows the fix, and the trade-off between texture and shape, on the creased patch.

1. **Along the fold.** For each quad the crease touches, the diagonal "along the fold" is its raised diagonal, if it
   has one, and otherwise the diagonal that doesn't leave a single raised corner on its own. That gives 0-2 on the
   crease's left leg, and 1-3 on its right leg (11 quads).
2. **Triangulating.** We triangulated with **Fixed**, then turned the diagonals of those 11 quads by script, with
   `bmesh.ops.rotate_edges`. That is the scripted form of **Ctrl-T** with **Fixed** followed by **Rotate Edge**, which
   runs the same step.<sup>[[2]](#user-content-sources)</sup> We didn't click the menu items themselves. A check
   confirmed that every quad had the diagonal we asked for.
3. **Across the fold.** The second mesh has the other diagonal on all 22 quads the crease touches.
4. **The textures.** We made the same stripes on each mesh's own triangles.

The results, all measured except the shading:

- **Unity kept the exported triangles:** 48 of 48 quads on each version of the patch, and 7 of 7 on each of the two
  triangulated straps.
- **The stripes stayed put.** On the along-the-fold mesh, the stripes in Unity were straight to within 0.09 mm, and the
  across-the-fold mesh, with its own texture, was within 0.14 mm of it. So once the mesh is triangulated before the
  texture is made, the texture stays where it was made, whichever diagonals were chosen.
- **The same texture on quads bent.** The along-the-fold texture, shown on the patch exported as quads, which Unity
  splits 0-2, bent by up to 3.81 mm. The arithmetic gives 3.86 mm, 32 % of the stripe width. The bend was only on the 11
  right-leg quads, where points moved up to 15 mm across the surface and 2.7 mm along it.
- **Blender's automatic choices.** Of the 22 quads the crease touches, **Beauty** put the diagonal along the crease on
  14, **Shortest Diagonal** on 14, and Blender's own triangles and Unity's 0-2 on 11 each, so none of them reliably
  follows a fold.
- **The shading** we compared by eye only. One caution came up while making the pictures: a quads export is shaded with
  *normals* that Blender works out from the quads, so comparing it with a triangulated export mixes two causes. That's
  why the picture of the fix compares only the texture, and the picture of the shading compares two meshes that were
  both triangulated in Blender.

## Blender's interface, the corner-order snippet and the monkey

These checks back up the steps on [the detail page](Quad-Splitting-in-Detail) and explain one older result.

- **The Indices overlay.** With factory settings and **Developer Extras** off, **Indices** is in the **Mesh Edit Mode**
  overlays and the numbers draw, as Blender's interface code says.<sup>[[3]](#user-content-sources)</sup> On our test
  quad it showed the vertices as 0 to 3, while the first corner was vertex 2.
- **The Spreadsheet.** With **View → Internal Attributes** on, the **Face Corner** domain shows `.corner_vert` (2, 3, 0,
  1 on the test quad) and `.corner_edge`. With it off, only the UV map shows.<sup>[[3]](#user-content-sources)</sup>
- **The corner-rotation snippet.** We tested it on a mesh of 2 quads and a triangle, with a UV map, a byte-colour corner
  attribute, a float corner attribute and custom *normals*. After we rotated both quads, all 11 corner values stayed
  with their *face* and vertex, counting each corner's [*edge*](Glossary#user-content-edge) too, and so did all 11
  custom *normals*; `mesh.validate()` found nothing to fix. The first corners moved (from vertex 0 to 1, and from 5 to
  6), Blender's own split changed diagonal, and an FBX round trip kept the new first corners. As a negative control, a
  naive rotation that moves only `.corner_vert` and `.corner_edge` left just 3 of the 11 values in place, the
  triangle's, so the check does catch UVs coming loose.
- **Flip.** **Flip** kept each *face*'s first corner, reversed the order after it, and kept the same split diagonal.
- **The 90° threshold.** Quads folded by 85°, 89° and 89.9° stayed 0-2 in Blender's own triangles, and quads folded by
  90.1°, 91° and 95° flipped to 1-3, folded either way. This matches the "more than 90°" test in Blender's
  code.<sup>[[4]](#user-content-sources)</sup>
- **The monkey's 4 quads.** In Blender's own triangles, the monkey's *faces* 162, 163, 464 and 465 are split 1-3. Their
  0-2 triangles are 103.2°, 103.2°, 100.5° and 100.5° apart, and the next largest of all 468 quads is 76.4°. Unity split
  all 468 quads 0-2, so it differs from Blender on exactly those 4. That reproduces the count in our
  [*normal-map* tests](Normal-Map-Tangents-in-Detail), where the two agreed on 464 of the 468 quads. Those earlier tests
  saved only the counts, not the *face* numbers, so the match is by count and by rule.

## What we did not test

Our results cover only the cases described above. In particular, we did not test:

- **Substance 3D Painter.** We don't have it, so its rule is untested. Everything these pages say about Painter comes
  from Adobe's documentation.<sup>[[5]](#user-content-sources)</sup>
- **Real painting.** Our textures were made by the arithmetic described above, not painted in any program, Blender's own
  **Texture Paint** mode included.
- **Other Unity versions,** and graphics APIs other than Direct3D11.
- **Android and Quest.** Unity says quad topology is emulated on many platforms, so **Keep Quads** may behave
  differently there.<sup>[[6]](#user-content-sources)</sup>
- **N-gons,** that is *faces* with more than four sides.
- **Real avatars.** We don't know how often this shows up on them, or how big it is; the sizes on these pages are for
  our strap and patch.
- **Where Unity's rule comes from.** We only see Unity's result, not which part of Unity makes the choice.
- **Clicking Rotate Edge.** We used the same step from a script, not the menu item.
- **Measuring the shading on a fold.** We compared it by eye.

Back: [Quads, triangles and textures](Quads-Triangles-and-Textures) · [In detail](Quad-Splitting-in-Detail)

## Sources

1. VRChat: [Current Unity version](https://creators.vrchat.com/sdk/upgrade/current-unity-version/) (2022.3.22f1).
2. Blender 5.3 source:
   [`editmesh_tools.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/editors/mesh/editmesh_tools.cc)
   (**Rotate Edge** runs the `rotate_edges` step).
3. Blender 5.3 source:
   [`space_view3d.py`](https://github.com/blender/blender/blob/v5.3.0/scripts/startup/bl_ui/space_view3d.py)
   (**Indices**) and
   [`space_spreadsheet.py`](https://github.com/blender/blender/blob/v5.3.0/scripts/startup/bl_ui/space_spreadsheet.py)
   (**Internal Attributes**).
4. Blender 5.3 source:
   [`mesh_tessellate.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/blenkernel/intern/mesh_tessellate.cc)
   and [`math_geom.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/blenlib/intern/math_geom.cc)
   (`is_quad_flip_v3_first_third_fast`).
5. Adobe: [Triangulating before baking](https://experienceleague.adobe.com/en/docs/substance-3d/bakers/guides/triangulating-before-baking)
   and [Substance 3D Painter, Export](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/export/export).
6. Unity Scripting API (2022.3):
   [MeshTopology.Quads](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/MeshTopology.Quads.html), "quad
   topology is emulated on many platforms".
