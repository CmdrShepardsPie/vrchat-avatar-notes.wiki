**A texture painted in one program can come out bent in another. This happens because every four-sided
[*face*](Glossary#user-content-face) of a model is drawn as two
[triangles](Glossary#user-content-quad-triangle-and-triangulating), and two programs can split the same *face* along
different diagonals.** Inside each quad, the texture follows the triangles it was painted on, so wherever another
program uses the other diagonal, stripes, lines and painted details kink or slide. There is no standard way to split a
quad, as Adobe's own guide to the problem says, and the programs avatar creators use don't all split quads the same
way.<sup>[[1]](#user-content-sources)[[2]](#user-content-sources)</sup>

![Three pictures of a curved strap with diagonal stripes, with the diagonal that splits each four-sided face drawn in
orange. In the top one, split along the diagonals the texture was made on, the stripes are straight. In the middle
(Blender) and at the bottom (Unity), each face is split along its other diagonal, and every stripe kinks inside every
face.](images/triangulation-wobble.png)

To show the problem, we made a simple strap of seven quads that curves around a cylinder, the way a strap curves around
a body, and gave it a texture of straight diagonal stripes, made on one diagonal of each quad. In the top picture,
Blender shows the strap split along those same diagonals, drawn in orange, and the stripes are straight. In the middle,
Blender splits each quad along its other diagonal, and every stripe bends inside every quad. At the bottom is Unity,
with the strap exported as quads: Unity chose the other diagonals too, so the stripes bend in just the same way, by
more than a quarter of their width at worst.<sup>[[1]](#user-content-sources)</sup>

## What to do: triangulate once, and use those triangles everywhere

The fix is to choose the triangles yourself, once, in Blender, and then use that same triangulated
[mesh](Glossary#user-content-mesh) for everything: for painting, for [*baking*](Glossary#user-content-bake) and for
Unity. Once a mesh is all triangles, there are no diagonals left for a program to choose, and in our tests Unity kept
every triangle exactly as Blender exported it.<sup>[[1]](#user-content-sources)</sup>

1. Save a copy of your model as it is now, with its quads. A mesh of triangles is harder to edit, so the copy lets you
   change the model later and triangulate it again.
2. In Blender, select your model, press **Tab** to go into **Edit Mode**, and press **A** to select everything.
3. Press [**Ctrl-T**](https://docs.blender.org/manual/en/5.1/modeling/meshes/editing/face/triangulate_faces.html), or
   choose **Face → Triangulate Faces**. Blender splits every quad into two triangles, and picks each diagonal with its
   **Beauty** method.<sup>[[3]](#user-content-sources)</sup>
4. Look at the new diagonals wherever the model folds or curves sharply, such as a crease in clothing. There, each
   diagonal should run along the fold, not across it. Blender's automatic choice doesn't always manage this: on our
   test fold, about a third of the diagonals it picked crossed the fold.<sup>[[1]](#user-content-sources)</sup>
5. To turn a diagonal that crosses a fold, press **2** to select by [*edge*](Glossary#user-content-edge), click the
   diagonal, and choose **Edge → Rotate Edge CW**. The *edge* now runs between the other two corners, so its two
   triangles are split the other way.<sup>[[1]](#user-content-sources)[[3]](#user-content-sources)</sup> Repeat this
   for each diagonal you want to turn.
6. Paint your textures and *bake* your maps on this triangulated mesh, in Blender or in another program. If you use
   Substance 3D Painter, [the Painter section below](#user-content-if-you-paint-in-substance-3d-painter) explains how.
7. Export this same mesh to Unity as an [FBX file](Glossary#user-content-fbx).

Triangulate with **Ctrl-T** as in step 3, rather than with a
[**Triangulate** modifier](https://docs.blender.org/manual/en/5.1/modeling/modifiers/generate/triangulate.html). If
your model has [*shape keys*](Glossary#user-content-shape), Blender's FBX exporter drops them when it applies the
model's modifiers, which it does by default.<sup>[[4]](#user-content-sources)</sup> And if you also *bake*
[*normal maps*](Glossary#user-content-normal-map), *bake* them on this same triangulated mesh, for a closely related
reason: [*Normal maps* that light differently in Unity](Normal-Maps-and-Tangents) explains why, and
[*Baking* *normal maps* for Unity](Baking-Normal-Maps-for-Unity) has the steps.

The picture below shows the fix at work in Unity, on a second test model: a gently curved patch with a ^-shaped crease
across it. We triangulated it in Blender with every diagonal along the crease, and made the striped texture on those
triangles. On the left is that triangulated mesh, and every stripe is straight. On the right, the same texture is on
the patch exported as quads instead. Unity then splits each quad by its own rule, and on the right-hand side its
diagonals cross the crease, so the stripes wobble there. The bottom row adds each quad's diagonal in
orange.<sup>[[1]](#user-content-sources)</sup>

![Two Unity pictures of a striped patch with a ^-shaped crease. Left, triangulated in Blender before the texture was
made: every stripe is straight. Right, the same texture on the patch left as quads: the stripes wobble on the right
side, where Unity's diagonals cross the crease.](images/triangulation-fix.png)

### If you paint in Substance 3D Painter

Substance 3D Painter splits quads into triangles too, and Adobe doesn't say which diagonal it
picks.<sup>[[2]](#user-content-sources)[[5]](#user-content-sources)</sup> Adobe's guide warns that other programs can
read a texture wrongly when they don't split the mesh the same way, so Painter needs to work on the same triangles as
Unity.<sup>[[2]](#user-content-sources)</sup> There are two ways to do that. Adobe's guide is titled "Triangulating
before baking", and Painter's export has an **Apply triangulation**
option.<sup>[[2]](#user-content-sources)[[5]](#user-content-sources)</sup> We don't have Painter, so we haven't tested
either way.

- **Paint on your triangulated mesh.** Export the mesh you triangulated above from Blender as an FBX file, import it
  into Painter, and paint on it. Since it has no quads, there's nothing left for Painter to split its own way. Then
  export that same mesh from Blender to Unity.<sup>[[2]](#user-content-sources)</sup>
- **Or export Painter's own triangles.** If you painted on quads, choose **File → Export Mesh** in Painter and turn on
  **Apply triangulation**. Adobe says this exports "the Painter triangulated version of the mesh", which can help when
  other programs triangulate differently. Then use that exported mesh in Unity in place of your quad
  mesh.<sup>[[5]](#user-content-sources)</sup> Adobe's page doesn't say whether this mesh keeps the bones,
  [*weights*](Glossary#user-content-weight) and *shape keys* an avatar needs, so check that before you rely on it.

The first way is usually the simpler one, because the model you send to Unity is still the one you built in Blender,
with its bones, *weights* and *shape keys*.

## The trade-off: on a fold, the diagonals still shape the model

Choosing the diagonals by hand is worth the effort because, on a curved fold, a diagonal decides the shape as well as
the texture. To show this, we triangulated the creased patch twice, once with every diagonal along the crease and once
with the diagonals across it, and looked at both in Unity.<sup>[[1]](#user-content-sources)</sup>

![Grey Unity pictures of a patch with a ^-shaped crease. Left, with the diagonals along the crease: a crisp ^. Right,
with the diagonals across it: a broken, blotchy ridge. A middle row draws each quad's diagonal in orange, and a bottom
row shows both with straight stripes.](images/triangulation-fold-tradeoff.png)

In the top row, shaded in grey, the crease is a crisp ^ where the diagonals follow it. Where they cross it, the ridge
breaks up into a zigzag with blotchy shading. The middle row adds each quad's diagonal in orange. In the bottom row, the
stripes are straight on both meshes, because each texture was made on the triangles that Unity draws. We compared the
shading by eye only; we didn't measure it.<sup>[[1]](#user-content-sources)</sup>

So this is the trade-off. A texture painted on quads stays straight only on the diagonals it was painted on, and on a
curved fold, those aren't always the diagonals that keep the shape. Triangulating once, and then painting on those same
triangles, removes the texture problem whichever diagonals you choose, so you're free to choose them for the shape. If
you already have a texture that was painted on quads, though, turning a diagonal can bend the paint inside that quad,
so expect to touch up the texture there.

## Why it happens: each program splits quads its own way

Programs turn each quad into two triangles before they draw it or paint on it, because triangles are simpler to work
with, especially for the graphics card.<sup>[[2]](#user-content-sources)</sup> A quad can be split along either of its
two diagonals, and an FBX file of quads stores each quad whole, so every program that reads the file has to pick the
diagonals for itself.<sup>[[4]](#user-content-sources)</sup>

Inside each triangle, the texture is blended smoothly between its three corners. Each corner has its own spot in the
texture, set by the model's [UV](Glossary#user-content-uv) map, and every point in between takes a spot mixed from
those three. So if a quad is split along its other diagonal, the points inside it are blended from a different set of
corners, and they land on a different spot in the texture. How far they move depends mostly on how different the
quad's shape in the UV map is from its shape on the model. On our strap, whose UV map straightens it into a row of
equal rectangles, the texture slid by several millimetres; with a UV map that matched its real shape, it hardly slid
at all.<sup>[[1]](#user-content-sources)</sup>

Every *face* keeps its corners in a set order, and some programs choose the diagonal by that order, while others choose
it by the quad's shape:

- **Blender** splits each quad from the first of its corners to the opposite one, both when it shows the model and when
  it *bakes*, except on some concave quads and on quads folded more sharply than a right
  angle.<sup>[[1]](#user-content-sources)[[6]](#user-content-sources)</sup>
- **Unity** split every quad we tested the same way, from its first corner, so Blender and Unity agree on most
  quads.<sup>[[1]](#user-content-sources)</sup>
- **Blender's triangulating tools** choose by the quad's shape instead. **Triangulate Faces** (**Ctrl-T**) and the FBX
  exporter's **Triangulate Faces** option use the **Beauty** method, and the **Triangulate** modifier picks the shorter
  diagonal unless you change it.<sup>[[3]](#user-content-sources)[[4]](#user-content-sources)</sup>
- **Substance 3D Painter** uses a rule of its own, which Adobe doesn't
  document.<sup>[[2]](#user-content-sources)</sup>

So a texture can end up on different triangles from the ones it was made on in several ways: painted in Painter and
shown in Unity, *baked* on quads in Blender and then exported with **Triangulate Faces**, or made on a sharply folded
quad. And Blender doesn't show you which corner of a quad comes first unless you go looking for
it.<sup>[[1]](#user-content-sources)</sup> [Quad splitting in detail](Quad-Splitting-in-Detail) sets out each
program's rule.

## Technical detail: how far the texture moved, in numbers

These are the main numbers behind the explanation above, all from our tests;
[How we tested it](How-We-Tested-Quad-Splitting) has the rest.<sup>[[1]](#user-content-sources)</sup> They are for our
strap and patch; bigger quads, and UV maps further from the model's real shape, should give a bigger bend, and we
didn't measure a real avatar.

- **The bend.** On the strap, whose stripes are 12 mm wide, the texture made on one diagonal and shown on the other
  moved the stripes' edges by as much as 3.44 mm, seen from the front: 29 % of the stripe width. Blender's render
  (3.41 mm) and Unity's (3.38 mm) agreed with that arithmetic to within one pixel, which is 0.2 mm. With a UV map that
  matched the strap's real shape, the texture slid no more than 0.03 mm along the surface, but the stripes still moved
  by up to 1.8 mm near the strap's ends, because its quads aren't flat.
- **The fix.** On the patch triangulated along the crease, the stripes in Unity were straight to within 0.09 mm. Shown
  on the patch exported as quads, the same texture bent by up to 3.81 mm, 32 % of the stripe width, but only on the 11
  quads where Unity's diagonal differs from the one the texture was made on.

Next: [Quad splitting in detail](Quad-Splitting-in-Detail) · [How we tested it](How-We-Tested-Quad-Splitting) ·
[*Normal maps* that light differently in Unity](Normal-Maps-and-Tangents)

## Sources

1. Our tests in Blender 5.3 and Unity 2022.3.22f1: [How we tested it](How-We-Tested-Quad-Splitting).
2. Adobe, Substance 3D Bakers guide:
   [Triangulating before baking](https://experienceleague.adobe.com/en/docs/substance-3d/bakers/guides/triangulating-before-baking):
   "There are no standard solutions to convert Quad/N-Gons into triangles". It also says software splits *faces* into
   triangles because they are easier to compute with, especially on the GPU; that its bakers pick their own algorithm;
   and that other software can decode a *bake* wrongly if it doesn't read the geometry the same way.
3. Blender 5.3 source:
   [`editmesh_tools.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/editors/mesh/editmesh_tools.cc)
   (**Triangulate Faces**, whose **Quad Method** defaults to **Beauty**; and **Rotate Edge**, which runs the same
   `rotate_edges` step our test script used);
   [`space_view3d.py`](https://github.com/blender/blender/blob/v5.3.0/scripts/startup/bl_ui/space_view3d.py) (the
   **Face** and **Edge** menus); and
   [`DNA_modifier_types.h`](https://github.com/blender/blender/blob/v5.3.0/source/blender/makesdna/DNA_modifier_types.h)
   (the **Triangulate** modifier's **Quad Method** defaults to **Shortest Diagonal**).
4. Blender 5.3's FBX exporter:
   [`__init__.py`](https://github.com/blender/blender/blob/v5.3.0/scripts/addons_core/io_scene_fbx/__init__.py) (the
   **Apply Modifiers** tooltip, "prevents exporting shape keys", and **Triangulate Faces**, off by default) and
   [`export_fbx_bin.py`](https://github.com/blender/blender/blob/v5.3.0/scripts/addons_core/io_scene_fbx/export_fbx_bin.py)
   (each *face* is written whole, its corners in order; with **Triangulate Faces** on, it calls `bmesh.ops.triangulate`
   with its default method, Beauty).
5. Adobe, Substance 3D Painter:
   [Export](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/export/export), "Export your mesh"
   (**File → Export Mesh** and its **Apply triangulation** option).
6. Blender 5.3 source:
   [`mesh_tessellate.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/blenkernel/intern/mesh_tessellate.cc)
   (a quad becomes the triangles (0, 1, 2) and (0, 2, 3), or uses the other diagonal when
   `is_quad_flip_v3_first_third_fast` in
   [`math_geom.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/blenlib/intern/math_geom.cc) finds
   that the two triangles' *normals* are more than 90° apart); the same triangles are used for *baking*, in
   [`bake.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/render/intern/bake.cc).
