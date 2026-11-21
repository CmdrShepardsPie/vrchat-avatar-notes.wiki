**Technical page.** For the fix, see [*Normal maps* that light differently in Unity](Normal-Maps-and-Tangents).

**Three things decide how a [*normal map*](Glossary#user-content-normal-map) lights each point: the
[*tangents*](Glossary#user-content-tangent) at the corners of its
[triangle](Glossary#user-content-quad-triangle-and-triangulating), which triangle the point is in, and how the shader
blends between those corners.** On the same [mesh](Glossary#user-content-mesh),
[Blender's baker](https://docs.blender.org/manual/en/5.1/render/cycles/baking.html) and Unity agree on the first two,
apart from a few quads. They differ slightly on the third, and that matters mostly on coarse (low-detail)
meshes.<sup>[[1]](#user-content-sources)</sup> This page explains each of the three, then gives our measurements for
every [*bake*](Glossary#user-content-bake), export and
[import setting](https://docs.unity3d.com/2022.3/Documentation/Manual/FBXImporter-Model.html) we tried.

Our test meshes are a coarse monkey head, the same monkey subdivided once to give it four times the
[*faces*](Glossary#user-content-face), a sphere, and a flat grid that serves as a control.
[How we tested it](How-We-Tested-Normal-Maps) describes them.

## What a *normal map* stores

When Blender *bakes* a *normal map*, its **Space** setting is **Tangent** by
default.<sup>[[2]](#user-content-sources)</sup> In such a map, each pixel stores a direction relative to the surface,
rather than a fixed direction. Red and green tilt the [*normal*](Glossary#user-content-normal) along two directions in
the surface: the ***tangent*** and the **bitangent**, which follow the [UV map](Glossary#user-content-uv). Blue is how
much of it stays along the surface's own
***normal***.<sup>[[2]](#user-content-sources)[[3]](#user-content-sources)</sup> Together, these three directions are
the [*tangent frame*](Glossary#user-content-frame).

The program that shows the map rebuilds the direction from that *frame*: red × *tangent* + green × bitangent + blue ×
*normal*, then scaled back to length 1.<sup>[[3]](#user-content-sources)</sup> So if that program works out a different
*frame* from the one the baker used, it reads the same pixel as a different direction. Blender *bakes* with green
pointing up, the way Unity expects it, so the green channel doesn't need flipping for
Unity.<sup>[[2]](#user-content-sources)[[4]](#user-content-sources)</sup>

The picture below shows what the map does, in Unity. On the left is our coarse test monkey with no *normal map*. In the
middle is the same mesh with the map *baked* from a detailed sculpt, and on the right is the sculpt itself. The map
makes the coarse mesh look like the sculpt, without changing the mesh.

![What the baked map does: the low-poly monkey alone looks faceted; with the map it looks like the sculpt it was baked
from.](images/what-a-normal-map-does.png)

## Where the *frame* comes from: the vertices, the triangles and the shader

The map stores only the tilts, so the program that shows it has to build the *frame* itself, from the mesh. It does
this in three steps, and at each step, two programs can differ:

1. **At the [vertices](Glossary#user-content-vertex).** [MikkTSpace](Glossary#user-content-mikktspace) works the
   *tangents* out from the mesh's positions, *normals*, UVs and *faces*. It takes quads as quads and handles the split
   itself: inside a quad, it splits along the shorter diagonal in the UV map.<sup>[[3]](#user-content-sources)</sup> So
   triangulating a mesh first changes its *tangents*, and each way of splitting the quads changes them differently.
2. **Across each triangle.** Between the vertices, the *frame* at each point is blended from the three corners of the
   triangle the point is in. So it depends on which diagonal each quad was split along, since that decides which
   triangle each point is in. MikkTSpace's header warns about this: "If the normal map sampler doesn't use the same
   triangulation of quads as your renderer then problems will occur".<sup>[[3]](#user-content-sources)</sup>
3. **In the shader** (the program that draws the surface). The bitangent can be worked out for each pixel, from the
   blended *normal* and *tangent*, or it can be worked out at the vertices and then blended across the triangle.
   MikkTSpace allows either, as long as the baker and the renderer do the same.<sup>[[3]](#user-content-sources)</sup>

The table shows how each program does these three steps, including Blender's own Cycles renderer, which the last
section of this page measures:

| | Blender's baker | Unity 2022.3, [Standard shader](https://docs.unity3d.com/2022.3/Documentation/Manual/shader-StandardShader.html) | Blender's Cycles renderer |
| --- | --- | --- | --- |
| *Tangents* at the vertices | MikkTSpace, quads kept<sup>[[5]](#user-content-sources)</sup> | MikkTSpace on the [FBX](Glossary#user-content-fbx)'s *faces*: Blender's, within 0.03° on our quad meshes<sup>[[1]](#user-content-sources)</sup> | MikkTSpace on triangles<sup>[[6]](#user-content-sources)</sup> |
| Quads split along | Blender's own triangles: the first and third corners, unless that split is degenerate<sup>[[7]](#user-content-sources)</sup> | the first and third corners, on every quad of our test meshes<sup>[[1]](#user-content-sources)</sup> | Blender's own triangles<sup>[[6]](#user-content-sources)</sup> |
| Bitangent | per pixel<sup>[[5]](#user-content-sources)</sup> | per vertex, blended<sup>[[8]](#user-content-sources)</sup> | per pixel<sup>[[6]](#user-content-sources)</sup> |

Unity and Blender's baker split quads the same way almost everywhere, but not quite. On the test monkey, Blender splits
4 of its 468 quads the other way, so the two agree on 464. On the subdivided monkey and the sphere they agree on every
quad.<sup>[[1]](#user-content-sources)</sup> This means keeping quads isn't quite exact either: on those 4 quads, the
error reaches 34° in places. And on both monkeys, triangulating once scored slightly better than keeping quads
(3.6 % against 4.2 %, and 0.18 % against 0.20 %, in the table below).

## What triangulating does to the *tangents*

Triangulating moves the *tangents* at the vertices. To measure by how much, we compared each triangulated mesh with the
same mesh as quads, per vertex (and UV), and counted the share of *tangents* more than 1° and more than 5° off. The
last two rows are a real avatar body from our earlier project:<sup>[[1]](#user-content-sources)</sup>

| Mesh | Split with | More than 1° off | More than 5° off |
| --- | --- | --- | --- |
| The monkey (468 quads) | **Shortest Diagonal** (the [**Triangulate** modifier](https://docs.blender.org/manual/en/5.1/modeling/modifiers/generate/triangulate.html)'s default) | 66 % | 19 % |
| | **Beauty** ([**Ctrl-T**](https://docs.blender.org/manual/en/5.1/modeling/meshes/editing/face/triangulate_faces.html), **Triangulate Faces**) | 66 % | 18 % |
| The monkey subdivided once (1,968 quads) | **Shortest Diagonal** | 25 % | 1.6 % |
| | **Beauty** | 25 % | 1.6 % |
| The UV sphere (96 quads) | any | 0 | 0 |
| A real avatar body (our earlier project) | **Beauty** | 3.2 % | 0.3 % |
| | **Fixed** | 11.1 % | 0.5 % |

The sphere's quads are symmetric, so their *tangents* come out the same however they are split; only the blending
across the triangles changes. The avatar figures are counted per [*face corner*](Glossary#user-content-face-corner),
over the 25,376 textured triangles of its body.

Blender's ways of splitting quads mostly agree, but not completely. **Shortest Diagonal** and **Beauty** pick the same
diagonal on 456 of the monkey's 468 quads (1,924 of 1,968 on the subdivided one). Those few differences were enough to
raise the monkey's mismatch from about 4 % to 7 % when the map was *baked* with one and exported with the other (see
the next table). None of Blender's splits, nor Unity's, follows MikkTSpace's internal split. On the monkey,
**Shortest Diagonal** and **Beauty** pick MikkTSpace's diagonal on about three quarters of the quads, and Blender's own
triangles (and Unity's) on about half.<sup>[[1]](#user-content-sources)</sup>

## Every *bake* and export combination, measured

Each row of this table is one way of *baking* a mesh and one way of exporting it: in the first three rows the two are
meant to match, and the last three are mismatches. For each, the table gives the share of the surface where Unity's
lighting is more than 5° off what the *bake* meant, with the share more than 1° off in brackets. The surface is counted
in [texels](Glossary#user-content-texel). Unity was set to **Normals: Import** and **Tangents: Calculate Mikktspace**,
its defaults:<sup>[[1]](#user-content-sources)</sup>

| *Baked* on | Exported as | Monkey | Monkey, subdivided | Sphere |
| --- | --- | --- | --- | --- |
| quads | quads | 4.2 % (22 %) | 0.20 % (1.9 %) | 0 (0) |
| triangles, **Shortest Diagonal** | the same triangles | 3.6 % (21 %) | 0.18 % (1.7 %) | 0 (0) |
| triangles, **Beauty** | **Triangulate Faces** | 3.8 % (20 %) | 0.16 % (1.7 %) | 0 (0) |
| quads | **Triangulate Faces** | 22.7 % (78 %) | 2.7 % (32 %) | 0 (14 %) |
| triangles, **Shortest Diagonal** | quads | 25.2 % (79 %) | 2.7 % (32 %) | 0 (14 %) |
| triangles, **Shortest Diagonal** | **Triangulate Faces** | 6.7 % (25 %) | 0.41 % (3.8 %) | 0 (6.6 %) |

On the sphere nothing reached 5° (worst 3.8°), but the mismatches still put 7 to 14 % of it more than 1° off. On the
flat grid, every split gives the same *frame*, so every combination should match there. Every one did, to within 0.4°,
which is the 8-bit floor: the rounding of the map's 8-bit pixels.<sup>[[1]](#user-content-sources)</sup>

The close-up below shows a mismatch on the monkey's brow and eye. On the left is the matched mesh, *baked* and exported
as quads, and in the middle is the mesh exported as triangles, with its creases. On the right is that mismatch's error
as a heat map, with Unity's triangles drawn in: the error changes from one triangle to the next, so the creases follow
the triangles.

![Close-up of the brow and eye: the mismatch's creases, and its heat map with Unity's triangles drawn
in.](images/close-up.png)

## Unity's import settings, measured

Here the mesh and the map stay the same in every row: the quad mesh, with its quad *bake*. Only Unity's
import settings change, so the table
shows what each setting does on its own. As before, it gives the share of the surface more than 5° off (in brackets,
more than 1° off):<sup>[[1]](#user-content-sources)</sup>

| **Normals** | **Tangents** | Monkey | Monkey, subdivided | Sphere |
| --- | --- | --- | --- | --- |
| **Import** | **Calculate Mikktspace** (default) | 4.2 % (22 %) | 0.20 % (1.9 %) | 0 (0) |
| **Import** | **Import** (FBX exported with **Tangent Space**) | 4.2 % (22 %) | 0.20 % (1.9 %) | 0 (0) |
| **Import** | **Calculate Legacy** | 8.0 % (36 %) | 0.67 % (7.0 %) | 0 (0) |
| **Import** | **Calculate Legacy with split tangents** | 6.1 % (30 %) | 0.25 % (4.5 %) | 0 (0) |
| **Calculate**, **Smoothing Angle** 60 (default) | **Calculate Mikktspace** | 56 % (92 %) | 12 % (47 %) | 3.2 % (69 %) |
| **Calculate**, **Smoothing Angle** 180 | **Calculate Mikktspace** | 50 % (92 %) | 9.8 % (46 %) | 3.2 % (69 %) |

**Tangents: Import** gave exactly the same result as **Calculate Mikktspace**, because Blender's exported *tangents* are
its own MikkTSpace *tangents*. Both **Calculate Legacy** options were worse on the two monkeys. With **Normals** on
**Calculate**, Unity works out its own *normals*. These differ from the ones the map was *baked* against, even with no
[*edges*](Glossary#user-content-edge) split, which is why those two rows are so far
off.<sup>[[1]](#user-content-sources)</sup>

The picture below shows four of these settings on the coarse monkey: lit along the top, and as heat maps along the
bottom, on the same scale as before.

![Unity's Tangents and Normals settings on the same mesh and map, lit and as heat maps.](images/unity-settings.png)

## Why a perfect match still isn't perfect in Unity

Even with the mesh matched and Unity's settings at their defaults, about 4 % of the coarse monkey was still more than
5° off. Apart from the few quads that Unity splits differently, two things in Unity's Standard shader keep it from
matching the *bake* exactly:

- **The bitangent.** Unity's Standard shader works the bitangent out at the vertices and blends it, while Blender's
  baker works it out per pixel.<sup>[[5]](#user-content-sources)[[8]](#user-content-sources)</sup> To see how much this
  matters, we read Unity's own mesh data with the bitangent worked out per pixel instead. That brought the matched
  monkey from 4.2 % to 0.45 % of the surface more than 5° off, and the subdivided monkey from 0.20 % to
  0.14 %.<sup>[[1]](#user-content-sources)</sup> The denser and smoother the mesh, the less it matters: on the sphere it
  made no difference.
- ***Normals* bent past the surface.** On PC, Unity's Standard shader rebuilds the blue channel from red and green,
  instead of reading it from the map. This means it can't show a *normal* tilted more than 90° from the
  surface.<sup>[[8]](#user-content-sources)</sup> A few texels of our *bakes* were like that: 0.30 % on the monkey, and
  0.14 % on the subdivided one. Unity shows them wrong whether the mesh matches or
  not.<sup>[[1]](#user-content-sources)</sup>

## Blender's own renderer, Cycles, isn't exact either

If you check a *bake* by rendering it in Blender, keep in mind that Blender's Cycles renderer doesn't reproduce a *bake*
exactly either. Measured the same way as Unity, it put 2.2 % of the monkey's surface more than 5° off with the quad
*bake*, and 1.6 % with a triangulated one. On the subdivided monkey, it was 0.03 % and
0.<sup>[[1]](#user-content-sources)</sup> Unlike the baker, which keeps quads, Cycles works out its own *tangents* on
triangles when it renders.<sup>[[5]](#user-content-sources)[[6]](#user-content-sources)</sup> So a Cycles render is a
good check, but not an exact one. We did not test Blender's EEVEE renderer.

The picture below puts the two programs side by side: the quad *bake* rendered in Cycles, the same mesh and map in
Unity, and Unity again with the mesh exported as triangles.

![The same bake in Blender (Cycles) and in Unity, and Unity with the mesh exported as
triangles.](images/blender-and-unity.png)

Next: [*Baking* *normal maps* for Unity](Baking-Normal-Maps-for-Unity) · [How we tested it](How-We-Tested-Normal-Maps)

## Sources

1. Our tests: [How we tested it](How-We-Tested-Normal-Maps).
2. Blender Manual: [Baking](https://docs.blender.org/manual/en/latest/render/cycles/baking.html), Normal and Space
   (Tangent is the default). The default swizzle (+X +Y +Z) is from Blender 5.3 itself.
3. Morten S. Mikkelsen, [MikkTSpace](https://github.com/mmikk/MikkTSpace): the header of `mikktspace.h`, and the quad
   split in `mikktspace.c` (the shorter diagonal in the UV map, positions only to break a tie).
4. Unity: [Manual, Normal map (2022.3)](https://docs.unity3d.com/2022.3/Documentation/Manual/StandardShaderMaterialParameterNormalMap.html),
   "Unity uses Y+ normal maps".
5. Blender 5.3 source: [`bake.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/render/intern/bake.cc)
   (`RE_bake_normal_world_to_tangent`: *tangent* and *normal* blended per pixel, bitangent = sign × cross(normal, tangent),
   then the exact inverse) and
   [`mesh_tangent.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/blenkernel/intern/mesh_tangent.cc)
   (quads handed to MikkTSpace as quads).
6. Blender 5.3 source, Cycles: [`scene/mesh.cpp`](https://github.com/blender/blender/blob/v5.3.0/intern/cycles/scene/mesh.cpp)
   (MikkTSpace on its own triangles),
   [`blender/mesh.cpp`](https://github.com/blender/blender/blob/v5.3.0/intern/cycles/blender/mesh.cpp) (those triangles
   are Blender's own, `corner_tris`) and
   [`kernel/svm/tex_coord.h`](https://github.com/blender/blender/blob/v5.3.0/intern/cycles/kernel/svm/tex_coord.h)
   (`svm_node_normal_map`).
7. Blender 5.3 source: [`mesh_tessellate.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/blenkernel/intern/mesh_tessellate.cc):
   a quad becomes triangles (1, 2, 3) and (1, 3, 4), or the other diagonal to "flip out of degenerate 0-2 state".
8. Unity 2022.3.22f1's built-in shader source: `CreateTangentToWorldPerVertex` and `UnpackScaleNormalRGorAG`
   (`UnityStandardUtils.cginc`), `PerPixelWorldNormal` (`UnityStandardCore.cginc`); platforms that define
   `UNITY_NO_DXT5nm` (`HLSLSupport.cginc`: "no DXT5NM support") read the blue channel instead.
