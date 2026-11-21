**For readers who want to check our work.** This page sets out how we tested what the other pages on this topic say,
with the full results. If you only want the fix, see [the short version](Blend-Shapes-and-Lighting).

**We measured this instead of guessing.** We used two models: the body of a commercial VRChat avatar base, and a simple
test [mesh](Glossary#user-content-mesh) made for these pages. On each, we turned one
[*shape*](Glossary#user-content-shape) fully on. Then we compared Unity's [*normals*](Glossary#user-content-normal) with
Blender's, point by point, using Blender as the reference because a *shape* always looks right there. We imported the
avatar body into Unity with different
[import settings](https://docs.unity3d.com/2022.3/Documentation/Manual/FBXImporter-Model.html) and two versions of its
[FBX](Glossary#user-content-fbx) file, to see what each combination does. We also rendered the test mesh in both
programs, for the pictures.

Everything was measured in Unity 2022.3.22f1, the version VRChat avatars are built
in.<sup>[[1]](#user-content-sources)</sup> We set **Normals** to **Import** and **Tangents** to
**Calculate Mikktspace**.

The picture below is Blender's render of the test mesh, which is the reference the Unity renders are compared with. The
soft patch at lower left has hand-edited *normals*, and the results below show that **Calculate** changes it.

![Blender's render of the test mesh: the shape at 0, the bulge at 100, and the bulge at 100 with a bumpy normal map.
A soft patch at lower left has hand-edited normals.](images/blender-reference.png)

## Results on the avatar body

**The avatar body** has 18,761 [vertices](Glossary#user-content-vertex) in Unity and 224 *blend shapes*. The *shape* we
measured in detail moves part of the chest by up to 33 mm, which turns the surface there by up to 66°. The FBX that
ships with the base was written by Blender 3.3.1, so its *shape* *normals* are all zeros. To compare, we also exported
the same model again from Blender 5.3, which writes the real ones.

The table below shows the body with each setup we tried, starting with the settings it ships with. In both tables on
this page, "Legacy" is Unity's **Legacy Blend Shape Normals** setting, and **Import** and **Calculate** are choices for
**Blend Shape Normals**. In this first table's last column, "median" is the middle value and "worst" the largest, of the
angles between Unity's *normals* and Blender's. The smaller the angle, the closer the match.

| Setup | *Shapes* with *normal* changes | Vertices in Unity | Lighting of the *shape*, against Blender |
| --- | --- | --- | --- |
| As shipped: Legacy on, Blender 3.3.1 file | 0 of 224 | 18,761 | Unchanged: the moved area keeps its old lighting |
| Legacy on, Blender 5.3 file | 0 of 224 | 18,761 | Unchanged, though the file carries the *normals* |
| Legacy off, **Import**, Blender 3.3.1 file (zeros) | 222 of 224 | 21,254 (+13 %) | Close: median 0.8°, worst 10° |
| Legacy off, **Import**, Blender 5.3 file | 221 of 224 | 19,866 (+6 %) | Matches: median 0.04°, worst 1.0° |
| Legacy off, **Calculate**, Blender 3.3.1 file | 224 of 224 | 22,727 (+21 %) | Wrong: the *shape* moves 346 vertices but changes the *normals* of 5,818, all over the body, by up to 179° |
| *Shape* [*baked*](Glossary#user-content-bake) into the base, shipped settings | 0 of 224 | 18,761 | Matches: the exported *normals* are within 0.04° of Blender's, and Unity imports *normals* as stored |

The column "*Shapes* with *normal* changes" counts the *shapes* for which Unity stored any *normal* change. That's why
the **Import** rows stop short of 224: two *shapes* move no vertices, and in the Blender 5.3 file, one more moves pieces
of the mesh without turning them, so it has no *normal* change to store.

## Results on the test mesh

**The test mesh** is a rounded cushion of 6,146 vertices. It has one *shape*, "Bulge", that pushes a dome out of the
front by up to 25 cm, and a soft patch of hand-edited *normals* at lower left. In this table, the angles are given as
median / 95 % / worst, on the 222 vertices the bulge moves. The 95 % figure is the angle that 95 % of those vertices
stay within. The last column shows whether anything changed elsewhere on the mesh.

| Setup | The bulge, against Blender | Elsewhere |
| --- | --- | --- |
| Legacy on | 27° / 34° / 35°: lit as if it hadn't moved | Right |
| Legacy off, **Import**, zeros (as Blender 5.0 and earlier write) | 4.9° / 9.2° / 11°: faceted (over the 662 copies Unity splits the moved vertices into) | Right |
| Legacy off, **Import**, Blender 5.3 file | 0° / 8.4° / 11°: right, except vertices moving under about 3 mm | Right |
| Legacy off, **Calculate** | 0.1° / 0.5° / 0.7°: right | The hand-edited patch loses its shape (14° / 22° / 26°) |
| *Baked*, no *blend shapes* | 0° | Right |

## How we measured

- **What we compared.** For Unity's side, an editor script turned the *shape* on. It then *baked* the
  [skinned mesh](https://docs.unity3d.com/2022.3/Documentation/Manual/class-SkinnedMeshRenderer.html) with `BakeMesh`,
  which takes a snapshot of it, and saved its *normals* and
  [*tangents*](Glossary#user-content-tangent).<sup>[[2]](#user-content-sources)</sup> For Blender's side, we took the
  *normals* Blender 5.3 itself shows for the same *shape*. We matched the two at each
  [*face corner*](Glossary#user-content-face-corner) (55,070 on the avatar body) or vertex (the test mesh), and measured
  the angle between them. Moves under a micrometre were treated as none.
- **Small moves.** To find out where **Import** drops the *normal* change, we exported the test mesh, which was made in
  Blender at scale 1, three ways with Blender's
  [FBX export](https://docs.blender.org/manual/en/5.1/addons/import_export/scene_fbx.html) options. For each vertex, we
  counted whether Unity kept the *normal* change. Moves under about 0.003 in the mesh's own coordinates lost it. With
  the default export and with **FBX Units Scale**, which both write metres, that comes to about 3 mm. With
  **Apply Transform**, which writes centimetres, no vertex moving over 0.1 mm lost it. The avatar file stores
  centimetres too, because Blender's FBX import put a 0.01 scale on its armature (skeleton). There, every vertex the
  chest *shape* moves by more than 0.1 mm kept its change, and by the same rule its limit should be about 0.03 mm.
- **The edge of a *shape*.** With **Import**, Unity changes *normals* only on the vertices a *shape* moves. Blender also
  bends the *normals* of the unmoved vertices right next to them, so the two programs differ in a thin ring around the
  *shape*: up to 7° on the avatar body, and 6° on the test mesh.
- **The *bake*.** For the avatar's *baked* row, we used a script that does what Blender's **Apply to Basis**
  does,<sup>[[3]](#user-content-sources)</sup> and kept the *shape* as an empty slot, so the other *shapes* stayed in
  their places in the list. We also ran **Apply to Basis** itself on this body in Blender 5.3. Afterwards, the *normals*
  matched Blender's *normals* of the shaped body exactly, and the other *shape* we checked kept its move exactly. The
  manual says the remaining *shapes* are recalculated relative to the new
  [*basis*](Glossary#user-content-basis).<sup>[[4]](#user-content-sources)</sup> In our tests, **Apply to Basis** also
  used each selected *shape*'s current **Value**: at 0 it just deleted the *shape*, and at 0.5 it applied half. That's
  why the short version's steps set the **Value** to **1** first.
- **Unity's defaults.** A freshly imported FBX in Unity 2022.3 gets **Normals: Import**,
  **Blend Shape Normals: Calculate** and **Legacy Blend Shape Normals: off**. The
  [VRChat SDK](https://creators.vrchat.com/sdk/) refuses to upload that combination, and its **Auto Fix** turns Legacy
  on.<sup>[[5]](#user-content-sources)</sup> This is how avatars often end up with Legacy on. The poster of a 2024
  VRChat feedback request asks for **Auto Fix** to use **None** instead.<sup>[[6]](#user-content-sources)</sup>
- **Blender's side.** To see which Blender versions write zeros, we read Blender's FBX exporter code: 3.3.1, 4.5 and 5.0
  write all-zero *shape* *normals*, and 5.1 is the first to write real ones.<sup>[[7]](#user-content-sources)</sup> All
  our own exports used 5.3.
- **The pictures** are Unity 2022.3 renders (built-in render pipeline,
  [Standard shader](https://docs.unity3d.com/2022.3/Documentation/Manual/shader-StandardShader.html)) and Blender 5.3
  Cycles renders. Both use the same camera, light and [*material*](Glossary#user-content-material), and no shadows, so
  that only the *normals* change the shading. Each Unity render was checked against Unity's own blended mesh.

## What we did not test

Our tests have limits. We did not test:

- Unity 6. VRChat's Unity 6 SDK entered open beta on 19 November 2026.<sup>[[8]](#user-content-sources)</sup>
- **Normals: Calculate**.
- Exporting from Blender versions other than 5.3.
- Other avatar bases.
- How it looks inside the VRChat client.

Of our two models, the test mesh shows the effect, and the avatar body is the main measurement.

## Sources

1. VRChat: [Current Unity version](https://creators.vrchat.com/sdk/upgrade/current-unity-version/) (2022.3.22f1).
2. Unity Scripting API (2022.3):
   [SkinnedMeshRenderer.BakeMesh](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/SkinnedMeshRenderer.BakeMesh.html).
3. Blender: the commit that added **Apply to Basis**, ["Shape Keys: Apply to Basis
   operator"](https://github.com/blender/blender/commit/56049e5a2303b06eb2d9dd9fcf8917a8287c75d1) (February 2026, in
   Blender 5.1).
4. Blender: [Manual, Shape Keys panel
   (5.1)](https://docs.blender.org/manual/en/5.1/animation/shape_keys/shape_keys_panel.html), **Apply to Basis**.
5. VRChat SDK 3.10.6 ([release notes](https://creators.vrchat.com/releases/release-3-10-6)): the upload check in
   `VRCSdkControlPanelAvatarBuilder.cs` and its **Auto Fix**.
6. VRChat feedback board: ["Don't use LegacyBlendShapeNormals when
   AutoFixing"](https://feedback.vrchat.com/sdk-bug-reports/p/dont-use-legacyblendshapenormals-when-autofixing-with-blendshapenormals-warning)
   (May 2024).
7. Blender's FBX exporter, `export_fbx_bin.py`, in
   [3.3.1](https://github.com/blender/blender-addons/blob/v3.3.1/io_scene_fbx/export_fbx_bin.py),
   [4.5](https://github.com/blender/blender/blob/v4.5.0/scripts/addons_core/io_scene_fbx/export_fbx_bin.py),
   [5.0](https://github.com/blender/blender/blob/v5.0.0/scripts/addons_core/io_scene_fbx/export_fbx_bin.py) and
   [5.1](https://github.com/blender/blender/blob/v5.1.0/scripts/addons_core/io_scene_fbx/export_fbx_bin.py); and the
   commit ["FBX: Export shape key
   normals"](https://github.com/blender/blender/commit/0bc5373071c2aa283275ed6a49fe79040fd3753d) (November 2025), which
   says the exporter used to "export all zeros as the delta".
8. VRChat: [Developer Update, 19 November 2026](https://ask.vrchat.com/t/developer-update-19-november-2026/49409).
