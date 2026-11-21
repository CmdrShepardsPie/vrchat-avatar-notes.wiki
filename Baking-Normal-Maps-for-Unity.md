**Bake on the exact mesh you export, and leave Unity's import settings at their defaults.** That means the same
object, the same UVs and the same triangles: either quads in both, or one triangulation used for
both.<sup>[[1]](#user-content-sources)</sup>

## Baking in Blender

**Keeping quads** (simplest, and your mesh stays easy to edit):

1. Bake the normal map onto your mesh as it is: **Bake Type: Normal**, **Space: Tangent**, and **Selected to Active**
   if you bake from a sculpt.<sup>[[2]](#user-content-sources)</sup>
2. Export the FBX with **Triangulate Faces** off, and without a Triangulate modifier.

**Triangulating once** (if your workflow needs triangles):

1. Triangulate the mesh itself before baking: in Edit Mode, select everything and press **Ctrl-T** (Triangulate
   Faces). In our test this kept the mesh's shape key, and Unity received it.<sup>[[1]](#user-content-sources)</sup>
2. Bake, then export that same mesh.

**Avoid:**

- **A Triangulate modifier at export on a mesh with shape keys.** The exporter's **Apply Modifiers** option (on by
  default) drops shape keys: its own tooltip says so, and in our test Unity received no blend
  shapes.<sup>[[1]](#user-content-sources)[[3]](#user-content-sources)</sup>
- **Two different triangulations.** **Triangulate Faces** on export splits quads with the **Beauty** method; the
  Triangulate modifier defaults to **Shortest Diagonal**.<sup>[[1]](#user-content-sources)[[3]](#user-content-sources)[[4]](#user-content-sources)</sup> On
  our test monkey, baking with the modifier's default and exporting with Triangulate Faces put 7 % of the surface more
  than 5° off, against 4 % with one triangulation for both.<sup>[[1]](#user-content-sources)</sup>
- **Changing the mesh or its UVs after baking.** The map was made for the old frames: re-bake.

## Import settings in Unity

Select the FBX and open the **Model** tab of its import settings:<sup>[[5]](#user-content-sources)</sup>

- **Normals: Import** (the default). With **Calculate**, Unity works out its own normals, but the map was baked against
  Blender's: on our test monkey, half the surface ended up more than 5° off.<sup>[[1]](#user-content-sources)</sup>
- **Tangents: Calculate Mikktspace** (the default for a new import). **Import** gave exactly the same result for a file
  exported with Blender's **Tangent Space** option; **Calculate Legacy** was worse.<sup>[[1]](#user-content-sources)</sup>

Select the normal map and set its **Texture Type** to **Normal map**. Blender bakes with green pointing up ("OpenGL"),
which is what Unity expects.<sup>[[2]](#user-content-sources)[[6]](#user-content-sources)</sup> Read with its green channel flipped, as a tool set
to DirectX would write it, our test monkey's map came out more than 5° off on 68 % of the surface (computed with
Blender's own frames).<sup>[[1]](#user-content-sources)</sup>

## Checking the result

Light the model from the side in Unity and compare it with Blender. In our tests a mismatch showed as creases and soft
stripes that change from one triangle to the next, which Blender didn't show.<sup>[[1]](#user-content-sources)</sup>

![Close-up of the brow and eye. With the same mesh in both, the shading is smooth. With the mesh exported as
triangles, creases appear, and the heat map shows the error changing from triangle to triangle, with Unity's triangles
drawn in.](images/close-up.png)

Back: [Normal maps and tangents](Normal-Maps-and-Tangents) · [In detail](Normal-Map-Tangents-in-Detail) ·
[How we tested it](How-We-Tested-Normal-Maps)

## Sources

1. Our tests in Blender 5.3 and Unity 2022.3.22f1: [How we tested it](How-We-Tested-Normal-Maps).
2. Blender Manual: [Baking](https://docs.blender.org/manual/en/latest/render/cycles/baking.html) (Normal, Space,
   Selected to Active). The default swizzle (+X +Y +Z, green up) is from Blender 5.3 itself.
3. Blender 5.3's FBX exporter (`io_scene_fbx`): the **Apply Modifiers** tooltip ("prevents exporting shape keys"), and
   **Triangulate Faces**, which calls `bmesh.ops.triangulate` with its default method (Beauty).
4. Blender Manual: [Triangulate modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/triangulate.html)
   (Quad Method). The defaults (Shortest Diagonal for the modifier, Beauty for Ctrl-T) are from Blender 5.3 itself.
5. Unity: [Manual, Model tab (2022.3)](https://docs.unity3d.com/2022.3/Documentation/Manual/FBXImporter-Model.html),
   Normals and Tangents. The manual calls the MikkTSpace option "Calculate Tangent Space"; Unity 2022.3's own menu
   says **Calculate Mikktspace**.
6. Unity: [Manual, Normal map (2022.3)](https://docs.unity3d.com/2022.3/Documentation/Manual/StandardShaderMaterialParameterNormalMap.html):
   "Unity uses Y+ normal maps, sometimes known as OpenGL format".
