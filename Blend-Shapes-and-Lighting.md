**A blend shape can change your avatar's shape in Unity without changing its lighting.** The vertices move, but
Unity keeps lighting them as if they hadn't: a body shape looks oddly flat, highlights sit in the wrong place, and
bumpy detail from a normal map points the wrong way. In Blender the same shape looks fine, which makes this easy to
miss.<sup>[[1]](#user-content-sources)</sup>

![A rounded test cushion with a bulge shape at 100, six ways. Blender: the bulge is shaded as a dome. Unity with
Legacy on: no dome is visible at all. Unity, Import, old FBX: the dome is faceted. Unity, Import, new FBX: the dome
is right but its edge is jagged on one side. Unity, Calculate: the dome is right but a soft patch of custom normals at
lower left has gone. Baked: matches Blender.](images/blend-shape-settings-grey.png)

*The same test mesh and blend shape, in Blender and in Unity 2022.3 with each import setting. "Old FBX": shape
normals written as zeros, as Blender 5.0 and earlier do. "New FBX": Blender 5.3.<sup>[[1]](#user-content-sources)</sup>*

**The fix depends on the shape.** If the shape is always on (a body shape you never animate), bake it into the mesh
in Blender. If it moves (visemes, blinks, expressions), export the FBX from Blender 5.1 or later and, in Unity's import
settings, turn **Legacy Blend Shape Normals** off and set **Blend Shape Normals** to
**Import**.<sup>[[1]](#user-content-sources)[[2]](#user-content-sources)</sup>

## Why Unity keeps the old lighting

Lighting comes from the mesh's **normals**: the direction each point of the surface faces. A blend shape in an FBX
file can carry how the normals change, as well as how the vertices move. Whether Unity uses that depends on two
import settings, and on which Blender version wrote the file.<sup>[[2]](#user-content-sources)</sup>

With **Legacy Blend Shape Normals** on, Unity applied no normal changes for any blend shape in our tests, even when
the file carried them.<sup>[[1]](#user-content-sources)</sup> It is easy to end up with it on: Unity sets a new model's **Blend
Shape Normals** to **Calculate**, the VRChat SDK refuses to upload that, and the SDK's **Auto Fix** button turns Legacy
on.<sup>[[1]](#user-content-sources)[[3]](#user-content-sources)</sup> The other half is the file: Blender 5.0 and earlier write no usable
normals for shapes (all zeros); Blender 5.1 and later write the real ones.<sup>[[4]](#user-content-sources)</sup>

Import is the best option for moving shapes, but not perfect: Unity skips the normal change on vertices that move only
a little. On a model made in Blender at scale 1, that means moves under about 3 mm, so the soft edge of a shape can
keep its old lighting. Avatar bases that came into Blender from a centimetre FBX are far less
affected.<sup>[[1]](#user-content-sources)</sup>

![Close-up of the bulge: Blender smooth; Unity with the old FBX faceted; Unity with the new FBX smooth except along
part of the edge.](images/import-close-up.png)

![The same six cases with a bumpy normal map. With Legacy on, the bumps on the bulge are lit as if the surface were
still flat.](images/blend-shape-settings-normal-map.png)

## Which fix for which shape

- **Always-on shape → bake it.** In Blender 5.1 or later, set the shape's **Value** to **1**, make sure it is the only
  shape selected, and use **Shape Key Specials (˅) → Apply to Basis**. The base takes the shape, and your other shapes
  keep working. The body then lights correctly with the import settings it already has.<sup>[[1]](#user-content-sources)[[5]](#user-content-sources)</sup>
- **Keep the slot.** Apply to Basis removes the shape from the list, and some settings point to a shape by its place
  in the list: the shape weights saved in your Unity scene<sup>[[6]](#user-content-sources)</sup> and the VRChat avatar
  descriptor's eyelid shapes.<sup>[[7]](#user-content-sources)</sup> To keep those lined up, add an empty shape with the same name
  and move it back into the same place.
- **Moving shape → Blender 5.1+ and Import.** Expect a few percent more vertices in Unity, and every shape now changes
  the lighting as it moves (usually what you want).<sup>[[1]](#user-content-sources)</sup> This passes the VRChat SDK's
  check.<sup>[[3]](#user-content-sources)</sup>
- **Avoid "Calculate"** for Blend Shape Normals while Normals is set to Import (the default): on the models we tested,
  Unity then changed the shading well away from the shape whenever it was on.<sup>[[1]](#user-content-sources)</sup> This matches
  a bug Unity has fixed only in Unity 6.5.<sup>[[8]](#user-content-sources)</sup> The VRChat SDK refuses it anyway, unless Legacy
  is on.<sup>[[3]](#user-content-sources)</sup>
- **Colour textures are not affected.** Normal maps are, because Unity reads them in the surface's tangent frame,
  which follows the normals.<sup>[[1]](#user-content-sources)[[9]](#user-content-sources)</sup>
- **Sharing a baked base:** it is a modified base, so read your base's terms before giving it to anyone.

Next: [Blend shape normals in detail](Blend-Shape-Normals-in-Detail) · [Checking your own avatar](Checking-Your-Avatar)
· [How we tested it](How-We-Tested-Blend-Shapes)

## Sources

1. Our tests in Unity 2022.3.22f1 on a commercial avatar base and on the test mesh above:
   [How we tested it](How-We-Tested-Blend-Shapes).
2. Unity: [Manual, Model tab (2022.3)](https://docs.unity3d.com/2022.3/Documentation/Manual/FBXImporter-Model.html),
   the Normals, Blend Shape Normals and Legacy Blend Shape Normals settings.
3. VRChat SDK 3.10.6 ([release notes](https://creators.vrchat.com/releases/release-3-10-6)): the upload check in
   `VRCSdkControlPanelAvatarBuilder.cs` that refuses Blend Shape Normals on Calculate without Legacy, and its Auto Fix,
   which turns Legacy on.
4. Blender's FBX exporter, `export_fbx_bin.py`: in
   [5.0](https://github.com/blender/blender/blob/v5.0.0/scripts/addons_core/io_scene_fbx/export_fbx_bin.py) it writes
   zeros as shape normals; in
   [5.1](https://github.com/blender/blender/blob/v5.1.0/scripts/addons_core/io_scene_fbx/export_fbx_bin.py) the real
   ones.
5. Blender 5.1: [Manual, Shape Keys panel](https://docs.blender.org/manual/en/5.1/animation/shape_keys/shape_keys_panel.html)
   (Apply to Basis) and the
   [5.1 release notes, Animation & Rigging](https://developer.blender.org/docs/release_notes/5.1/animation_rigging/)
   (Shape Keys). That it uses the shape's Value is from our own test.
6. Unity Scripting API (2022.3):
   [SkinnedMeshRenderer.SetBlendShapeWeight](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/SkinnedMeshRenderer.SetBlendShapeWeight.html),
   which takes the shape's index; Unity's scene and prefab files save weight overrides by position too
   (`m_BlendShapeWeights.Array.data[29]`, from our own project files).
7. VRChat SDK 3.10.6: the avatar descriptor's eye-look editor (`VRCAvatarDescriptorEditor3EyeLook.cs`) stores the
   eyelid shapes as index numbers.
8. Unity issue tracker:
   [UUM-122300](https://issuetracker.unity.com/issues/6221/blend-shape-normals-are-incorrect-for-fbx-files-when-normals-are-set-to-import-and-blend-shape-normals-are-set-to-calculate),
   "Blend Shape normals are incorrect for .fbx files when Normals are set to Import and Blend Shape Normals are set to
   Calculate".
9. Unity Scripting API (2022.3): [Mesh.tangents](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Mesh-tangents.html),
   "mostly used in bump-mapped Shaders"; and [MikkTSpace](https://github.com/mmikk/MikkTSpace), the tangent standard
   Unity calculates with.

**Further reading**

- VRChat feedback board:
  ["Don't use LegacyBlendShapeNormals when AutoFixing"](https://feedback.vrchat.com/sdk-bug-reports/p/dont-use-legacyblendshapenormals-when-autofixing-with-blendshapenormals-warning)
  (May 2024), a creator's request to change the SDK's Auto Fix.
- Blender 5.1 release notes: [Pipeline & I/O](https://developer.blender.org/docs/release_notes/5.1/pipeline_io/)
  (FBX: "exports shapekey normals").
- Blender: [issue #46019](https://projects.blender.org/blender/blender-addons/issues/46019) (2015), the original
  report that FBX shapes carried only the base shape's normals.
- Blender: [Manual, Editing Normals](https://docs.blender.org/manual/en/5.1/modeling/meshes/editing/mesh/normals.html),
  on hand-edited ("custom split") normals.
