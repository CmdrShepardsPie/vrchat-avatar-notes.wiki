**Technical page.** For the fix, see [*Normal maps* that light differently in Unity](Normal-Maps-and-Tangents).

**Three things decide how a [*normal map*](Glossary#user-content-normal-map) lights each point: the
[*tangents*](Glossary#user-content-tangent) at the corners of its
[triangle](Glossary#user-content-quad-triangle-and-triangulating), which triangle the point is in, and how the shader
blends between those corners.** On the same [mesh](Glossary#user-content-mesh),
[Blender's baker](https://docs.blender.org/manual/en/5.1/render/cycles/baking.html) and Unity agree on the first two,
apart from a few quads. The third differs slightly, and matters mostly on coarse (low-detail)
meshes.<sup>[[1]](#user-content-sources)</sup> Our test meshes are a coarse monkey head, the same monkey with four times
the [*faces*](Glossary#user-content-face), a sphere and a flat grid. [How we tested it](How-We-Tested-Normal-Maps)
describes them.

## What a *normal map* stores

When Blender [*bakes*](Glossary#user-content-bake) a *normal map*, its **Space** setting is **Tangent** by
default.<sup>[[2]](#user-content-sources)</sup> In such a map, each pixel stores a direction relative to the surface.
Red and green tilt the [*normal*](Glossary#user-content-normal) (the direction each bit of the surface faces) along two
directions in the surface: the ***tangent*** and the **bitangent**, which follow the [UV map](Glossary#user-content-uv).
Blue is how much of it stays along the surface's own
***normal***.<sup>[[2]](#user-content-sources)[[3]](#user-content-sources)</sup> Together, these three directions are
the [*tangent frame*](Glossary#user-content-frame). The program that shows the map rebuilds the direction from that
*frame*: red × *tangent* + green × bitangent + blue × *normal*, then scaled back to length
1.<sup>[[3]](#user-content-sources)</sup> Blender *bakes* with green pointing up, the way Unity expects
it.<sup>[[2]](#user-content-sources)[[4]](#user-content-sources)</sup>

![What the baked map does: the low-poly monkey alone looks faceted; with the map it looks like the sculpt it was baked
from.](images/what-a-normal-map-does.png)

## Where the *frame* comes from: the vertices, the triangles and the shader

1. **At the [vertices](Glossary#user-content-vertex).** [MikkTSpace](Glossary#user-content-mikktspace), the standard
   method, works the *tangents* out from the mesh's positions, *normals*, UVs and *faces*. It takes quads as quads.
   Inside a quad, it splits along the shorter diagonal in the UV map.<sup>[[3]](#user-content-sources)</sup> So
   triangulating a mesh first changes its *tangents*, and how you split the quads changes them differently.
2. **Across each triangle.** Between the vertices, the *frame* is blended from the triangle's three corners. So it
   depends on which diagonal each quad was split along. From MikkTSpace's header: "If the normal map sampler doesn't use
   the same triangulation of quads as your renderer then problems will occur".<sup>[[3]](#user-content-sources)</sup>
3. **In the shader** (the program that draws the surface). The bitangent can be worked out for each pixel from the
   blended *normal* and *tangent*. Or it can be worked out at the vertices and blended. MikkTSpace allows either, as
   long as the baker and the renderer do the same.<sup>[[3]](#user-content-sources)</sup>

How each program does these three steps:

| | Blender's baker | Unity 2022.3, [Standard shader](https://docs.unity3d.com/2022.3/Documentation/Manual/shader-StandardShader.html) | Blender's Cycles renderer |
| --- | --- | --- | --- |
| *Tangents* at the vertices | MikkTSpace, quads kept<sup>[[5]](#user-content-sources)</sup> | MikkTSpace on the [FBX](Glossary#user-content-fbx)'s *faces*: Blender's, within 0.03° on our quad meshes<sup>[[1]](#user-content-sources)</sup> | MikkTSpace on triangles<sup>[[6]](#user-content-sources)</sup> |
| Quads split along | Blender's own triangles: the first and third corners, unless that split is degenerate<sup>[[7]](#user-content-sources)</sup> | the first and third corners, on every quad of our test meshes<sup>[[1]](#user-content-sources)</sup> | Blender's own triangles<sup>[[6]](#user-content-sources)</sup> |
| Bitangent | per pixel<sup>[[5]](#user-content-sources)</sup> | per vertex, blended<sup>[[8]](#user-content-sources)</sup> | per pixel<sup>[[6]](#user-content-sources)</sup> |

On the test monkey, Blender splits 4 of its 468 quads the other way, so Unity and Blender's baker agree on 464. On the
subdivided monkey and the sphere they agree on every quad.<sup>[[1]](#user-content-sources)</sup> So keeping quads isn't
quite exact either. On those 4 quads the error reaches 34° in places. And on both monkeys, triangulating once scored
slightly better than keeping quads (3.6 % against 4.2 %, and 0.18 % against 0.20 %, in the table below).

## What triangulating does to the *tangents*

Triangulating moves the *tangents* at the vertices. The table compares each triangulated mesh with the quad mesh, per
vertex (and UV):<sup>[[1]](#user-content-sources)</sup>

| Mesh | Split with | More than 1° off | More than 5° off |
| --- | --- | --- | --- |
| The monkey (468 quads) | **Shortest Diagonal** (the [**Triangulate** modifier](https://docs.blender.org/manual/en/5.1/modeling/modifiers/generate/triangulate.html)'s default) | 66 % | 19 % |
| | **Beauty** ([**Ctrl-T**](https://docs.blender.org/manual/en/5.1/modeling/meshes/editing/face/triangulate_faces.html), **Triangulate Faces**) | 66 % | 18 % |
| The monkey subdivided once (1,968 quads) | **Shortest Diagonal** | 25 % | 1.6 % |
| | **Beauty** | 25 % | 1.6 % |
| The UV sphere (96 quads) | any | 0 | 0 |
| A real avatar body (our earlier project) | **Beauty** | 3.2 % | 0.3 % |
| | **Fixed** | 11.1 % | 0.5 % |

The sphere's quads are symmetric, so their *tangents* come out the same however they are split; only the blending across
the triangles changes. The avatar figures are per [*face corner*](Glossary#user-content-face-corner) (a *face*'s corner
at one vertex), over the 25,376 textured triangles of its body.

Blender's ways of splitting quads mostly agree, but not completely. **Shortest Diagonal** and **Beauty** pick the same
diagonal on 456 of the monkey's 468 quads (1,924 of 1,968 on the subdivided one). Those few differences were enough to
raise the monkey's mismatch from about 4 % to 7 % (below). None of them follows MikkTSpace's internal split. On the
monkey, **Shortest Diagonal** and **Beauty** pick its diagonal on about three quarters of the quads, and Blender's own
triangles (and Unity's) on about half.<sup>[[1]](#user-content-sources)</sup>

## Every *bake* and export combination, measured

The table gives the share of the surface where Unity's lighting is more than 5° off what the *bake* meant. In brackets
is the share more than 1° off. The surface is counted in [texels](Glossary#user-content-texel), the map's pixels as they
land on the mesh. Unity was set to **Normals: Import** and
**Tangents: Calculate Mikktspace**:<sup>[[1]](#user-content-sources)</sup>

| *Baked* on | Exported as | Monkey | Monkey, subdivided | Sphere |
| --- | --- | --- | --- | --- |
| quads | quads | 4.2 % (22 %) | 0.20 % (1.9 %) | 0 (0) |
| triangles, **Shortest Diagonal** | the same triangles | 3.6 % (21 %) | 0.18 % (1.7 %) | 0 (0) |
| triangles, **Beauty** | **Triangulate Faces** | 3.8 % (20 %) | 0.16 % (1.7 %) | 0 (0) |
| quads | **Triangulate Faces** | 22.7 % (78 %) | 2.7 % (32 %) | 0 (14 %) |
| triangles, **Shortest Diagonal** | quads | 25.2 % (79 %) | 2.7 % (32 %) | 0 (14 %) |
| triangles, **Shortest Diagonal** | **Triangulate Faces** | 6.7 % (25 %) | 0.41 % (3.8 %) | 0 (6.6 %) |

On the sphere nothing reached 5° (worst 3.8°), but the mismatches still put 7 to 14 % of it more than 1° off. On the
flat grid, every split gives the same *frame*. There, every combination matched to within 0.4°, the 8-bit floor (the
rounding of the map's 8-bit pixels).<sup>[[1]](#user-content-sources)</sup>

![Close-up of the brow and eye: the mismatch's creases, and its heat map with Unity's triangles drawn
in.](images/close-up.png)

## Unity's import settings, measured

Every row uses the same quad mesh and quad *bake*; only Unity's
[import settings](https://docs.unity3d.com/2022.3/Documentation/Manual/FBXImporter-Model.html) change. The table gives
the share of the surface more than 5° off (in brackets, more than 1° off):<sup>[[1]](#user-content-sources)</sup>

| **Normals** | **Tangents** | Monkey | Monkey, subdivided | Sphere |
| --- | --- | --- | --- | --- |
| **Import** | **Calculate Mikktspace** (default) | 4.2 % (22 %) | 0.20 % (1.9 %) | 0 (0) |
| **Import** | **Import** (FBX exported with **Tangent Space**) | 4.2 % (22 %) | 0.20 % (1.9 %) | 0 (0) |
| **Import** | **Calculate Legacy** | 8.0 % (36 %) | 0.67 % (7.0 %) | 0 (0) |
| **Import** | **Calculate Legacy with split tangents** | 6.1 % (30 %) | 0.25 % (4.5 %) | 0 (0) |
| **Calculate**, **Smoothing Angle** 60 (default) | **Calculate Mikktspace** | 56 % (92 %) | 12 % (47 %) | 3.2 % (69 %) |
| **Calculate**, **Smoothing Angle** 180 | **Calculate Mikktspace** | 50 % (92 %) | 9.8 % (46 %) | 3.2 % (69 %) |

**Tangents: Import** gave exactly the same result as **Calculate Mikktspace**: Blender's exported *tangents* are its own
MikkTSpace *tangents*. With **Normals** on **Calculate**, Unity works out its own *normals*. These differ from the ones
the map was *baked* against, even with no [*edges*](Glossary#user-content-edge)
split.<sup>[[1]](#user-content-sources)</sup>

![Unity's Tangents and Normals settings on the same mesh and map, lit and as heat maps.](images/unity-settings.png)

## Why a perfect match still isn't perfect in Unity

- **The bitangent.** Unity's Standard shader works the bitangent out at the vertices and blends it. Blender's baker
  works it out per pixel.<sup>[[5]](#user-content-sources)[[8]](#user-content-sources)</sup> Reading Unity's own mesh
  data per pixel instead brought the matched monkey from 4.2 % to 0.45 % of the surface more than 5° off. It brought the
  subdivided monkey from 0.20 % to 0.14 %.<sup>[[1]](#user-content-sources)</sup> The denser and smoother the mesh, the
  less it matters: on the sphere it made no difference.
- ***Normals* bent past the surface.** On PC, Unity's Standard shader rebuilds the blue channel from red and green. So
  it can't show a *normal* tilted more than 90° from the surface.<sup>[[8]](#user-content-sources)</sup> A few texels of
  our *bakes* were like that: 0.30 % on the monkey, 0.14 % on the subdivided one. Unity shows them wrong whether the
  mesh matches or not.<sup>[[1]](#user-content-sources)</sup>

## Blender's own renderer, Cycles, isn't exact either

Blender's Cycles renderer doesn't reproduce a *bake* exactly either. On the monkey, 2.2 % of the surface was more than
5° off with the quad *bake*, and 1.6 % with a triangulated one. On the subdivided monkey, it was 0.03 % and
0.<sup>[[1]](#user-content-sources)</sup> Cycles works out its own *tangents* on triangles when it renders, while the
baker keeps quads.<sup>[[5]](#user-content-sources)[[6]](#user-content-sources)</sup> A Cycles render is a good check,
but not an exact one. We did not test Blender's EEVEE renderer.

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
