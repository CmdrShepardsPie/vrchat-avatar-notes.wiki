**We imported the body of a commercial VRChat avatar base into Unity with different import settings and two
versions of its FBX file, turned one body shape fully on, and compared Unity's normals with Blender's, point by
point.** We then repeated the comparison on a simple test mesh made for these pages, and rendered it in both programs
for the pictures. Everything was measured in Unity 2022.3.22f1, the version VRChat avatars are built
in,<sup>[[1]](#user-content-sources)</sup> with Normals set to Import and Tangents to Calculate Mikktspace.

![Blender's render of the test mesh: the shape at 0, the bulge at 100, and the bulge at 100 with a bumpy normal map.
A soft patch at lower left has hand-edited normals.](images/blender-reference.png)

## What we measured

**The avatar body** has 18,761 vertices in Unity and 224 blend shapes. The shape we measured in detail moves part of
the chest by up to 33 mm, enough to turn the surface there by up to 66°. The FBX that ships with the base was written
by Blender 3.3.1; we also exported the same model again from Blender 5.3.

| Setup | Shapes with normal changes | Vertices in Unity | Lighting of the shape, against Blender |
| --- | --- | --- | --- |
| As shipped: Legacy on, Blender 3.3.1 file | 0 of 224 | 18,761 | Unchanged: the moved area keeps its old lighting |
| Legacy on, Blender 5.3 file | 0 of 224 | 18,761 | Unchanged, though the file carries the normals |
| Legacy off, Import, Blender 3.3.1 file (zeros) | 222 of 224 | 21,254 (+13 %) | Close: median 0.8°, worst 10° |
| Legacy off, Import, Blender 5.3 file | 221 of 224 | 19,866 (+6 %) | Matches: median 0.04°, worst 1.0° |
| Legacy off, Calculate, Blender 3.3.1 file | 224 of 224 | 22,727 (+21 %) | Wrong: the shape moves 346 vertices but changes the normals of 5,818, all over the body, by up to 179° |
| Shape baked into the base, shipped settings | 0 of 224 | 18,761 | Matches: the exported normals are within 0.04° of Blender's, and Unity imports normals as stored |

"Shapes with normal changes" counts the shapes for which Unity stored any normal change. Two shapes move no vertices.
In the Blender 5.3 file, one more moves pieces of the mesh without turning them, so it has no normal change to store.

**The test mesh** is a rounded cushion of 6,146 vertices with one shape, "Bulge", that pushes a dome out of the front
by up to 25 cm, and a soft patch of hand-edited normals at lower left. Angles are median / 95 % / worst, on the 222
vertices the bulge moves:

| Setup | The bulge, against Blender | Elsewhere |
| --- | --- | --- |
| Legacy on | 27° / 34° / 35°: lit as if it hadn't moved | Right |
| Legacy off, Import, zeros (as Blender 5.0 and earlier write) | 4.9° / 9.2° / 11°: faceted (over the 662 copies Unity splits the moved vertices into) | Right |
| Legacy off, Import, Blender 5.3 file | 0° / 8.4° / 11°: right, except vertices moving under about 3 mm | Right |
| Legacy off, Calculate | 0.1° / 0.5° / 0.7°: right | The hand-edited patch loses its shape (14° / 22° / 26°) |
| Baked, no blend shapes | 0° | Right |

## How we measured, and what we didn't test

- **What we compared.** Unity: an editor script turned the shape on, baked the skinned mesh (`BakeMesh`) and saved its
  normals and tangents.<sup>[[2]](#user-content-sources)</sup> Blender: the normals Blender 5.3 itself shows for the same shape.
  We matched the two at each face corner (55,070 on the avatar body) or vertex (the test mesh) and measured the angle
  between them. Moves under a micrometre were treated as none.
- **Small moves.** On the test mesh (made in Blender at scale 1) we exported the same model three ways and counted,
  per vertex, whether Unity kept the normal change. Moves under about 0.003 in the mesh's own coordinates lost it:
  about 3 mm with the default export and with **FBX Units Scale** (both write metres); with **Apply Transform**
  (centimetres), no vertex moving over 0.1 mm lost it. The avatar file stores centimetres, because Blender's FBX
  import put a 0.01 scale on its armature; there, every vertex the chest shape moves by more than 0.1 mm kept its
  change. By the same rule its limit should be about 0.03 mm.
- **The edge of a shape.** With Import, Unity changes normals only on the vertices a shape moves. Blender also bends
  the normals of the unmoved vertices right next to them: up to 7° on the avatar body, 6° on the test mesh.
- **The bake.** The avatar's baked row used a script that does what Blender's **Apply to Basis**
  does,<sup>[[3]](#user-content-sources)</sup> and kept the shape as an empty slot. We also ran Apply to Basis itself on this body
  in Blender 5.3: the normals afterwards matched Blender's normals of the shaped body exactly, and the other shape we
  checked kept its move exactly (the manual says the remaining shapes are recalculated relative to the new
  basis<sup>[[8]](#user-content-sources)</sup>). In our tests Apply to Basis used each selected shape's current **Value**: at 0 it
  just deleted the shape, at 0.5 it applied half.
- **Unity's defaults.** A freshly imported FBX in Unity 2022.3 gets Normals: Import, Blend Shape Normals: Calculate,
  Legacy Blend Shape Normals: off. The VRChat SDK refuses to upload that combination, and its Auto Fix turns Legacy
  on.<sup>[[4]](#user-content-sources)</sup> The poster of a 2024 VRChat feedback request asks for the fix to use None
  instead.<sup>[[5]](#user-content-sources)</sup>
- **Blender's side.** We read Blender's FBX exporter code: 3.3.1, 4.5 and 5.0 write all-zero shape normals; 5.1 is the
  first to write real ones.<sup>[[6]](#user-content-sources)</sup> Our exports used 5.3.
- **The pictures** are Unity 2022.3 renders (built-in render pipeline, Standard shader) and Blender 5.3 Cycles renders
  with the same camera, light and material, and no shadows, so only the normals change the shading. Each Unity render
  was checked against Unity's own blended mesh.
- **What we did not test.** Unity 6 (VRChat's Unity 6 SDK entered open beta on 19 November
  2026<sup>[[7]](#user-content-sources)</sup>); Normals: Calculate; exporting from Blender versions other than 5.3; other avatar
  bases; how it looks inside the VRChat client. The test mesh shows the effect; the avatar body is the main
  measurement.

## Sources

1. VRChat: [Current Unity version](https://creators.vrchat.com/sdk/upgrade/current-unity-version/) (2022.3.22f1).
2. Unity Scripting API (2022.3):
   [SkinnedMeshRenderer.BakeMesh](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/SkinnedMeshRenderer.BakeMesh.html).
3. Blender: the commit that added Apply to Basis,
   ["Shape Keys: Apply to Basis operator"](https://github.com/blender/blender/commit/56049e5a2303b06eb2d9dd9fcf8917a8287c75d1)
   (February 2026, in Blender 5.1).
4. VRChat SDK 3.10.6 ([release notes](https://creators.vrchat.com/releases/release-3-10-6)): the upload check in
   `VRCSdkControlPanelAvatarBuilder.cs` and its Auto Fix.
5. VRChat feedback board:
   ["Don't use LegacyBlendShapeNormals when AutoFixing"](https://feedback.vrchat.com/sdk-bug-reports/p/dont-use-legacyblendshapenormals-when-autofixing-with-blendshapenormals-warning)
   (May 2024).
6. Blender's FBX exporter, `export_fbx_bin.py`, in
   [3.3.1](https://github.com/blender/blender-addons/blob/v3.3.1/io_scene_fbx/export_fbx_bin.py),
   [4.5](https://github.com/blender/blender/blob/v4.5.0/scripts/addons_core/io_scene_fbx/export_fbx_bin.py),
   [5.0](https://github.com/blender/blender/blob/v5.0.0/scripts/addons_core/io_scene_fbx/export_fbx_bin.py) and
   [5.1](https://github.com/blender/blender/blob/v5.1.0/scripts/addons_core/io_scene_fbx/export_fbx_bin.py); and the
   commit ["FBX: Export shape key normals"](https://github.com/blender/blender/commit/0bc5373071c2aa283275ed6a49fe79040fd3753d)
   (November 2025), which says the exporter used to "export all zeros as the delta".
7. VRChat: [Developer Update, 19 November 2026](https://ask.vrchat.com/t/developer-update-19-november-2026/49409).
8. Blender: [Manual, Shape Keys panel (5.1)](https://docs.blender.org/manual/en/5.1/animation/shape_keys/shape_keys_panel.html),
   Apply to Basis.
