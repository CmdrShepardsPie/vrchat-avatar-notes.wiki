**A baked normal map lights exactly as baked only on the mesh it was baked on, split into the same triangles.** The map
doesn't store fixed directions. Each pixel is a tilt relative to the surface's *tangent frame* at that point, and
Blender and Unity each work that frame out from the mesh: its normals, its UVs and how its faces are split into
triangles. If the mesh you export isn't the mesh you baked on, Unity reads parts of the map tilted the wrong way, and
faint creases can appear along the triangle edges that Blender doesn't show.<sup>[[1]](#user-content-sources)[[2]](#user-content-sources)</sup>

![One sculpt and one low-poly monkey, six ways in Unity: the sculpt itself; the monkey baked and exported as quads;
the monkey triangulated before both; and three mismatches (baked on quads but exported as
triangles, baked on triangles but exported as quads, and two different triangulations), which show creases on the brow
and cheeks.](images/six-ways-lit.png)

**So bake on the mesh you export: either keep the quads in both, or triangulate once and use that mesh for both.**
Don't triangulate in only one of them. In Unity, leave the model's import settings at **Normals: Import** and
**Tangents: Calculate Mikktspace**, its defaults.<sup>[[1]](#user-content-sources)</sup>

## Why the triangles matter

Blender's baker and Unity both work out tangents with the same method, MikkTSpace, so on the same mesh they agree at the
vertices: within 0.03° on our quad test meshes.<sup>[[1]](#user-content-sources)[[3]](#user-content-sources)[[4]](#user-content-sources)</sup> Triangulating
changes the mesh: on our test monkey, splitting the quads moved the tangents at two thirds of its vertices by more than
1°.<sup>[[1]](#user-content-sources)</sup> Between the vertices, the frame is blended across each triangle, so even the diagonal a
quad is split along matters. MikkTSpace's author warns about exactly this: the program that reads a map has to split
quads the same way as the one that baked it.<sup>[[2]](#user-content-sources)</sup>

Keeping quads in both works because Unity splits them the way Blender's baker does: along the same diagonal on 464 of
the monkey's 468 quads, and on all 1,968 quads of a finer version.<sup>[[1]](#user-content-sources)</sup> The heat maps below show
where Unity's lighting differs from what the bake meant. With the same mesh in both, about 4 % of the monkey's surface
is more than 5° off. With quads in one and triangles in the other, 23 to 25 %; with two different ways of
triangulating, 7 %. The monkey is deliberately coarse: on a version with four times the faces, the same three cases
give 0.2 %, 2.7 % and 0.4 %.<sup>[[1]](#user-content-sources)</sup>

![The same five Unity cases as heat maps, light where Unity matches the bake and dark blue where it is 10° or more off,
plus the low-poly mesh with no normal map, to show how much the map has to correct. The quads-against-triangles
mismatches are blue all over, the two-triangulations case in patches, and the matched cases are mostly
light.](images/six-ways-heat.png)

## Avatars, shape keys and Unity's settings

- **Avatars are denser than the test monkey.** On a real avatar body we measured in an earlier project, triangulating
  moved the tangents at 3 to 11 % of its face corners by more than 1°, against two thirds on the monkey, so the effect
  there is probably nearer the finer monkey's numbers. We did not measure an avatar's lighting.<sup>[[1]](#user-content-sources)</sup>
- **Blender's baker** works out MikkTSpace tangents on the mesh as it is (quads kept, n-gons split into triangles),
  for the active UV map, and blends them across Blender's own triangles.<sup>[[1]](#user-content-sources)[[3]](#user-content-sources)</sup>
- **Unity**, with Tangents on **Calculate Mikktspace**, gets the same tangents from the FBX file: within 0.03° at every
  vertex of our quad meshes, and at all but one of the 555 vertices of the triangulated monkey. On the avatar body, they
  were within 1° on 99.92 % of the face corners.<sup>[[1]](#user-content-sources)</sup>
- **Avatars with shape keys:** don't triangulate with a **Triangulate** modifier at export. The FBX exporter's
  **Apply Modifiers** then drops the shape keys; in our test, Unity received no blend
  shapes.<sup>[[1]](#user-content-sources)[[5]](#user-content-sources)</sup> **Ctrl-T** in Edit Mode, or the exporter's **Triangulate Faces**
  option, kept them.<sup>[[1]](#user-content-sources)</sup> Triangulate Faces splits quads with the **Beauty** method, while the
  Triangulate modifier defaults to **Shortest Diagonal**, so if you bake on a triangulated copy, triangulate it the same
  way.<sup>[[1]](#user-content-sources)[[5]](#user-content-sources)</sup>
- **Unity's other settings:** **Tangents: Import** (with Blender's **Tangent Space** export option) gave exactly the
  same result as Calculate Mikktspace. **Calculate Legacy** was worse: 8 % of the monkey's surface more than 5° off,
  against 4 %. **Normals: Calculate** was much worse, 50 to 56 %, because the map was baked against Blender's
  normals.<sup>[[1]](#user-content-sources)</sup>
- **Some difference remains even when matched.** Unity's Standard shader works out the bitangent (the frame's third
  axis) at the vertices and blends it; Blender's baker works it out for each pixel.<sup>[[3]](#user-content-sources)[[6]](#user-content-sources)</sup>
  That accounts for most of the 4 % on the coarse monkey, and shrinks on denser meshes.<sup>[[1]](#user-content-sources)</sup>
- **Not tested:** other shaders (Poiyomi, lilToon), other bakers, compressed normal maps, mirrored UVs, n-gons, custom
  normals, Android and Quest, Unity 6.

Next: [Normal-map tangents in detail](Normal-Map-Tangents-in-Detail) ·
[Baking normal maps for Unity](Baking-Normal-Maps-for-Unity) · [How we tested it](How-We-Tested-Normal-Maps)

## Sources

1. Our tests in Blender 5.3 and Unity 2022.3.22f1: [How we tested it](How-We-Tested-Normal-Maps).
2. Morten S. Mikkelsen, [MikkTSpace](https://github.com/mmikk/MikkTSpace), the header of `mikktspace.h`: "beware of quad
   triangulations".
3. Blender 5.3 source: the baker,
   [`bake.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/render/intern/bake.cc)
   (`RE_bake_normal_world_to_tangent`), and its tangents,
   [`mesh_tangent.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/blenkernel/intern/mesh_tangent.cc),
   which hands quads to MikkTSpace as quads.
4. Unity Scripting API (2022.3):
   [ModelImporterTangents.CalculateMikk](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/ModelImporterTangents.CalculateMikk.html),
   "Morten Mikkelsen's tangent space algorithm".
5. Blender 5.3's FBX exporter (`io_scene_fbx`): the **Apply Modifiers** tooltip ("prevents exporting shape keys"), and
   **Triangulate Faces**, which calls `bmesh.ops.triangulate` with its default method (Beauty).
6. Unity 2022.3.22f1's built-in shader source: `CreateTangentToWorldPerVertex` in `UnityStandardUtils.cginc`.
