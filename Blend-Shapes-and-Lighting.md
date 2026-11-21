**Sometimes a [*blend shape*](Glossary#user-content-shape) changes your avatar's shape in Unity, but not its lighting.**
A *blend shape* is a saved change to the model, such as a blink or a smile, that you can turn on and off. When this
problem happens, the surface moves as it should, but Unity goes on lighting it as if it hadn't moved. This means a body
*shape* can look strangely flat, or shine in places where it shouldn't, and the bumps from a
[*normal map*](Glossary#user-content-normal-map) can catch the light from the wrong direction. The same *shape* looks
fine in Blender, so it's easy to miss if that's where you check your work.<sup>[[1]](#user-content-sources)</sup>

![A rounded test cushion with a bulge shape at 100, six ways. Blender: the bulge is shaded as a dome. Unity with
Legacy on: no dome is visible at all. Unity, Import, old FBX: the dome is faceted. Unity, Import, new FBX: the dome
is right but its edge is jagged on one side. Unity, Calculate: the dome is right but a soft patch of custom normals at
lower left has gone. Baked: matches Blender.](images/blend-shape-settings-grey.png)

To show what each setting does, we made a simple test [mesh](Glossary#user-content-mesh): a rounded cushion with one
*blend shape* that pushes a bulge out of its surface. The picture above shows it with the bulge turned fully on, in six
panels. The first panel is Blender, which shows what it should look like. The next four are Unity 2022.3 with the
different [import settings](https://docs.unity3d.com/2022.3/Documentation/Manual/FBXImporter-Model.html) that decide
how Unity lights a *blend shape*. The last panel, "Baked", is in Unity too, but there the bulge was made a permanent
part of the mesh before export, which is the first fix described below.<sup>[[1]](#user-content-sources)</sup>

With **Legacy Blend Shape Normals** on, the bulge doesn't show in the lighting at all. **Import** gets two panels,
because its result depends on what's in the [FBX](Glossary#user-content-fbx) file. The "old FBX" stores the *shape*'s
[*normals*](Glossary#user-content-normal) as zeros, which is how Blender 5.0 and earlier save
them,<sup>[[2]](#user-content-sources)</sup> and with those zeros the bulge comes out faceted. The "new FBX" was
exported from Blender 5.3, which saves the real *normals*, so Unity lights the bulge almost exactly like Blender, except
for a jagged edge on one side, which the
[technical detail](#user-content-the-technical-detail-what-import-misses-and-why-not-calculate) below explains. With
**Calculate**, the bulge looks right, but a soft patch at lower left, made with custom *normals*, has disappeared. The
"Baked" panel matches Blender.<sup>[[1]](#user-content-sources)</sup>

## What to do

Which fix you need depends on how you use the *shape*: whether it stays on all the time, or moves while the avatar is
in use.

### If the *shape* is always on: make it part of the mesh

This fix is for a *shape* you never animate, such as a body *shape* that you set once and leave on. Instead of keeping
it as a *blend shape*, you [*bake*](Glossary#user-content-bake) it into the mesh in Blender, so that it becomes a
permanent part of the model.

1. Open your model in Blender 5.1 or newer, and select the mesh.
2. In the [**Shape Keys** panel](https://docs.blender.org/manual/en/5.1/animation/shape_keys/shape_keys_panel.html), set
   the *shape*'s **Value** to **1**, which means fully on.
3. Make sure it is the only *shape* selected.
4. Click **Shape Key Specials (˅) → Apply to Basis**. The base mesh takes on the *shape*, and your other *shapes* keep
   working.<sup>[[3]](#user-content-sources)</sup>
5. Add an empty *shape* with the same name, and move it back to the same place in the list. The reason is explained
   just below the steps.
6. Export your FBX again.

Once you've done this, the body lights correctly in Unity, and you don't need to change the import settings it already
has.<sup>[[1]](#user-content-sources)</sup>

Step 5 matters because **Apply to Basis** removes the *shape* from the list, and some settings remember a *shape* not by
its name but by its place in the list (its number). One of them is the *shape* [*weights*](Glossary#user-content-weight)
saved in your Unity scene.<sup>[[4]](#user-content-sources)</sup> Another is the choice of eyelid *shapes* in the VRChat
[avatar descriptor](https://creators.vrchat.com/avatars/creating-your-first-avatar/).<sup>[[5]](#user-content-sources)</sup>
Without the empty *shape*, every *shape* after the applied one moves up one place, so those settings would point at the
wrong *shapes*. An empty *shape* in the same place keeps those settings lined up.

**If you share the *baked* base:** it's now a modified version of the base, so read your base's terms before you give
it to anyone.

### If the *shape* moves: export from Blender 5.1 and use **Import**

This fix is for *shapes* you animate, such as mouth *shapes*
([visemes](https://creators.vrchat.com/avatars/creating-your-first-avatar/)), blinks and expressions. These have to
keep moving, so they can't be *baked* in. Instead, you export a file that carries their lighting changes, and tell
Unity to use them.

1. Export your FBX from Blender 5.1 or newer.
2. In Unity, click your FBX file, and find the **Model** tab in the
   [Inspector](https://docs.unity3d.com/2022.3/Documentation/Manual/UsingTheInspector.html).
3. Untick **Legacy Blend Shape Normals**.
4. Set **Blend Shape Normals** to **Import**. Don't use **Calculate**; the technical detail below explains why.
5. Click **Apply**.<sup>[[1]](#user-content-sources)[[6]](#user-content-sources)</sup>

This setup passes the [VRChat SDK](https://creators.vrchat.com/sdk/)'s upload
check.<sup>[[7]](#user-content-sources)</sup> Unity keeps more data when Legacy is off, so expect your model to have a
few percent more [vertices](Glossary#user-content-vertex) in Unity than before. From now on every *shape* changes the
lighting as it moves. That's usually what you want, but it does mean the avatar can look different from
before.<sup>[[1]](#user-content-sources)</sup>

To check that it worked, follow [Checking your avatar](Checking-Your-Avatar).

**Still on an older Blender?** There are real reasons people stay on an older version.
[The detail page](Blend-Shape-Normals-in-Detail#user-content-still-on-an-older-blender) explains why moving up helps
with this problem, and how you can keep using an old add-on while you switch.

## Why it happens

Lighting is worked out from the mesh's *normals*, so when a *blend shape* moves part of the surface, the *normals* there
should turn to match; if they don't, the moved part is lit as if it still faced the old
way.<sup>[[1]](#user-content-sources)</sup> A *blend shape* in an FBX file can carry these *normal* changes as well as
the movements of the vertices. Whether Unity uses them depends on two of its import settings, and on which Blender
version wrote the file.<sup>[[6]](#user-content-sources)[[2]](#user-content-sources)</sup>

**The import setting.** In our tests, when **Legacy Blend Shape Normals** was on, Unity applied no *normal* changes for
any *blend shape*, even when the file carried them.<sup>[[1]](#user-content-sources)</sup> It's easy to end up with
this setting on without meaning to. Unity gives a newly imported model **Blend Shape Normals: Calculate**. The VRChat
SDK refuses to upload a model set up that way, and its **Auto Fix** button deals with that by turning Legacy
on.<sup>[[1]](#user-content-sources)[[7]](#user-content-sources)</sup>

**The file.** Blender 5.0 and earlier save no usable *normals* for *shapes*: they write all zeros. Blender 5.1 and later
save the real ones, so Unity has something to import.<sup>[[2]](#user-content-sources)</sup>

**Colour textures and *normal maps*.** Colour textures are not affected. *Normal maps* are, because Unity reads them in
the surface's [*tangent frame*](Glossary#user-content-frame), and that *frame* follows the *normals*. So when the
*normals* don't change, the bumps in the map are read in the wrong
direction.<sup>[[1]](#user-content-sources)[[8]](#user-content-sources)</sup>

The picture below repeats the same six cases with a bumpy *normal map* on the cushion. With Legacy on, the bumps on the
bulge are lit as if the surface were still flat.

![The same six cases with a bumpy normal map. With Legacy on, the bumps on the bulge are lit as if the surface were
still flat.](images/blend-shape-settings-normal-map.png)

## The technical detail: what **Import** misses, and why not **Calculate**

**Import** is the best option for *shapes* that move, but it isn't perfect. Unity skips the *normal* change on any
vertex that moves only a little. On a model made in Blender at scale 1, "a little" means less than about 3 mm. In
practice, the soft edge of a *shape*, where the vertices move least, can keep its old lighting; that's the jagged edge
in the pictures. Avatar bases that came into Blender from a centimetre FBX are far less affected: their mesh is stored
in centimetres, so the same limit should come to only about 0.03 mm.<sup>[[1]](#user-content-sources)</sup>

The close-up below shows part of the bulge at twice the size: smooth in Blender, faceted in Unity with the old FBX, and
smooth in Unity with the new FBX except along part of its edge.

![Close-up of the bulge: Blender smooth; Unity with the old FBX faceted; Unity with the new FBX smooth except along
part of the edge.](images/import-close-up.png)

**Why not Calculate.** While **Normals** is set to **Import**, which is the default, don't set **Blend Shape Normals**
to **Calculate**. On the models we tested, Unity then changed the shading well away from the *shape* whenever the
*shape* was on.<sup>[[1]](#user-content-sources)</sup> This matches a known bug that Unity has fixed only in Unity
6.5.<sup>[[9]](#user-content-sources)</sup> The VRChat SDK refuses this setting anyway, unless Legacy is
on.<sup>[[7]](#user-content-sources)</sup>

Next: [*Blend shape* *normals* in detail](Blend-Shape-Normals-in-Detail) ·
[Checking your own avatar](Checking-Your-Avatar) · [How we tested it](How-We-Tested-Blend-Shapes)

## Sources

1. Our tests in Unity 2022.3.22f1 on a commercial avatar base and on the test mesh above:
   [How we tested it](How-We-Tested-Blend-Shapes).
2. Blender's FBX exporter, `export_fbx_bin.py`: in
   [5.0](https://github.com/blender/blender/blob/v5.0.0/scripts/addons_core/io_scene_fbx/export_fbx_bin.py) it writes
   zeros as *shape* *normals*; in
   [5.1](https://github.com/blender/blender/blob/v5.1.0/scripts/addons_core/io_scene_fbx/export_fbx_bin.py) the real
   ones.
3. Blender 5.1: [Manual, Shape Keys
   panel](https://docs.blender.org/manual/en/5.1/animation/shape_keys/shape_keys_panel.html) (**Apply to Basis**) and
   the [5.1 release notes, Animation & Rigging](https://developer.blender.org/docs/release_notes/5.1/animation_rigging/)
   (Shape Keys). That it uses the *shape*'s **Value** is from our own test.
4. Unity Scripting API (2022.3):
   [SkinnedMeshRenderer.SetBlendShapeWeight](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/SkinnedMeshRenderer.SetBlendShapeWeight.html),
   which takes the *shape*'s index; Unity's scene and prefab files save *weight* overrides by position too
   (`m_BlendShapeWeights.Array.data[29]`, from our own project files).
5. VRChat SDK 3.10.6: the avatar descriptor's eye-look editor (`VRCAvatarDescriptorEditor3EyeLook.cs`) stores the eyelid
   *shapes* as index numbers.
6. Unity: [Manual, Model tab (2022.3)](https://docs.unity3d.com/2022.3/Documentation/Manual/FBXImporter-Model.html), the
   **Normals**, **Blend Shape Normals** and **Legacy Blend Shape Normals** settings.
7. VRChat SDK 3.10.6 ([release notes](https://creators.vrchat.com/releases/release-3-10-6)): the upload check in
   `VRCSdkControlPanelAvatarBuilder.cs` that refuses **Blend Shape Normals** on **Calculate** without Legacy, and its
   **Auto Fix**, which turns Legacy on.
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
