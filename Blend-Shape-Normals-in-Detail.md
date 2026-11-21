**Two things decide whether a blend shape changes the lighting in Unity: what the FBX file carries, and two import
settings.** Blender 5.1 and later write each shape's real normals into the FBX.<sup>[[3]](#user-content-sources)</sup> Unity uses
them only when **Legacy Blend Shape Normals** is off and **Blend Shape Normals** is
**Import**.<sup>[[1]](#user-content-sources)[[2]](#user-content-sources)</sup>

## What Blender exports

Inside Blender, shape keys hold vertex positions only. Blender works out the lighting from the moved mesh as you go,
so a shape always looks right in Blender's viewport.<sup>[[1]](#user-content-sources)</sup>

When you export an FBX, Blender also writes a "normals" array for each shape:<sup>[[3]](#user-content-sources)</sup>

- **Blender 5.0 and earlier** write it as all zeros: no lighting information for the shapes at all. We read the
  exporter's code in 3.3.1, 4.5 and 5.0; the avatar file we tested was written by 3.3.1.
- **Blender 5.1 and later** write the real normals, for every vertex whose position or normal the shape changes.
  Where a shape's normals would all be zero, the exporter nudges one value off zero, because, as its code comment says,
  "some Unity versions (2020-2023)" otherwise recalculate them.

## What Unity does with it

Measured in Unity 2022.3, the version VRChat avatars are built in,<sup>[[4]](#user-content-sources)</sup> with Normals set to
Import and Tangents to Calculate Mikktspace:<sup>[[1]](#user-content-sources)</sup>

| Legacy Blend Shape Normals | Blend Shape Normals | When a shape is on |
| --- | --- | --- |
| On | (hidden<sup>[[2]](#user-content-sources)</sup>) | No normal changes for any shape, even when the file carries them: vertices move, lighting stays as at rest. |
| Off | Import, file from Blender 5.0 or earlier (zeros) | Unity works out normals for the moved vertices itself, face by face. On the dense avatar body: median 0.8°, worst 10° from Blender. On the coarser test mesh: visibly faceted, median 4.9°, worst 11°. |
| Off | Import, file from Blender 5.1 or later | Uses the file's normals, except on vertices that move only a little (see below). On the avatar body: median 0.04°, worst 1°. |
| Off | Calculate | Recomputes every shape's normals its own way. The shape itself looks right, but hand-edited normals elsewhere are lost while it is on: on the avatar body, normals changed on 5,818 vertices all over, by up to 179°. |

![The test mesh with its bulge at 100, in Blender and in Unity with each setting.](images/blend-shape-settings-grey.png)

The Calculate result matches a known Unity bug,
[UUM-122300](https://issuetracker.unity.com/issues/6221/blend-shape-normals-are-incorrect-for-fbx-files-when-normals-are-set-to-import-and-blend-shape-normals-are-set-to-calculate):
with Normals on Import, Unity measures each shape's change from the imported normals instead of from normals worked
out the same way, so the change is wrong wherever the two differ. Unity fixed it in Unity 6.5, behind a new import
setting so that existing assets keep the old behaviour; the report lists no fix for 2022.3.<sup>[[5]](#user-content-sources)</sup>

Unity's manual says Legacy Blend Shape Normals computes "normals based on the Smoothing Angle
value".<sup>[[2]](#user-content-sources)</sup> With Normals set to Import, it applied none at all in our tests, with either kind of
file.<sup>[[1]](#user-content-sources)</sup>

## Small moves get no normal change

With Import, Unity skips the normal change on any vertex that moves less than about 0.003 in the mesh's own
coordinates in the FBX file.<sup>[[1]](#user-content-sources)</sup> Blender's FBX export writes the mesh's own coordinates, so what
that means in real size depends on how the model sits in Blender:

- **A model made in Blender at scale 1** has its coordinates in metres, so moves under about **3 mm** lose their
  normal change. On our test mesh, 29 of the 222 vertices the bulge moves kept their old normals (22 of them move more
  than 0.1 mm), up to 11° off, and the bulge's edge looks jagged in the close-up below. Exporting with **Apply
  Scalings: FBX Units Scale** gave nearly the same result.<sup>[[1]](#user-content-sources)</sup>
- **A model imported into Blender from a centimetre FBX**, as many avatar bases are, keeps its coordinates in
  centimetres (Blender puts a 0.01 scale on its armature instead), so by the same rule the limit should be about
  **0.03 mm**. On the avatar base we tested, every vertex the chest shape moves by more than 0.1 mm kept its normal
  change.<sup>[[1]](#user-content-sources)</sup>
- Blender's **Apply Transform** export option also writes centimetres: on the test mesh, no vertex moving more than
  0.1 mm lost its change. But Blender's own tooltip marks the option experimental and "known to be broken with
  armatures/animations", so we don't suggest it for avatars.<sup>[[6]](#user-content-sources)</sup>

The vertices just outside a shape, which don't move at all, also keep their old normals in Unity. Blender bends them
slightly, so a thin ring at a shape's edge differs: up to 7° on the avatar body, 6° on the test
mesh.<sup>[[1]](#user-content-sources)</sup>

![Close-up of the bulge: Blender smooth; Unity with the old FBX faceted; Unity with the new FBX smooth except along
part of the edge.](images/import-close-up.png)

The [checking script](Checking-Your-Avatar) shows how many moving vertices of each shape get no normal change.

## Why avatars often have Legacy on

Unity 2022.3 gives a newly imported FBX **Normals: Import**, **Blend Shape Normals: Calculate** and **Legacy Blend
Shape Normals: off**.<sup>[[1]](#user-content-sources)</sup> The VRChat SDK refuses to upload a mesh set up like that, with an error
about "skinned meshes that were imported with Blendshape Normals set to 'Calculate'". Its **Auto Fix** button turns
Legacy on, which clears the error and switches the shapes' normals off. Setting **Blend Shape Normals** to **Import**
instead clears the error too.<sup>[[7]](#user-content-sources)</sup> A creator asked VRChat in 2024 to change that Auto
Fix.<sup>[[8]](#user-content-sources)</sup>

## Tangents and normal maps

Unity calculates tangents from the normals (with MikkTSpace), and a normal map is read in the frame they
make.<sup>[[2]](#user-content-sources)[[9]](#user-content-sources)</sup>
If a shape moves the surface but its normals don't change, the tangents don't either, and a normal map on that area is
read in the wrong direction. Fixing the normals (bake, or Import with a file from Blender 5.1 or later) fixes the
tangents too.<sup>[[1]](#user-content-sources)</sup>

![The six cases with a bumpy normal map.](images/blend-shape-settings-normal-map.png)

## The cost of Import

With Legacy off, Unity keeps more data. On the avatar body we tested (18,761 vertices with Legacy on, from either
file), Import added 13 % more vertices with the Blender 3.3.1 file and 6 % with our Blender 5.3 export of it; Calculate
added 21 %.<sup>[[1]](#user-content-sources)</sup> Every shape that moves vertices now changes the lighting too, including visemes
and expressions. That is usually more correct, but it differs from what the avatar looked like before.

## Sources

1. Our tests: [How we tested it](How-We-Tested-Blend-Shapes).
2. Unity: [Manual, Model tab (2022.3)](https://docs.unity3d.com/2022.3/Documentation/Manual/FBXImporter-Model.html),
   the Normals, Blend Shape Normals, Legacy Blend Shape Normals and Tangents settings.
3. Blender's FBX exporter, `io_scene_fbx/export_fbx_bin.py`: in
   [5.0](https://github.com/blender/blender/blob/v5.0.0/scripts/addons_core/io_scene_fbx/export_fbx_bin.py) zeros as
   shape normals; in
   [5.1](https://github.com/blender/blender/blob/v5.1.0/scripts/addons_core/io_scene_fbx/export_fbx_bin.py) the real
   ones and the Unity workaround (around line 811); also
   [3.3.1](https://github.com/blender/blender-addons/blob/v3.3.1/io_scene_fbx/export_fbx_bin.py) (zeros). The change
   is the commit ["FBX: Export shape key normals"](https://github.com/blender/blender/commit/0bc5373071c2aa283275ed6a49fe79040fd3753d)
   (November 2025), listed in the
   [Blender 5.1 release notes, Pipeline & I/O](https://developer.blender.org/docs/release_notes/5.1/pipeline_io/).
4. VRChat: [Current Unity version](https://creators.vrchat.com/sdk/upgrade/current-unity-version/) (2022.3.22f1).
5. Unity issue tracker:
   [UUM-122300](https://issuetracker.unity.com/issues/6221/blend-shape-normals-are-incorrect-for-fbx-files-when-normals-are-set-to-import-and-blend-shape-normals-are-set-to-calculate),
   fixed in Unity 6.5 (6000.5.0a3).
6. Blender 5.3's FBX exporter options (`io_scene_fbx/__init__.py`): the **Apply Transform** tooltip.
7. VRChat SDK 3.10.6 ([release notes](https://creators.vrchat.com/releases/release-3-10-6)): the upload check in
   `VRCSdkControlPanelAvatarBuilder.cs` and its Auto Fix.
8. VRChat feedback board:
   ["Don't use LegacyBlendShapeNormals when AutoFixing"](https://feedback.vrchat.com/sdk-bug-reports/p/dont-use-legacyblendshapenormals-when-autofixing-with-blendshapenormals-warning)
   (May 2024).
9. [MikkTSpace](https://github.com/mmikk/MikkTSpace), the tangent-space standard that Unity's Calculate Mikktspace
   option (the manual calls it "Calculate Tangent Space") uses, and Unity Scripting API (2022.3):
   [Mesh.tangents](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Mesh-tangents.html), "mostly used in
   bump-mapped Shaders".

**Further reading**

- Blender: [issue #46019](https://projects.blender.org/blender/blender-addons/issues/46019) (2015, Blender 2.75): FBX
  shapes carried only the base shape's normals. A developer called it a to-do, since Blender then had no way to read a
  shape key's normals; the 5.1 change addressed it.
- Unity Discussions:
  ["Corrupt normals of shapekeys on Blender FBX export"](https://discussions.unity.com/t/corrupt-normals-of-shapekeys-on-blender-fbx-export-solved/769055)
  (December 2019), "wobbly" shape-key normals from Blender 2.78 and 2.80.
- Unity: [Manual, Work with blend shapes (2022.3)](https://docs.unity3d.com/2022.3/Documentation/Manual/BlendShapes.html).
- Blender: [Manual, Editing Normals](https://docs.blender.org/manual/en/5.1/modeling/meshes/editing/mesh/normals.html),
  on hand-edited ("custom split") normals.
