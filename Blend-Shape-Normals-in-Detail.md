**Technical page.** It goes through the problem in detail, with our measurements. If you only want the fix, see
[the short version](Blend-Shapes-and-Lighting).

**Two things decide whether a [*blend shape*](Glossary#user-content-shape) changes the lighting in Unity: what Blender
saves in the [FBX](Glossary#user-content-fbx) file, and two of Unity's
[import settings](https://docs.unity3d.com/2022.3/Documentation/Manual/FBXImporter-Model.html).** Blender 5.1 and newer
save each *shape*'s real [*normals*](Glossary#user-content-normal) in the file, so Unity has something to
import.<sup>[[1]](#user-content-sources)</sup> Even then, Unity only uses them when **Legacy Blend Shape Normals** is
off and **Blend Shape Normals** is set to **Import**.<sup>[[2]](#user-content-sources)[[3]](#user-content-sources)</sup>
The sections below look at the Blender side first, and then at Unity's.

## What Blender saves in the FBX file

Inside Blender, *shape keys* (Blender's name for *blend shapes*) store only the positions of the
[mesh](Glossary#user-content-mesh)'s [vertices](Glossary#user-content-vertex). Blender works out the lighting from the
moved mesh as you go, so a *shape* always looks right in Blender's viewport (its 3D
view).<sup>[[2]](#user-content-sources)</sup> That's why the problem is easy to miss if you only check your work in
Blender.

When you export an FBX, though, Blender also writes a "normals" array for each *shape*, and what goes into that array
depends on the Blender version:<sup>[[1]](#user-content-sources)</sup>

- **Blender 5.0 and earlier** write it as all zeros, so the file carries no lighting information for the *shapes* at
  all. We know this from reading the exporter's code in 3.3.1, 4.5 and 5.0. The avatar file we tested was written by
  3.3.1, so it has these zeros too.
- **Blender 5.1 and later** write the real *normals*, for every vertex whose position or *normal* the *shape* changes.
  There's one special case: if all of a *shape*'s *normals* would be zero, the exporter nudges one value off zero. It
  does this because, as its code comment says, "some Unity versions (2020-2023)" would otherwise recalculate them.

## Still on an older Blender?

Some avatar creators stay on an older Blender, and there are good reasons to. An add-on they rely on may only work
there. The original [Cats plugin](https://github.com/absolute-quantum/cats-blender-plugin) is one example: its last
release (2021) was for Blender 2.93, its development version reached 3.5, and in late 2023 a helper on its issue tracker
was still telling people to use 3.6 or
older.<sup>[[4]](#user-content-sources)[[5]](#user-content-sources)[[6]](#user-content-sources)</sup> Or maybe the
tutorial you learned from used an older version, or you simply like the way it works. We found no figures on how many
people still use an older Blender.

For *blend shapes*, though, moving up to a newer version really does help:

- **Blender 5.1 and newer** are the first to save your *shapes*' real lighting data (*normals*) in the FBX file, instead
  of zeros.<sup>[[1]](#user-content-sources)[[7]](#user-content-sources)</sup> That's the data Unity's **Import**
  setting uses.
- 5.1 also added **Apply to Basis** and made *shape keys* faster.<sup>[[8]](#user-content-sources)</sup>
  **Apply to Basis** is what the short version's fix for always-on *shapes* uses.
- **Blender 5.2 LTS** is a long-term-support version, which means it still gets fixes until
  July 2028.<sup>[[9]](#user-content-sources)</sup> The current
  [MMD Tools](https://github.com/MMD-Blender/blender_mmd_tools) and
  [VRM add-on](https://github.com/saturday06/VRM-Addon-for-Blender) both support
  it.<sup>[[10]](#user-content-sources)[[11]](#user-content-sources)</sup> The last release of the Cats plugin's
  unofficial continuation runs on 5.2 too, though that project has now stopped.<sup>[[12]](#user-content-sources)</sup>
  Our own test exports came from Blender 5.3, but the change itself arrived in 5.1, so 5.2 includes
  it.<sup>[[1]](#user-content-sources)[[2]](#user-content-sources)</sup>

**Need an old add-on for one step?** You don't have to give it up. You can keep both versions installed, because each
Blender version keeps its own settings and add-ons.<sup>[[13]](#user-content-sources)</sup> That means you can do that
one step in the old Blender first, and then finish in the new one:

1. Do that step in the old Blender and save the file.
2. Open the file in the new Blender. Newer versions can open files saved by older ones. If a much older file gives
   trouble, Blender's manual suggests opening it in a version or two in between
   first.<sup>[[14]](#user-content-sources)</sup>
3. Export the FBX from the new Blender.

Keep to that order, because files don't travel well the other way: an older Blender may lose data from a file saved by a
newer one, or not open it at all.<sup>[[14]](#user-content-sources)</sup>

## What each Unity setting does with it

Once the file is in Unity, two import settings decide what happens to the *shapes*' *normals*:
**Legacy Blend Shape Normals**, and **Blend Shape Normals**. The table below shows what each combination did in our
tests. We measured this in Unity 2022.3, the version VRChat avatars are built
in.<sup>[[15]](#user-content-sources)</sup> We set **Normals** to **Import** and **Tangents** to
**Calculate Mikktspace**.<sup>[[2]](#user-content-sources)</sup>

To show how close Unity came to Blender, we measured the angle between Unity's *normals* and Blender's at each point:
the smaller the angle, the closer the match. In the table, "median" is the middle value of those angles, and "worst" is
the largest.

| **Legacy Blend Shape Normals** | **Blend Shape Normals** | When a *shape* is on |
| --- | --- | --- |
| On | (hidden<sup>[[3]](#user-content-sources)</sup>) | No *normal* changes for any *shape*, even when the file carries them. The vertices move, but the lighting stays as at rest. |
| Off | **Import**, file from Blender 5.0 or earlier (zeros) | Unity works out *normals* for the moved vertices itself, one [*face*](Glossary#user-content-face) at a time. On the dense avatar body: median 0.8°, worst 10° from Blender. On the coarser test mesh: visibly faceted, median 4.9°, worst 11°. |
| Off | **Import**, file from Blender 5.1 or later | Uses the file's *normals*, except on vertices that move only a little (see below). On the avatar body: median 0.04°, worst 1°. |
| Off | **Calculate** | Works out every *shape*'s *normals* again, its own way. The *shape* itself looks right. But hand-edited *normals* elsewhere are lost while it is on: on the avatar body, *normals* changed on 5,818 vertices all over, by up to 179°. |

The picture below shows the same settings on our test mesh, a rounded cushion with one bulge *shape*, here turned fully
on. The first panel, from Blender, shows the correct look. With Legacy on, the bulge doesn't show in the lighting at
all. With **Import**, the old FBX, which carries zeros, makes it faceted, and the new one from Blender 5.3 gets it right
except for a jagged edge on one side. With **Calculate**, the bulge itself looks right, but the soft patch of
hand-edited *normals* at lower left has gone. The last panel, where the bulge was made a permanent part of the mesh,
matches Blender.

![The test mesh with its bulge at 100, in Blender and in Unity with each setting.](images/blend-shape-settings-grey.png)

### Why **Calculate** goes wrong

The **Calculate** result matches a known Unity bug,
[UUM-122300](https://issuetracker.unity.com/issues/6221/blend-shape-normals-are-incorrect-for-fbx-files-when-normals-are-set-to-import-and-blend-shape-normals-are-set-to-calculate).
With **Calculate**, Unity works out every *shape*'s *normals* again itself. But with **Normals** on **Import**, it
measures each *shape*'s change from the imported *normals*, not from *normals* worked out the same way. So the change
comes out wrong wherever the two differ, such as on hand-edited *normals*.<sup>[[2]](#user-content-sources)</sup> Unity
fixed the bug in Unity 6.5, behind a new import setting, so that existing assets keep the old behaviour. The report
lists no fix for 2022.3.<sup>[[16]](#user-content-sources)</sup>

### What **Legacy Blend Shape Normals** does in practice

Unity's manual says **Legacy Blend Shape Normals** computes "normals based on the Smoothing Angle
value".<sup>[[3]](#user-content-sources)</sup> In our tests, though, with **Normals** set to **Import**, it applied no
*normal* changes for any *shape*, with either kind of file.<sup>[[2]](#user-content-sources)</sup> This means the moved
parts keep the lighting they had at rest, as the first row of the table shows.

## Vertices that move only a little get no *normal* change

Even with a file from Blender 5.1 or later, **Import** isn't perfect. Unity skips the *normal* change on any vertex that
moves less than about 0.003, measured in the mesh's own coordinates in the FBX
file.<sup>[[2]](#user-content-sources)</sup> Blender's
[FBX export](https://docs.blender.org/manual/en/5.1/addons/import_export/scene_fbx.html) writes the mesh's own
coordinates, so what that limit means in real size depends on how the model sits in Blender:

- **A model made in Blender at scale 1** has its coordinates in metres, so moves under about **3 mm** lose their
  *normal* change. On our test mesh, 29 of the 222 vertices the bulge moves kept their old *normals*, up to 11° off, and
  22 of those move more than 0.1 mm. That's why the bulge's edge looks jagged in the close-up below. Exporting with
  **Apply Scalings: FBX Units Scale** gave nearly the same result.<sup>[[2]](#user-content-sources)</sup>
- **A model imported into Blender from a centimetre FBX**, as many avatar bases are, keeps its coordinates in
  centimetres, because Blender puts a 0.01 scale on its armature (the skeleton) instead. So by the same rule, the limit
  should be only about **0.03 mm**. On the avatar base we tested, every vertex the chest *shape* moves by more than
  0.1 mm kept its *normal* change.<sup>[[2]](#user-content-sources)</sup>
- Blender's **Apply Transform** export option also writes centimetres, and on the test mesh no vertex moving more than
  0.1 mm lost its change. But Blender's own tooltip marks the option experimental and "known to be broken with
  armatures/animations", so we don't suggest it for avatars.<sup>[[17]](#user-content-sources)</sup>

There's also a difference at the very edge of a *shape*. The vertices just outside it don't move at all, so Unity keeps
their old *normals*. Blender, though, works out the lighting from the moved mesh, so it bends them slightly. This leaves
a thin ring around a *shape*'s edge that differs between the two programs: up to 7° on the avatar body, and 6° on the
test mesh.<sup>[[2]](#user-content-sources)</sup>

The close-up below shows part of the test bulge at twice the size, in Blender and in Unity with **Import** and each kind
of file. With the old FBX the bulge is faceted. With the new one it's smooth, except along part of its edge.

![Close-up of the bulge: Blender smooth; Unity with the old FBX faceted; Unity with the new FBX smooth except along
part of the edge.](images/import-close-up.png)

The [checking script](Checking-Your-Avatar) shows, for your own avatar, how many moving vertices of each *shape* get no
*normal* change.

## Why avatars often have Legacy on

It's easy for an avatar to end up with Legacy on without anyone meaning to, because of the way Unity's defaults and the
[VRChat SDK](https://creators.vrchat.com/sdk/) fit together. Unity 2022.3 gives a newly imported FBX
**Normals: Import**, **Blend Shape Normals: Calculate** and
**Legacy Blend Shape Normals: off**.<sup>[[2]](#user-content-sources)</sup> The VRChat SDK refuses to upload a mesh
set up like that. Its error is about "skinned meshes that were imported with Blendshape Normals set to
'Calculate'".<sup>[[18]](#user-content-sources)</sup>

The SDK's **Auto Fix** button clears the error by turning Legacy on, but that also switches the *shapes*' *normals* off.
Setting **Blend Shape Normals** to **Import** instead clears the error too.<sup>[[18]](#user-content-sources)</sup>
That's the setting the short version's fix for moving *shapes* uses. A creator asked VRChat in 2024 to change that
**Auto Fix**.<sup>[[19]](#user-content-sources)</sup>

## Why *normal maps* are affected too

The problem isn't limited to plain shading. Unity calculates [*tangents*](Glossary#user-content-tangent) from the
*normals*, with [MikkTSpace](Glossary#user-content-mikktspace), and a [*normal map*](Glossary#user-content-normal-map)
is read in the [*frame*](Glossary#user-content-frame) they
make.<sup>[[3]](#user-content-sources)[[20]](#user-content-sources)</sup> So if a *shape* moves the surface but its
*normals* don't change, the *tangents* don't change either, and a *normal map* on that area is read in the wrong
direction. Fixing the *normals* fixes the *tangents* too, so the same fixes work here:
[*bake*](Glossary#user-content-bake) the *shape* in, or use **Import** with a file from Blender 5.1 or
later.<sup>[[2]](#user-content-sources)</sup>

The picture below repeats the six cases with a bumpy *normal map* on the test mesh. With Legacy on, the bumps on the
bulge are lit as if the surface were still flat.

![The six cases with a bumpy normal map.](images/blend-shape-settings-normal-map.png)

## What switching to **Import** costs

Turning Legacy off has two side effects. The first is that Unity keeps more data. The avatar body we tested has 18,761
vertices with Legacy on, from either file. **Import** added 13 % more vertices with the Blender 3.3.1 file, and 6 % with
our Blender 5.3 export of it. **Calculate** added 21 %.<sup>[[2]](#user-content-sources)</sup>

The second is that every *shape* that moves vertices now changes the lighting too, including mouth *shapes*
([visemes](https://creators.vrchat.com/avatars/creating-your-first-avatar/)) and expressions. That is usually more
correct, but it differs from what the avatar looked like before.

## Sources

1. Blender's FBX exporter, `io_scene_fbx/export_fbx_bin.py`: in
   [5.0](https://github.com/blender/blender/blob/v5.0.0/scripts/addons_core/io_scene_fbx/export_fbx_bin.py) zeros as
   *shape* *normals*; in
   [5.1](https://github.com/blender/blender/blob/v5.1.0/scripts/addons_core/io_scene_fbx/export_fbx_bin.py) the real
   ones and the Unity workaround (around line 811); also
   [3.3.1](https://github.com/blender/blender-addons/blob/v3.3.1/io_scene_fbx/export_fbx_bin.py) (zeros). The change is
   the commit ["FBX: Export shape key
   normals"](https://github.com/blender/blender/commit/0bc5373071c2aa283275ed6a49fe79040fd3753d) (November 2025), listed
   in the [Blender 5.1 release notes, Pipeline &
   I/O](https://developer.blender.org/docs/release_notes/5.1/pipeline_io/).
2. Our tests: [How we tested it](How-We-Tested-Blend-Shapes).
3. Unity: [Manual, Model tab (2022.3)](https://docs.unity3d.com/2022.3/Documentation/Manual/FBXImporter-Model.html), the
   **Normals**, **Blend Shape Normals**, **Legacy Blend Shape Normals** and **Tangents** settings.
4. The original Cats plugin, [release 0.19.0](https://github.com/absolute-quantum/cats-blender-plugin/releases/tag/0.19.0)
   (June 2021, its last): "Fully compatible with Blender 2.93".
5. The original Cats plugin's development branch: commit ["Bump supported blender version to
   3.5"](https://github.com/absolute-quantum/cats-blender-plugin/commit/4055e062f7526b19125b901c2cf54dd0b14a5886) (April 2023).
6. Cats plugin [issue #655](https://github.com/absolute-quantum/cats-blender-plugin/issues/655) (December 2023):
   "Cats does not support blender 4.0", "downgrade to blender 3.6 or below".
7. Blender: [5.1 release notes, Pipeline & I/O](https://developer.blender.org/docs/release_notes/5.1/pipeline_io/),
   "FBX exporter now also exports shapekey normals".
8. Blender: [5.1 release notes, Animation & Rigging](https://developer.blender.org/docs/release_notes/5.1/animation_rigging/),
   the new **Apply to Basis** operator and faster *shape key* evaluation.
9. Blender: [Blender 5.2 LTS](https://www.blender.org/releases/5-2/), "Supported until July 2028"; and
   [Long-term support](https://www.blender.org/download/lts/), critical fixes "throughout a 2-year time span".
10. [MMD Tools](https://github.com/MMD-Blender/blender_mmd_tools), README: version compatibility, Blender 4.2-5.2.
11. [VRM Add-on for Blender](https://github.com/saturday06/VRM-Addon-for-Blender), README and add-on manifest:
   Blender 4.2 up to 5.3 (its manifest's maximum, 5.4.0, is the first version it doesn't support).
12. [Cats Blender Plugin (unofficial continuation)](https://github.com/teamneoneko/Cats-Blender-Plugin), README:
   final release 5.3.1.0 for Blender 5.2 and 5.3; archived in November 2026.
13. Blender: [Manual, Blender's Directory Layout](https://docs.blender.org/manual/en/5.1/advanced/blender_directory_layout.html):
   preferences, add-ons and extensions are kept in a folder named for each version (for example `Blender\5.1\`).
14. Blender: [Manual, Compatibility](https://docs.blender.org/manual/en/5.1/files/blend/compatibility.html): opening
   older files "is expected to give very good and usable results"; for much older files, intermediary releases can
   help; opening a newer file can lose data, and older versions may not open it at all.
15. VRChat: [Current Unity version](https://creators.vrchat.com/sdk/upgrade/current-unity-version/) (2022.3.22f1).
16. Unity issue tracker:
   [UUM-122300](https://issuetracker.unity.com/issues/6221/blend-shape-normals-are-incorrect-for-fbx-files-when-normals-are-set-to-import-and-blend-shape-normals-are-set-to-calculate),
   fixed in Unity 6.5 (6000.5.0a3).
17. Blender 5.3's FBX exporter options (`io_scene_fbx/__init__.py`): the **Apply Transform** tooltip.
18. VRChat SDK 3.10.6 ([release notes](https://creators.vrchat.com/releases/release-3-10-6)): the upload check in
   `VRCSdkControlPanelAvatarBuilder.cs` and its **Auto Fix**.
19. VRChat feedback board: ["Don't use LegacyBlendShapeNormals when
   AutoFixing"](https://feedback.vrchat.com/sdk-bug-reports/p/dont-use-legacyblendshapenormals-when-autofixing-with-blendshapenormals-warning)
   (May 2024).
20. [MikkTSpace](https://github.com/mmikk/MikkTSpace), the *tangent*-space standard that Unity's **Calculate Mikktspace**
   option (the manual calls it "Calculate Tangent Space") uses, and Unity Scripting API (2022.3):
   [Mesh.tangents](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Mesh-tangents.html), "mostly used in
   bump-mapped Shaders".

**Further reading**

- Blender: [issue #46019](https://projects.blender.org/blender/blender-addons/issues/46019) (2015, Blender 2.75): FBX
  *shapes* carried only the base *shape*'s *normals*. A developer called it a to-do, since Blender then had no way to
  read a *shape key*'s *normals*; the 5.1 change addressed it.
- Unity Discussions: ["Corrupt normals of shapekeys on Blender FBX
  export"](https://discussions.unity.com/t/corrupt-normals-of-shapekeys-on-blender-fbx-export-solved/769055) (December
  2019), "wobbly" *shape-key* *normals* from Blender 2.78 and 2.80.
- Unity: [Manual, Work with blend shapes
  (2022.3)](https://docs.unity3d.com/2022.3/Documentation/Manual/BlendShapes.html).
- Blender: [Manual, Editing Normals](https://docs.blender.org/manual/en/5.1/modeling/meshes/editing/mesh/normals.html),
  on hand-edited ("custom split") *normals*.
