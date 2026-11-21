**We baked tangent-space normal maps in Blender 5.3 onto simple test meshes, exported them to Unity 2022.3.22f1 in
different ways, and compared, texel by texel, the normal Unity lights each point with against the normal the bake was
made to show.** Unity 2022.3.22f1 is the version VRChat avatars are built in.<sup>[[1]](#user-content-sources)</sup> All numbers on
these pages are ours unless a source says otherwise.

![The same bake in Blender and in Unity: Blender's Cycles render of the low-poly monkey with its quad bake, Unity with
the same mesh and map, and Unity with the mesh exported as triangles, where faint creases
show.](images/blender-and-unity.png)

## Test meshes, bakes and exports

**The test meshes** are Blender primitives with Blender's own UVs, smooth shaded, with no custom normals and no
mirrored UVs:

| Mesh | Faces | Baked from |
| --- | --- | --- |
| The monkey (Suzanne) | 500 (468 quads, 32 triangles) | the monkey subdivided 4 times (125,952 faces) |
| The monkey, subdivided once | 1,968 quads | the same sculpt |
| UV sphere, 16 × 8 | 128 (96 quads, 32 triangles) | a 256 × 128 UV sphere |
| Flat 8 × 8 grid (the control) | 64 quads | a fine grid with smooth bumps |

The monkey is deliberately coarse, so the effects are easy to see; an avatar body is far denser. The grid is the
control: on a flat grid with even UVs, every way of splitting the quads gives the same frame, so every case should
match there.

**The bakes:** Cycles, **Selected to Active**, **Normal**, tangent space, 2048 × 2048, one sample per texel, saved as
an 8-bit PNG. An object-space bake with the same rays gave, for every texel, the normal the bake was made to show.
Each low-poly mesh was baked three ways: as modelled (quads), triangulated by a **Triangulate** modifier with its
defaults (Quad Method: Shortest Diagonal), and triangulated with the **Beauty** method (the default of **Ctrl-T** and
of the FBX exporter's **Triangulate Faces**).

**The exports:** Blender 5.3's FBX exporter with its defaults, plus an export with **Triangulate Faces** ticked and two
(quads and triangles) with **Tangent Space** ticked. On the monkey, Triangulate Faces keeps one more triangle than the
Triangulate modifier and Ctrl-T (968 against 967); otherwise it matches the Beauty bake mesh.

**In Unity**, each FBX was imported with each setting tested. For each imported mesh and map, Unity's GPU drew the
mesh flat in UV space with a shader built from the Standard shader's own normal-map code, so each output pixel is one
texel: the normal the Standard shader lights that point with.<sup>[[2]](#user-content-sources)</sup> We compared it with the normal
the bake was made to show and give the share of the surface (texels) more than 1° and 5° off. A one-texel border at
the edges of the UV islands is left out: about 2.9 million texels are compared on each monkey.

## How we checked it, and what we didn't test

- **Checks that the measurement is right:**
  - Reading each 8-bit map back with Blender's own tangents and triangles, the way the baker wrote it, gives back what
    the bake was made to show: within 0.31° on 99 % of the texels on every mesh, worst 1.2°. That is the rounding to 8
    bits, and the floor of every number on these pages.
  - A deliberately wrong reading (green channel flipped, as a DirectX-style map would be) is far off: 68 % of the
    monkey's surface more than 5° off. So the measurement does catch a wrong frame.
  - Reading the maps in Python with Unity's own imported mesh data (its normals, tangents and triangles) and the
    Standard shader's maths gives the same result as Unity's GPU, to within 0.04°.
  - The flat grid matched in every case, every import setting included, to within 0.4°.
  - The measurements were run twice from scratch, in a new folder and a new Unity project; the pictures once. For the
    two monkeys and the grid, the bakes, maps, read-backs and Unity's data came out identical (the FBX files themselves
    weren't compared). Blender built the sphere's faces in a different order the second time, which changed 172 to 239
    of each map's 4.2 million texels by one step in 255; its results were the same to the decimals shown. The Ctrl-T
    shape-key check ran once.
- **Unity's mesh against Blender's:** each Unity vertex was matched to the Blender face corner with the same position
  and UV (positions agree to 10⁻⁷ m). Then we compared their normals and tangents, and which diagonal each quad was
  split along.
- **Normals bent past the surface.** At a few texels the bake points the normal more than 90° away from the low-poly
  surface (blue below zero): 0.30 % of the monkey, 0.14 % of the subdivided one, none on the sphere and grid. On PC,
  Unity's Standard shader can't show those, so they count against every Unity case equally; they set the worst case at up to
  175°.
- **Blender's Cycles** was measured the same way: an Emit bake of the Normal Map node's output, for each mesh and map.
- **The avatar body** is from our earlier project: Unity's tangents for the body of a commercial avatar base (25,376
  textured triangles, 76,128 face corners), against Blender's, re-checked from the saved data for these pages.
- **The pictures** are Unity renders with the built-in render pipeline's Standard shader, one directional light and no
  shadows, and one Blender 5.3 Cycles render with the same camera, light and map. The heat maps are the per-texel
  results above, drawn on the mesh.
- **What we did not test:** other shaders (VRChat avatars often use Poiyomi or lilToon, which may work the frame out
  differently), other bakers (Substance Painter, Marmoset Toolbag, xNormal), compressed normal maps, mirrored UVs,
  n-gons, custom normals and sharp edges, normal maps on blend shapes, Android and Quest (where Unity can read normal
  maps differently), Unity 6, Blender's EEVEE, and how it looks inside the VRChat client.

Back: [Normal maps and tangents](Normal-Maps-and-Tangents) · [In detail](Normal-Map-Tangents-in-Detail) ·
[Baking normal maps for Unity](Baking-Normal-Maps-for-Unity)

## Sources

1. VRChat: [Current Unity version](https://creators.vrchat.com/sdk/upgrade/current-unity-version/) (2022.3.22f1).
2. Unity 2022.3.22f1's built-in shader source, installed with the editor and in Unity's "Built in shaders" download:
   `CreateTangentToWorldPerVertex` (`UnityStandardUtils.cginc`) and `PerPixelWorldNormal` (`UnityStandardCore.cginc`).
