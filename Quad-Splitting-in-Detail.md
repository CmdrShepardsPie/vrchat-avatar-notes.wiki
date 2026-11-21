**Technical page.** For the fix, see [Quads, triangles and textures](Quads-Triangles-and-Textures).

**Every program splits a quad into two [triangles](Glossary#user-content-quad-triangle-and-triangulating) before it
draws it, but they don't all use the same rule: some go by the order of the quad's corners, and others by its shape.**
Blender's own triangles split a quad from its first corner to its third, and so did Unity 2022.3 on every quad we
tested.<sup>[[1]](#user-content-sources)[[2]](#user-content-sources)</sup> Blender's triangulating tools choose by shape
instead,<sup>[[3]](#user-content-sources)</sup> and Substance 3D Painter doesn't document its
rule.<sup>[[4]](#user-content-sources)</sup> This page explains corner order, sets out which program splits quads
how, covers the awkward cases (ties, concave quads and folded quads), and shows how to see and change a quad's corner
order in Blender.

Our test quads are 15 shapes, each built four times with its first corner in each of its four places, so 60 quads in
all. [How we tested it](How-We-Tested-Quad-Splitting) describes them, along with the other test
[meshes](Glossary#user-content-mesh).

## Corner order: which corner of a *face* comes first

A mesh stores each [*face*](Glossary#user-content-face) as a list of its
[*face corners*](Glossary#user-content-face-corner), in order around the *face*. The list has to start somewhere, and
the corner it starts with is the *face*'s first corner. On these pages the corners are numbered 0 to 3 from the first
one, so "0-2" is the diagonal from the first corner to the third, and "1-3" is the other
diagonal.<sup>[[1]](#user-content-sources)</sup>

The first corner has nothing to do with the quad's shape. Two quads that look exactly alike can start at different
corners, and Blender's viewport doesn't show which corner comes first. This matters because some programs choose the
diagonal by corner order alone: they split 0-2, whatever the quad looks like. Move the first corner one step round, and
they split the same quad along its other diagonal.<sup>[[1]](#user-content-sources)</sup>

The picture below shows this on one quad, drawn twice, with its corners numbered and arrows showing their order. On the
left, the first corner is at the bottom left. On the right, the same quad starts one corner further round, at the
bottom right. The 0-2 split, which is the one Unity uses, is drawn in orange, and it's a different diagonal in each
copy.

![Two copies of the same four-sided face, with its corners numbered 0 to 3 and arrows showing their order. The orange
line from corner 0 to corner 2 is a different diagonal in each copy, because the first corner is in a different
place.](images/triangulation-corner-order.png)

The rules that go by shape, **Shortest Diagonal**, **Longest Diagonal** and **Beauty**, pick the same diagonal wherever
the first corner is. The exception is a tie: when they can't choose between the two diagonals, they fall back to 1-3,
which does depend on the corner order.<sup>[[1]](#user-content-sources)[[3]](#user-content-sources)</sup>

## Which program splits quads how

The table sums up each program's rule. The sections after it explain each one.

| Where the quad is split | Which diagonal | Default |
| --- | --- | --- |
| Blender's own triangles: the viewport, **Edit Mode**, [*baking*](Glossary#user-content-bake) and Cycles | 0-2, unless the two 0-2 triangles' [*normals*](Glossary#user-content-normal) are more than 90° apart; then 1-3<sup>[[1]](#user-content-sources)[[2]](#user-content-sources)</sup> | no setting |
| [**Triangulate Faces**](https://docs.blender.org/manual/en/5.1/modeling/meshes/editing/face/triangulate_faces.html) (**Ctrl-T**) | the **Quad Method** you choose<sup>[[3]](#user-content-sources)</sup> | **Beauty** |
| [**Triangulate** modifier](https://docs.blender.org/manual/en/5.1/modeling/modifiers/generate/triangulate.html) | the **Quad Method** you choose<sup>[[3]](#user-content-sources)</sup> | **Shortest Diagonal** |
| The [FBX exporter](https://docs.blender.org/manual/en/5.1/addons/import_export/scene_fbx.html)'s **Triangulate Faces** | **Beauty**, with no choice<sup>[[5]](#user-content-sources)</sup> | off |
| Unity 2022.3, importing an [FBX file](Glossary#user-content-fbx) | 0-2 on every quad we tested, with **Keep Quads** off or on; measured on Direct3D11 only<sup>[[1]](#user-content-sources)</sup> | no setting |
| Substance 3D Painter | not documented<sup>[[4]](#user-content-sources)</sup> | no setting known |

### Blender's own triangles

Blender doesn't need you to triangulate a mesh before it can draw it, but it does split each quad into triangles
behind the scenes: when it shows the mesh in the viewport and in **Edit Mode**, when it *bakes*, and when Cycles
renders. It always does this the same way. A quad becomes the triangles (0, 1, 2) and (0, 2, 3), which is the 0-2
split. The one exception is a quad whose two 0-2 triangles have *normals* more than 90° apart, which happens when the
0-2 diagonal runs outside a concave quad, or when the quad is folded sharply along 0-2. Blender then uses 1-3
instead.<sup>[[2]](#user-content-sources)</sup> We measured the threshold between 89.9° and 90.1°, which matches the
code's "more than 90°": folded to 89.9°, our test quad stayed 0-2, and at 90.1° it flipped to 1-3, whichever way it
was folded.<sup>[[1]](#user-content-sources)</sup>

### Blender's quad methods

**Triangulate Faces** (**Ctrl-T**) and the **Triangulate** modifier both have a **Quad Method** setting, with five
choices:<sup>[[3]](#user-content-sources)</sup>

- **Beauty** first checks whether either split would give two triangles whose *normals* are more than 90° apart, as on
  a concave quad, and avoids that split. Otherwise it compares the two splits by the area of their triangles against
  their perimeters, measured flat in the quad's plane, and chooses 0-2 only if that split scores better.
- **Fixed** always splits 0-2. This makes it the same as Unity on every quad we tested, and the same as Blender's own
  triangles except where the two 0-2 triangles' *normals* are more than 90°
  apart.<sup>[[1]](#user-content-sources)</sup>
- **Fixed Alternate** always splits 1-3.
- **Shortest Diagonal** splits 0-2 only if that diagonal is strictly the shorter one, and 1-3 otherwise.
- **Longest Diagonal** splits 0-2 only if that diagonal is strictly the longer one, and 1-3 otherwise.

**Ctrl-T** and the **Face → Triangulate Faces** menu item use **Beauty** unless you change it, and the modifier uses
**Shortest Diagonal**.<sup>[[3]](#user-content-sources)</sup> On our 60 test quads, **Beauty** and **Shortest Diagonal**
happened to pick the same diagonal every time, but that isn't true in general: on the coarse test monkey of our
[*normal-map* tests](Normal-Map-Tangents-in-Detail), they differ on 12 of its 468
quads.<sup>[[1]](#user-content-sources)[[6]](#user-content-sources)</sup>

### The FBX exporter's **Triangulate Faces**

Blender's FBX exporter has a **Triangulate Faces** option, which is off by default. When it's on, the exporter splits
quads with **Beauty**, and Blender 5.3 gives you no way to choose another method.<sup>[[5]](#user-content-sources)</sup>
In our tests its triangles matched **Beauty**'s on all 60 test quads.<sup>[[1]](#user-content-sources)</sup> When it's
off, the exporter writes each quad whole, with its corners in order from the first, as
[a section below](#user-content-the-fbx-file-keeps-each-faces-first-corner) explains.

### Unity 2022.3

Unity split every one of our 60 test quads 0-2, from its first corner to its third, whatever its shape. Shorter or
longer diagonals, ties, [UV](Glossary#user-content-uv) maps that disagree with the shape, folds, twists and concave
quads made no difference. Over those 60 quads, 0-2 was the shorter diagonal on 24, the longer one on 25, and tied on
11, so Unity isn't choosing by length. Of Blender's methods, only **Fixed** matches it on all 60. **Shortest
Diagonal** and **Beauty** match it on 24, and Blender's own triangles on 54.<sup>[[1]](#user-content-sources)</sup>

Unity's **Keep Quads** import setting is mainly useful for tessellation shaders, and Unity's documentation says that
quad topology "is emulated on many platforms".<sup>[[7]](#user-content-sources)</sup> With **Keep Quads** on, Unity
kept our quads as quads, with each quad's first corner still first, and its other corners in reverse order, most likely
because Unity's coordinate system is mirrored compared with Blender's. Even so, Unity's own list of the mesh's
triangles split every quad 0-2, and the graphics card drew 0-2 on every quad we could
check.<sup>[[1]](#user-content-sources)</sup> So on our setup, **Keep Quads** didn't change the diagonal. We tested
only on Windows with Direct3D11, so Android and Quest may behave differently.

Unity's documentation doesn't say which diagonal it picks, and we can't tell where inside Unity the rule comes from.
We can only see the result.<sup>[[1]](#user-content-sources)[[7]](#user-content-sources)</sup>

### Substance 3D Painter

Adobe's guide to triangulating says there is no standard way to split quads, and that its bakers choose their own
algorithm, but it doesn't say which.<sup>[[4]](#user-content-sources)</sup> Painter can export its own triangles, with
**File → Export Mesh** and the **Apply triangulation** option, which is one way to make other programs use the same
triangles as Painter.<sup>[[8]](#user-content-sources)</sup> We don't have Painter, so we haven't tested its rule.

## Ties, concave quads and folded quads

On ordinary quads the rules above are simple. These are the cases where they behave less obviously, all measured on
our test quads.<sup>[[1]](#user-content-sources)</sup>

- **Ties.** On a rectangle or a square, the two diagonals are exactly the same length, so **Shortest Diagonal**,
  **Longest Diagonal** and **Beauty** all fell back to 1-3. That makes their choice depend on the corner order after
  all. On an isosceles trapezoid, the diagonals were an exact tie with the first corner in three of its four places.
  In the fourth, rounding made them differ by 0.4 µm on a quad 1.4 m wide, and **Longest Diagonal** flipped to 0-2. So
  when two diagonals are meant to be equal, the choice can hang on rounding. We saw this once, on one test quad; that it
  happens in real meshes is our inference. Unity split all of these quads 0-2.
- **Concave quads.** On a dart-shaped quad, with one corner pushed in, one of the two diagonals runs outside the quad.
  Where that one is 0-2, Blender's own triangles flip to 1-3, the diagonal inside the quad. Unity still splits 0-2, so
  its two triangles overlap, and the dart's notch is drawn filled in: every pixel of the notch was covered in Unity,
  against none when Blender had triangulated the same quads first. With the usual culling of back *faces*, such a quad
  would show in Unity as a solid triangle of its three outer corners. We infer this; we didn't measure it.
- **Folded quads.** On a quad folded along 0-2 by 80°, Blender's own triangles stayed 0-2. Folded by 100°, they
  flipped to 1-3, which crosses the fold, while Unity kept 0-2, the fold line itself. So Blender and Unity disagree on
  quads folded more than 90°. **Shortest Diagonal** picked 1-3 there, because it was the shorter diagonal of these
  quads, and **Beauty** picked it too. With the first corner one step round, so that the fold ran along 1-3, Blender's
  own triangles and Unity both split 0-2, which then crosses the fold. Blender's exception looks only at the two 0-2
  triangles, not at where the fold runs.<sup>[[2]](#user-content-sources)</sup>
- **Twisted quads.** A mildly twisted quad, whose 0-2 triangles are 30° apart, behaved like a flat one under every
  method.

The fold rule also explains the small mismatch in our [*normal-map* tests](Normal-Map-Tangents-in-Detail), where
Blender and Unity split 4 of the coarse test monkey's 468 quads differently: in our new run, the 4 that differ are the
monkey's only quads whose 0-2 triangles are more than 90° apart, as [How we tested it](How-We-Tested-Quad-Splitting)
shows.<sup>[[1]](#user-content-sources)</sup>

## The FBX file keeps each *face*'s first corner

When **Triangulate Faces** is off, Blender's FBX exporter writes each *face* as the list of its corners in order,
starting from its first corner, and Blender's FBX importer reads them back in that same
order.<sup>[[5]](#user-content-sources)</sup> In our tests, a round trip through FBX kept the first corner, and the
whole corner order, on all 60 test quads and on all 500 *faces* of the monkey. Unity then split each quad from that
same first corner.<sup>[[1]](#user-content-sources)</sup>

This means the corner order is something you control in Blender, and Unity follows it. So if you keep quads, and want
Unity to split a particular quad along a particular diagonal, such as one that follows a fold, you can do it by changing
which corner comes first, as the last section of this page describes.

## How to see a *face*'s corner order in Blender

Blender's viewport doesn't show corner order, but its Spreadsheet editor can list it. We checked the Spreadsheet and
**Indices** parts of these steps in Blender 5.3 with its factory
settings.<sup>[[1]](#user-content-sources)[[9]](#user-content-sources)</sup>

1. Open a **Spreadsheet** editor, for example by changing the type of any editor area to **Spreadsheet**.
2. Select your object. In the Spreadsheet's **View** menu, turn on **Internal Attributes**.
3. In the list on the left, choose the mesh's **Face Corner** domain. The `.corner_vert` column now gives, for every
   corner, the number of the [vertex](Glossary#user-content-vertex) it sits on.
4. Read each *face*'s corners together: they're listed in order, starting with the *face*'s first corner. On a mesh made
   only of quads, *face* 0's corners are rows 0 to 3, *face* 1's are rows 4 to 7, and so on.
5. To see where that vertex is, go into **Edit Mode**, open the viewport's **Mesh Edit Mode** overlays menu, and tick
   **Indices**. Blender then draws the numbers of the selected vertices, [*edges*](Glossary#user-content-edge) or
   *faces*, depending on what you're selecting, so press **1** to select by vertex and **A** to select everything.
   Blender 5.3 doesn't need **Developer Extras** for this.

Don't read the **Indices** overlay as the corner order itself: it shows vertex numbers, which are a separate thing. On
our test quad, the first corner was on vertex 2, while the overlay simply showed the four vertices as 0 to
3.<sup>[[1]](#user-content-sources)</sup>

## How to change a *face*'s corner order

We found no Blender tool that sets which corner of a *face* comes first, and two tools that look as if they might help
don't do it:

- **Mesh → Normals → Flip** keeps each *face*'s first corner and reverses the order of the others, so the split stays
  on the same diagonal.<sup>[[1]](#user-content-sources)[[10]](#user-content-sources)</sup>
- **Edge → Rotate Edge CW** changes a diagonal only once the quad has been triangulated, because until then the diagonal
  isn't an *edge*. On a triangulated mesh, though, it's the simplest way to turn one
  diagonal, as [the short version](Quads-Triangles-and-Textures) describes.<sup>[[3]](#user-content-sources)</sup>

To move a *face*'s first corner, you can use the short Python function below. It shifts every corner value of the
*faces* you give it, including UVs, colours and custom *normals*, so that each value stays with its vertex and only the
choice of first corner changes. We tested it only on small test meshes in Blender 5.3. There, every corner value
stayed with its vertex, Blender's own split moved to the other diagonal, and the new first corners survived an FBX
export and import.<sup>[[1]](#user-content-sources)</sup> It doesn't handle 4 × 4 matrix attributes on *face corners*,
which are rare on avatar meshes, so run it on a copy of your file first.

1. Find the numbers of the *faces* you want to change. In **Edit Mode**, press **3** to select by *face*, select them,
   and read their numbers from the **Indices** overlay, as above.
2. Press **Tab** to go back to **Object Mode**. The function changes the mesh data directly, and while you're in **Edit
   Mode**, Blender works on its own copy of the mesh.
3. Open the **Scripting** workspace, click **New** in its Text Editor, and paste in the code below.
4. In the last line, replace `0, 2` with the numbers of your *faces*.
5. Choose **Text → Run Script**.

```python
import bpy
import numpy as np

def rotate_first_corner(mesh, faces, steps=1):
    """Make corner `steps` of each face in `faces` its first corner. Keeps all face-corner data with its vertex."""
    starts = np.empty(len(mesh.polygons), np.int64)
    sizes = np.empty(len(mesh.polygons), np.int64)
    mesh.polygons.foreach_get("loop_start", starts)
    mesh.polygons.foreach_get("loop_total", sizes)
    for attr in mesh.attributes:
        if attr.domain != "CORNER":
            continue
        prop = {"FLOAT2": "vector", "FLOAT_VECTOR": "vector", "FLOAT_COLOR": "color",
                "BYTE_COLOR": "color"}.get(attr.data_type, "value")
        n = len(attr.data)
        width = len(getattr(attr.data[0], prop)) if n and hasattr(getattr(attr.data[0], prop), "__len__") else 1
        dt = {"INT": np.int32, "INT8": np.int8, "BOOLEAN": bool, "INT16_2D": np.int16,
              "INT32_2D": np.int32}.get(attr.data_type, np.float32)
        buf = np.empty(n * width, dt)
        attr.data.foreach_get(prop, buf)
        buf = buf.reshape(n, width)
        for f in faces:
            s, k = starts[f], sizes[f]
            buf[s:s + k] = np.roll(buf[s:s + k], -steps, axis=0)
        attr.data.foreach_set(prop, buf.ravel())
    mesh.update()

rotate_first_corner(bpy.context.object.data, [0, 2])
```

With `steps=1`, the default, each *face*'s second corner becomes its first, so a quad's 0-2 split moves to its other
diagonal. Running it a second time on the same quad moves the split back.

Next: [How we tested it](How-We-Tested-Quad-Splitting) ·
[Quads, triangles and textures](Quads-Triangles-and-Textures)

## Sources

1. Our tests in Blender 5.3 and Unity 2022.3.22f1: [How we tested it](How-We-Tested-Quad-Splitting).
2. Blender 5.3 source, Blender's own triangles:
   [`mesh_tessellate.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/blenkernel/intern/mesh_tessellate.cc)
   (a quad becomes (0, 1, 2) and (0, 2, 3), with the comment "Flip out of degenerate 0-2 state" for the exception),
   [`math_geom.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/blenlib/intern/math_geom.cc)
   (`is_quad_flip_v3_first_third_fast`, the test for two triangles whose *normals* are more than 90° apart) and
   [`bmesh_mesh_tessellate.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/bmesh/intern/bmesh_mesh_tessellate.cc)
   (the same split in **Edit Mode**); *baking* uses these triangles in
   [`bake.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/render/intern/bake.cc), and Cycles in
   [`blender/mesh.cpp`](https://github.com/blender/blender/blob/v5.3.0/intern/cycles/blender/mesh.cpp).
3. Blender 5.3 source, the quad methods:
   [`bmesh_polygon.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/bmesh/intern/bmesh_polygon.cc)
   (**Fixed**, **Fixed Alternate**, **Shortest Diagonal**, **Longest Diagonal** and **Beauty**'s concave check),
   [`polyfill_2d_beautify.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/blenlib/intern/polyfill_2d_beautify.cc)
   (**Beauty**'s "area divided by the perimeter" test); the defaults in
   [`editmesh_tools.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/editors/mesh/editmesh_tools.cc)
   (**Triangulate Faces**: **Beauty**; this file also has **Rotate Edge**) and
   [`DNA_modifier_types.h`](https://github.com/blender/blender/blob/v5.3.0/source/blender/makesdna/DNA_modifier_types.h)
   (the modifier: **Shortest Diagonal**).
4. Adobe, Substance 3D Bakers guide:
   [Triangulating before baking](https://experienceleague.adobe.com/en/docs/substance-3d/bakers/guides/triangulating-before-baking):
   "There are no standard solutions to convert Quad/N-Gons into triangles"; its bakers choose "a specific algorithm",
   which it doesn't name.
5. Blender 5.3's FBX exporter and importer:
   [`__init__.py`](https://github.com/blender/blender/blob/v5.3.0/scripts/addons_core/io_scene_fbx/__init__.py)
   (**Triangulate Faces**, off by default),
   [`export_fbx_bin.py`](https://github.com/blender/blender/blob/v5.3.0/scripts/addons_core/io_scene_fbx/export_fbx_bin.py)
   (with **Triangulate Faces** on, `bmesh.ops.triangulate` with no method given, which is Beauty; with it off, each
   *face*'s corners written in order as `PolygonVertexIndex`) and
   [`import_fbx.py`](https://github.com/blender/blender/blob/v5.3.0/scripts/addons_core/io_scene_fbx/import_fbx.py)
   (which reads them back in that order).
6. Our earlier tests: [*Normal-map* *tangents* in detail](Normal-Map-Tangents-in-Detail).
7. Unity (2022.3): [Manual, Model tab](https://docs.unity3d.com/2022.3/Documentation/Manual/FBXImporter-Model.html)
   (**Keep Quads**, described for tessellation shaders) and Scripting API,
   [MeshTopology.Quads](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/MeshTopology.Quads.html) ("quad
   topology is emulated on many platforms"). Neither says which diagonal Unity uses.
8. Adobe, Substance 3D Painter:
   [Export](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/export/export), "Export your mesh"
   (**Apply triangulation**).
9. Blender 5.3 source:
   [`space_spreadsheet.py`](https://github.com/blender/blender/blob/v5.3.0/scripts/startup/bl_ui/space_spreadsheet.py)
   (**View → Internal Attributes**),
   [`space_view3d.py`](https://github.com/blender/blender/blob/v5.3.0/scripts/startup/bl_ui/space_view3d.py)
   (**Indices**, with no developer condition) and
   [`rna_space.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/makesrna/intern/rna_space.cc) (its
   tooltip: "Display the index numbers of selected vertices, edges, and faces").
10. Blender 5.3 source:
    [`bmesh_core.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/bmesh/intern/bmesh_core.cc)
    (`bmesh_kernel_loop_reverse`, which reverses a *face*'s corners but keeps its first one).
