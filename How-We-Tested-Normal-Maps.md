**For readers who want to check our work.** The short version is
[*Normal maps* that light differently in Unity](Normal-Maps-and-Tangents).

**We [*baked*](Glossary#user-content-bake) [*normal maps*](Glossary#user-content-normal-map) in Blender 5.3 onto simple
test models, exported them to Unity in different ways, and measured, pixel by pixel, how far the direction Unity lights each
point with was from the one the map was made to show.** We used Unity 2022.3.22f1, the version VRChat avatars are built
in.<sup>[[1]](#user-content-sources)</sup> All numbers on these pages are ours unless a source says otherwise.

![The same bake in Blender and in Unity: Blender's Cycles render of the low-poly monkey with its quad bake, Unity with
the same mesh and map, and Unity with the mesh exported as triangles, where faint creases
show.](images/blender-and-unity.png)

## What we built: test meshes, *bakes* and exports

**The test [meshes](Glossary#user-content-mesh)** are Blender's ready-made primitives, with Blender's own
[UVs](Glossary#user-content-uv). They are smooth shaded, with no custom [*normals*](Glossary#user-content-normal)
(hand-edited ones) and no mirrored UVs:

| Mesh | [*Faces*](Glossary#user-content-face) | *Baked* from |
| --- | --- | --- |
| The monkey (Suzanne) | 500 (468 [quads](Glossary#user-content-quad-triangle-and-triangulating), 32 triangles) | the monkey subdivided 4 times (125,952 *faces*) |
| The monkey, subdivided once | 1,968 quads | the same sculpt |
| UV sphere, 16 × 8 | 128 (96 quads, 32 triangles) | a 256 × 128 UV sphere |
| Flat 8 × 8 grid (the control) | 64 quads | a fine grid with smooth bumps |

The monkey is deliberately coarse, so the effects are easy to see; an avatar body is far denser. The grid is the
control. On a flat grid with even UVs, every way of splitting the quads gives the same
[*tangent frame*](Glossary#user-content-frame), so every case should match there.

**The *bakes*:** [Cycles](https://docs.blender.org/manual/en/5.1/render/cycles/baking.html), **Selected to Active**,
**Normal**, [*tangent*](Glossary#user-content-tangent) space, 2048 × 2048, one sample per
[texel](Glossary#user-content-texel) (one pixel of the map), saved as an 8-bit PNG. An object-space *bake* with the same
rays gave, for every texel, the *normal* the *bake* was made to show. Each low-poly mesh (one with few *faces*) was
*baked* three ways:

- as modelled (quads);
- triangulated by a
  [**Triangulate** modifier](https://docs.blender.org/manual/en/5.1/modeling/modifiers/generate/triangulate.html) with
  its defaults (**Quad Method**: **Shortest Diagonal**);
- triangulated with the **Beauty** method, the default of
  [**Ctrl-T**](https://docs.blender.org/manual/en/5.1/modeling/meshes/editing/face/triangulate_faces.html) and of the
  [FBX exporter](https://docs.blender.org/manual/en/5.1/addons/import_export/scene_fbx.html)'s **Triangulate Faces**.

**The exports:** Blender 5.3's FBX exporter with its defaults, plus an export with **Triangulate Faces** ticked and two
(quads and triangles) with **Tangent Space** ticked. On the monkey, **Triangulate Faces** keeps one more triangle than
the **Triangulate** modifier and **Ctrl-T** (968 against 967). Otherwise it matches the **Beauty** *bake* mesh.

**In Unity**, each FBX was imported with each
[import setting](https://docs.unity3d.com/2022.3/Documentation/Manual/FBXImporter-Model.html) tested. For each imported
mesh and map, Unity's GPU (the graphics card) drew the mesh flat in UV space. It used a shader (a program that draws a
surface) built from the
[Standard shader](https://docs.unity3d.com/2022.3/Documentation/Manual/shader-StandardShader.html)'s own *normal-map*
code. So each output pixel is one texel: the *normal* the Standard shader lights that point
with.<sup>[[2]](#user-content-sources)</sup> We compared it with the *normal* the *bake* was made to show, and give the
share of the surface (texels) more than 1° and 5° off. A one-texel border around each
[*UV island*](Glossary#user-content-island) (a connected piece of the UV layout) is left out: about 2.9 million texels
are compared on each monkey.

## Checks that the measurement is right

- **The 8-bit floor.** Reading each 8-bit map back with Blender's own *tangents* and triangles, the way the baker wrote
  it, gives back what the *bake* was made to show. It is within 0.31° on 99 % of the texels on every mesh, worst 1.2°.
  That is the rounding to 8 bits, and the floor of every number on these pages.
- **A wrong reading shows up.** A deliberately wrong reading (green channel flipped, as a DirectX-style map would be) is
  far off: 68 % of the monkey's surface more than 5° off. So the measurement does catch a wrong *frame*.
- **Python agrees with Unity's GPU.** Reading the maps in Python with Unity's own imported mesh data (its *normals*,
  *tangents* and triangles) and the Standard shader's maths gives the same result as Unity's GPU, to within 0.04°.
- **The control matched.** The flat grid matched in every case, every import setting included, to within 0.4°.
- **Repeated from scratch.** The measurements were run twice from scratch, in a new folder and a new Unity project; the
  pictures once. For the two monkeys and the grid, the *bakes*, maps, read-backs and Unity's data came out identical
  (the FBX files themselves weren't compared). Blender built the sphere's *faces* in a different order the second time.
  That changed 172 to 239 of each map's 4.2 million texels by one step in 255, and its results were the same to the
  decimals shown. The **Ctrl-T** [*shape-key*](Glossary#user-content-shape) check ran once.

## How we matched Unity's mesh to Blender's

Each Unity [vertex](Glossary#user-content-vertex) was matched to the Blender
[*face corner*](Glossary#user-content-face-corner) (a *face*'s corner at one vertex) with the same position and UV.
Positions agree to 10⁻⁷ m. Then we compared their *normals* and *tangents*, and which diagonal each quad was split
along.

## Other details: below-surface *normals*, Cycles, the avatar body and the pictures

- ***Normals* bent past the surface.** At a few texels the *bake* points the *normal* more than 90° away from the
  low-poly surface (blue below zero): 0.30 % of the monkey, 0.14 % of the subdivided one, none on the sphere and grid.
  On PC, Unity's Standard shader can't show those. So they count against every Unity case equally, and they set the
  worst case at up to 175°.
- **Blender's Cycles** was measured the same way: an **Emit** *bake* of the **Normal Map** node's output, for each mesh
  and map.
- **The avatar body** is from our earlier project: Unity's *tangents* for the body of a commercial avatar base (25,376
  textured triangles, 76,128 *face corners*), against Blender's. We re-checked them from the saved data for these pages.
- **The pictures** are Unity renders with the built-in render pipeline's Standard shader, one directional light and no
  shadows, and one Blender 5.3 Cycles render with the same camera, light and map. The heat maps are the per-texel
  results above, drawn on the mesh.

## What we did not test

- Other shaders. VRChat avatars often use Poiyomi or lilToon, which may work the *frame* out differently.
- Other bakers: Substance Painter, Marmoset Toolbag, xNormal.
- Compressed *normal maps*.
- Mirrored UVs, n-gons (*faces* with more than four sides), custom *normals* and sharp
  [*edges*](Glossary#user-content-edge).
- *Normal maps* on *blend shapes*.
- Android and Quest, where Unity can read *normal maps* differently.
- Unity 6, Blender's EEVEE, and how it looks inside the VRChat client.

Back: [*Normal maps* and *tangents*](Normal-Maps-and-Tangents) · [In detail](Normal-Map-Tangents-in-Detail) ·
[*Baking* *normal maps* for Unity](Baking-Normal-Maps-for-Unity)

## Sources

1. VRChat: [Current Unity version](https://creators.vrchat.com/sdk/upgrade/current-unity-version/) (2022.3.22f1).
2. Unity 2022.3.22f1's built-in shader source, installed with the editor and in Unity's "Built in shaders" download:
   `CreateTangentToWorldPerVertex` (`UnityStandardUtils.cginc`) and `PerPixelWorldNormal` (`UnityStandardCore.cginc`).
