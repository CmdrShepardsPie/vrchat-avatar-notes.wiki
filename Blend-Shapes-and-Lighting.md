**Sometimes a [*blend shape*](Glossary#user-content-shape) changes your avatar's shape in Unity, but not its lighting.**
A *blend shape* is a saved change to the model, like a blink, that you can turn on and off. The surface moves, yet Unity
still lights it as if it hadn't. A body *shape* can look strangely flat, or shine in the wrong places. Bumps from a
[*normal map*](Glossary#user-content-normal-map) (an image that adds small surface detail) can point the wrong way. In
Blender the same *shape* looks fine, so this is easy to miss.<sup>[[1]](#user-content-sources)</sup>

![A rounded test cushion with a bulge shape at 100, six ways. Blender: the bulge is shaded as a dome. Unity with
Legacy on: no dome is visible at all. Unity, Import, old FBX: the dome is faceted. Unity, Import, new FBX: the dome
is right but its edge is jagged on one side. Unity, Calculate: the dome is right but a soft patch of custom normals at
lower left has gone. Baked: matches Blender.](images/blend-shape-settings-grey.png)

The same test [mesh](Glossary#user-content-mesh) and *blend shape*, in Blender and in Unity 2022.3 with each [import
setting](https://docs.unity3d.com/2022.3/Documentation/Manual/FBXImporter-Model.html). Two versions of the
[FBX](Glossary#user-content-fbx) file (the model file you move from Blender to Unity) are shown with **Import**.
"Old FBX" stores the *shape*'s [*normals*](Glossary#user-content-normal) (the direction each bit of the surface faces)
as zeros, as Blender 5.0 and earlier do. "New FBX" is from Blender 5.3.<sup>[[1]](#user-content-sources)</sup>

## What to do

The fix depends on whether the *shape* is always on, or moves.

### If the *shape* is always on: make it part of the mesh

This is for a *shape* you never animate, like a body *shape*. In Blender, you [*bake*](Glossary#user-content-bake) it
into the mesh: it becomes a permanent part of the model.

1. Open your model in Blender 5.1 or newer, and select the mesh.
2. In the [**Shape Keys** panel](https://docs.blender.org/manual/en/5.1/animation/shape_keys/shape_keys_panel.html), set
   the *shape*'s **Value** to **1** (fully on).
3. Make sure it is the only *shape* selected.
4. Click **Shape Key Specials (˅) → Apply to Basis**. The base mesh takes on the *shape*, and your other *shapes* keep
   working.<sup>[[2]](#user-content-sources)</sup>
5. Add an empty *shape* with the same name, and move it back to the same place in the list.
6. Export your FBX again.

The body then lights correctly in Unity, with the import settings it already
has.<sup>[[1]](#user-content-sources)</sup>

Step 5 matters because **Apply to Basis** removes the *shape* from the list. Some settings point to a *shape* by its
place in the list (its number). One is the *shape* [*weights*](Glossary#user-content-weight) (how far each *shape* is
turned on) saved in your Unity scene.<sup>[[3]](#user-content-sources)</sup> Another is the eyelid *shapes* in the
VRChat [avatar
descriptor](https://creators.vrchat.com/avatars/creating-your-first-avatar/).<sup>[[4]](#user-content-sources)</sup> An
empty *shape* in the same place keeps those lined up.

**If you share the *baked* base:** it is now a modified base, so read your base's terms before giving it to anyone.

### If the *shape* moves: export from Blender 5.1 and use **Import**

This is for *shapes* you animate, like mouth *shapes*
([visemes](https://creators.vrchat.com/avatars/creating-your-first-avatar/)), blinks and expressions.

1. Export your FBX from Blender 5.1 or newer.
2. In Unity, click your FBX file, and find the **Model** tab in the
   [Inspector](https://docs.unity3d.com/2022.3/Documentation/Manual/UsingTheInspector.html).
3. Untick **Legacy Blend Shape Normals**.
4. Set **Blend Shape Normals** to **Import**. Don't use **Calculate** (see below).
5. Click **Apply**.<sup>[[1]](#user-content-sources)[[5]](#user-content-sources)</sup>

This passes the [VRChat SDK](https://creators.vrchat.com/sdk/)'s upload check.<sup>[[6]](#user-content-sources)</sup>
Expect a few percent more [vertices](Glossary#user-content-vertex) (points of the mesh) in Unity. Every *shape* now
changes the lighting as it moves, which is usually what you want.<sup>[[1]](#user-content-sources)</sup>

To see whether it worked, follow [Checking your avatar](Checking-Your-Avatar).

**Still on an older Blender?** There are real reasons people stay. See
[Still on an older Blender?](Blend-Shape-Normals-in-Detail#user-content-still-on-an-older-blender) for why moving up
helps here, and how to keep an old add-on while you do.

## Why it happens

Lighting comes from the mesh's *normals*: the direction each point of the surface faces. A *blend shape* in an FBX file
can carry how the *normals* change, as well as how the vertices move. Whether Unity uses that depends on two import
settings, and on which Blender version wrote the file.<sup>[[5]](#user-content-sources)</sup>

**The import setting.** In our tests, with **Legacy Blend Shape Normals** on, Unity applied no *normal* changes for any
*blend shape*. That was true even when the file carried them.<sup>[[1]](#user-content-sources)</sup> It is easy to end
up with it on. Unity sets a new model's **Blend Shape Normals** to **Calculate**. The VRChat SDK refuses to upload that,
and the SDK's **Auto Fix** button turns Legacy on.<sup>[[1]](#user-content-sources)[[6]](#user-content-sources)</sup>

**The file.** Blender 5.0 and earlier write no usable *normals* for *shapes* (all zeros). Blender 5.1 and later write
the real ones.<sup>[[7]](#user-content-sources)</sup>

**Colour textures and *normal maps*.** Colour textures are not affected. *Normal maps* are, because Unity reads them in
the surface's [*tangent frame*](Glossary#user-content-frame) (three directions at each point), which follows the
*normals*.<sup>[[1]](#user-content-sources)[[8]](#user-content-sources)</sup>

![The same six cases with a bumpy normal map. With Legacy on, the bumps on the bulge are lit as if the surface were
still flat.](images/blend-shape-settings-normal-map.png)

## The technical detail: what **Import** misses, and why not **Calculate**

**Import** is the best option for moving *shapes*, but not perfect. Unity skips the *normal* change on vertices that
move only a little. On a model made in Blender at scale 1, that means moves under about 3 mm. So the soft edge of a
*shape* can keep its old lighting. Avatar bases that came into Blender from a centimetre FBX are far less
affected.<sup>[[1]](#user-content-sources)</sup>

![Close-up of the bulge: Blender smooth; Unity with the old FBX faceted; Unity with the new FBX smooth except along
part of the edge.](images/import-close-up.png)

**Why not Calculate.** Avoid **Calculate** for **Blend Shape Normals** while **Normals** is set to **Import** (the
default). On the models we tested, Unity then changed the shading well away from the *shape* whenever it was
on.<sup>[[1]](#user-content-sources)</sup> This matches a bug that Unity has fixed only in Unity
6.5.<sup>[[9]](#user-content-sources)</sup> The VRChat SDK refuses it anyway, unless Legacy is
on.<sup>[[6]](#user-content-sources)</sup>

Next: [*Blend shape* *normals* in detail](Blend-Shape-Normals-in-Detail) ·
[Checking your own avatar](Checking-Your-Avatar) · [How we tested it](How-We-Tested-Blend-Shapes)

## Sources

1. Our tests in Unity 2022.3.22f1 on a commercial avatar base and on the test mesh above:
   [How we tested it](How-We-Tested-Blend-Shapes).
2. Blender 5.1: [Manual, Shape Keys
   panel](https://docs.blender.org/manual/en/5.1/animation/shape_keys/shape_keys_panel.html) (**Apply to Basis**) and
   the [5.1 release notes, Animation & Rigging](https://developer.blender.org/docs/release_notes/5.1/animation_rigging/)
   (Shape Keys). That it uses the *shape*'s **Value** is from our own test.
3. Unity Scripting API (2022.3):
   [SkinnedMeshRenderer.SetBlendShapeWeight](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/SkinnedMeshRenderer.SetBlendShapeWeight.html),
   which takes the *shape*'s index; Unity's scene and prefab files save *weight* overrides by position too
   (`m_BlendShapeWeights.Array.data[29]`, from our own project files).
4. VRChat SDK 3.10.6: the avatar descriptor's eye-look editor (`VRCAvatarDescriptorEditor3EyeLook.cs`) stores the eyelid
   *shapes* as index numbers.
5. Unity: [Manual, Model tab (2022.3)](https://docs.unity3d.com/2022.3/Documentation/Manual/FBXImporter-Model.html), the
   **Normals**, **Blend Shape Normals** and **Legacy Blend Shape Normals** settings.
6. VRChat SDK 3.10.6 ([release notes](https://creators.vrchat.com/releases/release-3-10-6)): the upload check in
   `VRCSdkControlPanelAvatarBuilder.cs` that refuses **Blend Shape Normals** on **Calculate** without Legacy, and its
   **Auto Fix**, which turns Legacy on.
7. Blender's FBX exporter, `export_fbx_bin.py`: in
   [5.0](https://github.com/blender/blender/blob/v5.0.0/scripts/addons_core/io_scene_fbx/export_fbx_bin.py) it writes
   zeros as *shape* *normals*; in
   [5.1](https://github.com/blender/blender/blob/v5.1.0/scripts/addons_core/io_scene_fbx/export_fbx_bin.py) the real
   ones.
8. Unity Scripting API (2022.3):
   [Mesh.tangents](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Mesh-tangents.html), "mostly used in
   bump-mapped Shaders"; and [MikkTSpace](https://github.com/mmikk/MikkTSpace), the *tangent* standard Unity calculates
   with.
9. Unity issue tracker:
   [UUM-122300](https://issuetracker.unity.com/issues/6221/blend-shape-normals-are-incorrect-for-fbx-files-when-normals-are-set-to-import-and-blend-shape-normals-are-set-to-calculate),
   "Blend Shape normals are incorrect for .fbx files when Normals are set to Import and Blend Shape Normals are set to
   Calculate".

**Further reading**

- VRChat feedback board: ["Don't use LegacyBlendShapeNormals when
  AutoFixing"](https://feedback.vrchat.com/sdk-bug-reports/p/dont-use-legacyblendshapenormals-when-autofixing-with-blendshapenormals-warning)
  (May 2024), a creator's request to change the SDK's **Auto Fix**.
- Blender 5.1 release notes: [Pipeline & I/O](https://developer.blender.org/docs/release_notes/5.1/pipeline_io/) (FBX:
  "exports shapekey normals").
- Blender: [issue #46019](https://projects.blender.org/blender/blender-addons/issues/46019) (2015), the original report
  that FBX *shapes* carried only the base *shape*'s *normals*.
- Blender: [Manual, Editing Normals](https://docs.blender.org/manual/en/5.1/modeling/meshes/editing/mesh/normals.html),
  on hand-edited ("custom split") *normals*.
