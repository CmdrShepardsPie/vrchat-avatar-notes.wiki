**The rule: [*bake*](Glossary#user-content-bake) on the exact model you export, and leave the model's
[import settings](https://docs.unity3d.com/2022.3/Documentation/Manual/FBXImporter-Model.html) in Unity at their
defaults.** Same object, same [UVs](Glossary#user-content-uv), same
[triangles](Glossary#user-content-quad-triangle-and-triangulating): keep the quads in both, or split into triangles once
and use that copy for both.<sup>[[1]](#user-content-sources)</sup> *Baking* is how Blender makes a
[*normal map*](Glossary#user-content-normal-map), the image that adds small bumps and detail to the surface. The steps
below walk you through it. For why it matters, see
[*Normal maps* that light differently in Unity](Normal-Maps-and-Tangents).

## First, choose: keep the quads, or triangulate once

- **Keep the quads** (four-sided [*faces*](Glossary#user-content-face)). This is simplest, and your
  [mesh](Glossary#user-content-mesh) stays easy to edit.
- **Triangulate once**, if your workflow needs triangles. You split the mesh into triangles before *baking*, and export
  that same mesh.

## In Blender: *bake* the map and export it

### If you keep the quads

1. In **Render Properties**, set the **Render Engine** to
   [**Cycles**](https://docs.blender.org/manual/en/5.1/render/cycles/baking.html), which Blender *bakes* with. Its
   manual explains each setting below.
2. Give the map somewhere to go. In your model's *material*, add an **Image Texture** node, click **New** to make an
   image (for example 2048 × 2048), and keep that node selected. Blender *bakes* into the selected image
   node.<sup>[[2]](#user-content-sources)</sup>
3. If you *bake* from a sculpt (a detailed copy of the model), select the sculpt first, then Shift-click your model so
   it is the active one.<sup>[[2]](#user-content-sources)</sup>
4. In **Render Properties**, open the **Bake** panel. Set **Bake Type** to **Normal** and **Space** to **Tangent**,
   tick **Selected to Active** if you *bake* from a sculpt, and click **Bake**.<sup>[[2]](#user-content-sources)</sup>
5. Save the image: in the Image Editor, choose **Image → Save As**.
6. Export your mesh as an [FBX file](Glossary#user-content-fbx) with Blender's
   [FBX exporter](https://docs.blender.org/manual/en/5.1/addons/import_export/scene_fbx.html). Leave its
   **Triangulate Faces** option off, and don't use a
   [**Triangulate** modifier](https://docs.blender.org/manual/en/5.1/modeling/modifiers/generate/triangulate.html).

### If you triangulate once

1. Triangulate the mesh itself before *baking*: in **Edit Mode**, select everything and press
   [**Ctrl-T**](https://docs.blender.org/manual/en/5.1/modeling/meshes/editing/face/triangulate_faces.html)
   (**Triangulate Faces**). In our test this kept the mesh's [*shape key*](Glossary#user-content-shape) (a saved change,
   like a smile or a blink), and Unity received it.<sup>[[1]](#user-content-sources)</sup>
2. *Bake* the map as in steps 1 to 5 above.
3. Export that same mesh as an FBX file.

## In Blender: what breaks the match

- **A Triangulate modifier at export on a mesh with *shape keys*.** The exporter's **Apply Modifiers** option (on by
  default) drops *shape keys*. Its own tooltip says so, and in our test Unity received no
  *blend shapes*.<sup>[[1]](#user-content-sources)[[3]](#user-content-sources)</sup>
- **Two different triangulations.** **Triangulate Faces** on export splits quads with the **Beauty** method, but the
  **Triangulate** modifier defaults to
  **Shortest Diagonal**.<sup>[[1]](#user-content-sources)[[3]](#user-content-sources)[[4]](#user-content-sources)</sup>
  In our test, *baking* on the modifier's triangles and exporting with **Triangulate Faces** made things worse. Nearly
  twice as much of the surface was more than 5° off (numbers below).<sup>[[1]](#user-content-sources)</sup>
- **Changing the mesh or its UVs after *baking*.** The map was made for the old [*frames*](Glossary#user-content-frame)
  (the directions it is read against): *re-bake*.

## In Unity: check the import settings

1. In Unity's Project window, click your FBX file. Its import settings appear in the
   [Inspector](https://docs.unity3d.com/2022.3/Documentation/Manual/UsingTheInspector.html). Open the **Model**
   tab.<sup>[[5]](#user-content-sources)</sup>
2. Check that **Normals** is on **Import** (the default). With **Calculate**, Unity works out its own
   [*normals*](Glossary#user-content-normal), but the map was *baked* against Blender's. On our test model, half the
   surface then ended up more than 5° off.<sup>[[1]](#user-content-sources)</sup>
3. Check that **Tangents** is on **Calculate Mikktspace** (the default for a new import). **Import** gave exactly the
   same result for a file exported with Blender's **Tangent Space** option; **Calculate Legacy** was
   worse.<sup>[[1]](#user-content-sources)</sup>
4. If you changed either setting, click **Apply**.
5. Click your *normal map* image. Set its **Texture Type** to **Normal map**, then click **Apply**.
6. Leave the map's green channel as Blender made it. Blender *bakes* with green pointing up ("OpenGL"), which is what
   Unity expects.<sup>[[2]](#user-content-sources)[[6]](#user-content-sources)</sup> A tool set to DirectX would write
   it with green flipped. Read that way, about two thirds of our test model's surface came out more than 5° off (numbers
   below).<sup>[[1]](#user-content-sources)</sup>

## Checking the result in Unity

1. Light the model from the side in Unity.
2. Compare it with the same model in Blender.
3. Look for creases and soft stripes that change from one triangle to the next. In our tests, that is how a mismatch
   showed, and Blender didn't show them.<sup>[[1]](#user-content-sources)</sup>

![Close-up of the brow and eye. With the same mesh in both, the shading is smooth. With the mesh exported as
triangles, creases appear, and the heat map shows the error changing from triangle to triangle, with Unity's triangles
drawn in.](images/close-up.png)

## The numbers behind these steps

- **Two different triangulations:** on our test monkey, *baking* with the **Triangulate** modifier's default and
  exporting with **Triangulate Faces** put 7 % of the surface more than 5° off, against 4 % with one triangulation for
  both.<sup>[[1]](#user-content-sources)</sup>
- **Green channel flipped:** read with its green channel flipped, our test monkey's map came out more than 5° off on
  68 % of the surface (computed with Blender's own *frames*).<sup>[[1]](#user-content-sources)</sup>

Every *bake*, export and import setting we tried is in
[*Normal-map* *tangents* in detail](Normal-Map-Tangents-in-Detail).

Back: [*Normal maps* and *tangents*](Normal-Maps-and-Tangents) · [In detail](Normal-Map-Tangents-in-Detail) ·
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
