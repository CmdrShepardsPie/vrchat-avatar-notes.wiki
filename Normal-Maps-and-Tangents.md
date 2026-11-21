**A [*normal map*](Glossary#user-content-normal-map) made in Blender can look slightly different in Unity: faint creases
or soft stripes along the lines between [triangles](Glossary#user-content-quad-triangle-and-triangulating).** A
*normal map* is an image that adds small bumps and detail to a model's surface. These creases and stripes can appear
when the model you export to Unity isn't exactly the model you [*baked*](Glossary#user-content-bake) the map on, for
example when only one of them was split into
triangles.<sup>[[1]](#user-content-sources)[[2]](#user-content-sources)</sup>

![One sculpt and one low-poly monkey, six ways in Unity: the sculpt itself; the monkey baked and exported as quads;
the monkey triangulated before both; and three mismatches (baked on quads but exported as
triangles, baked on triangles but exported as quads, and two different triangulations), which show creases on the brow
and cheeks.](images/six-ways-lit.png)

To show the effect, we took a detailed sculpt of a monkey head, *baked* its detail into *normal maps* for a much simpler
version of the same model, and looked at the results in Unity. The first panel is the sculpt itself, which the maps
were *baked* from. The other two panels in the top row are matched, because the simple model was the same for *baking*
and for export: one kept its quads both times, and the other
was split into triangles before both. The bottom row shows three mismatches, where the model was *baked* one way and
exported another, and these have faint creases on the brow and cheeks.<sup>[[1]](#user-content-sources)</sup>

## What to do

The fix is to make sure Unity gets exactly the model the map was *baked* on, and then to leave Unity's
[import settings](https://docs.unity3d.com/2022.3/Documentation/Manual/FBXImporter-Model.html) at their defaults.

1. *Bake* the map on the exact model you export.
2. Either keep the model's four-sided [*faces*](Glossary#user-content-face) (quads) for both *baking* and exporting, or
   split them into triangles once and use that same model for both. Keeping the quads is simpler. Whichever you
   choose, don't split them in only one of the two.<sup>[[1]](#user-content-sources)</sup>
3. If you chose triangles, split the model before *baking*, so that the map is *baked* on the same triangles you
   export. To split it, go into **Edit Mode**, select everything and press
   [**Ctrl-T**](https://docs.blender.org/manual/en/5.1/modeling/meshes/editing/face/triangulate_faces.html). If your
   model has [*shape keys*](Glossary#user-content-shape), don't use a
   [**Triangulate** modifier](https://docs.blender.org/manual/en/5.1/modeling/modifiers/generate/triangulate.html)
   instead. When Blender exports the [FBX file](Glossary#user-content-fbx), its
   [exporter](https://docs.blender.org/manual/en/5.1/addons/import_export/scene_fbx.html)'s **Apply Modifiers** option,
   which is on by default, drops the *shape keys*, so your model would reach Unity without
   them.<sup>[[1]](#user-content-sources)[[3]](#user-content-sources)</sup>
4. In Unity's Project window, click your FBX file and open the **Model** tab of its import settings. Leave **Normals**
   on **Import** and **Tangents** on **Calculate Mikktspace**, which are the defaults. If you changed either, set it
   back and click **Apply**.<sup>[[1]](#user-content-sources)</sup>

The [step-by-step checklist](Baking-Normal-Maps-for-Unity) walks through every click in Blender and Unity, and shows how
to check the result.

## Why it happens

A *normal map* doesn't store fixed directions. Instead, each pixel says which way, and how far, to tilt the surface at
that point. The tilt is measured against three directions at that point, called its
[*tangent frame*](Glossary#user-content-frame). One of them is the surface's [*normal*](Glossary#user-content-normal),
and the other two run along the surface.

Blender and Unity each work that *frame* out from the [mesh](Glossary#user-content-mesh), using its *normals*, its
[UVs](Glossary#user-content-uv) and how its *faces* are split into triangles. This means a *normal map* lights exactly
as it was *baked* only on the mesh it was *baked* on, split into the same triangles. If you export a different mesh,
Unity works out a different *frame* in places, and so reads parts of the map as tilted the wrong way. Faint creases can
then appear along the triangle [*edges*](Glossary#user-content-edge), which Blender doesn't
show.<sup>[[1]](#user-content-sources)[[2]](#user-content-sources)</sup>

Of the two directions along the surface, the one that follows the image's left-to-right axis is called the
[*tangent*](Glossary#user-content-tangent). Blender's
[baker](https://docs.blender.org/manual/en/5.1/render/cycles/baking.html) and Unity both work out the *tangents* with
the same standard method, [MikkTSpace](Glossary#user-content-mikktspace), so on the same mesh they agree almost
exactly.<sup>[[1]](#user-content-sources)[[4]](#user-content-sources)[[5]](#user-content-sources)</sup>

Splitting quads into triangles changes the mesh, though, and with it the *tangents*. On our test model, it moved them
by more than a degree at about two thirds of its
[vertices](Glossary#user-content-vertex).<sup>[[1]](#user-content-sources)</sup> Even the diagonal each quad is split
along matters, because between the vertices the *frame* is blended across each triangle from its three corners. Split a
quad along its other diagonal, and the points inside it are blended from different corners. MikkTSpace's author warns
about exactly this.<sup>[[2]](#user-content-sources)</sup>

To see how big the effect is, we measured how far Unity's lighting was from what the *bake* meant, point by point. Our
test monkey is deliberately simple, so the effect is easy to see. When the map was *baked* on the same mesh that was
exported, only a small part of its surface was lit more than 5° off: about 1 point in 25. With quads in one and
triangles in the other, about 1 in 4 was, and with two different ways of splitting, about 1 in
15.<sup>[[1]](#user-content-sources)</sup>

A real avatar has many more *faces*, so the effect there is probably smaller. To see how the number of *faces* changes
it, we also tested a version of the monkey with four times the *faces*. All three numbers were much smaller, but a
mismatch still left about 1 point in 40 off, against 1 in 500 when matched. We did not measure an avatar's lighting,
though.<sup>[[1]](#user-content-sources)</sup>

## Technical detail: how the triangles change the lighting, in numbers

This section gives the exact numbers behind the explanation above. Blender's baker and Unity both work out *tangents*
with MikkTSpace, and on the same mesh they agree at the vertices: within 0.03° on our quad test
meshes.<sup>[[1]](#user-content-sources)[[4]](#user-content-sources)[[5]](#user-content-sources)</sup> Triangulating
changes the mesh. On our test monkey, splitting the quads moved the *tangents* at two thirds of its vertices by more
than 1°.<sup>[[1]](#user-content-sources)</sup> Between the vertices, the *frame* is blended across each triangle, so
even the diagonal a quad is split along matters. MikkTSpace's author warns about exactly this: the program that reads a
map has to split quads the same way as the one that *baked* it.<sup>[[2]](#user-content-sources)</sup>

Keeping quads in both works because Unity splits them into triangles the way Blender's baker does. It picks the same
diagonal on 464 of the monkey's 468 quads, and on all 1,968 quads of a finer
version.<sup>[[1]](#user-content-sources)</sup>

The heat maps below show where Unity's lighting differs from what the *bake* meant. With the same mesh in both, about
4 % of the monkey's surface is more than 5° off. With quads in one and triangles in the other, it is 23 to 25 %. With
two different ways of triangulating, it is 7 %. The monkey is deliberately coarse: on a version with four times the
*faces*, the same three cases give 0.2 %, 2.7 % and 0.4 %.<sup>[[1]](#user-content-sources)</sup>

In each heat map, light means Unity matches the *bake*, and the darker the blue, the further it's off, with the darkest
blue at 10° or more. The first panel is the simple mesh with no *normal map* at all, which shows how much the map has
to correct. The other five are the cases from the first picture.

![The same five Unity cases as heat maps, light where Unity matches the bake and dark blue where it is 10° or more off,
plus the low-poly mesh with no normal map, to show how much the map has to correct. The quads-against-triangles
mismatches are blue all over, the two-triangulations case in patches, and the matched cases are mostly
light.](images/six-ways-heat.png)

## Technical detail: avatars, *shape keys* and Unity's other settings

These notes cover how the results carry over to real avatars, how each program works out the *tangents*, triangulating
a model with *shape keys*, Unity's other settings, and what we didn't test.

- **Avatars are denser than the test monkey.** On a real avatar body we measured in an earlier project, triangulating
  moved the *tangents* at 3 to 11 % of its [*face corners*](Glossary#user-content-face-corner) by more than 1°, where on
  the monkey it was two thirds. So the effect on avatars is probably nearer the finer monkey's numbers. We did not
  measure an avatar's lighting.<sup>[[1]](#user-content-sources)</sup>
- **Blender's baker** works out MikkTSpace *tangents* on the mesh as it is: quads are kept, and n-gons (*faces* with
  more than four sides) are split into triangles. It does this for the active UV map, and blends the *tangents* across
  Blender's own triangles.<sup>[[1]](#user-content-sources)[[4]](#user-content-sources)</sup>
- **Unity**, with **Tangents** on **Calculate Mikktspace**, works out the same *tangents* from the FBX file as Blender's
  baker does. They are within 0.03° at every vertex of our quad meshes, and at all but one of the 555 vertices of the
  triangulated monkey. On the avatar body, they were within 1° on 99.92 % of the
  *face corners*.<sup>[[1]](#user-content-sources)</sup>
- **Avatars with *shape keys*:** don't triangulate with a **Triangulate** modifier at export. The FBX exporter's
  **Apply Modifiers** option then drops the *shape keys*; in our test, Unity received none of them as
  *blend shapes*.<sup>[[1]](#user-content-sources)[[3]](#user-content-sources)</sup> **Ctrl-T** in **Edit Mode**, or
  the exporter's **Triangulate Faces** option, kept them.<sup>[[1]](#user-content-sources)</sup> But
  **Triangulate Faces** splits quads with the **Beauty** method, while the **Triangulate** modifier defaults to
  **Shortest Diagonal**. So if you *bake* on a triangulated copy, triangulate it the same way as the model you
  export.<sup>[[1]](#user-content-sources)[[3]](#user-content-sources)</sup>
- **Unity's other settings:** **Tangents: Import**, with the FBX exported using Blender's **Tangent Space** option,
  gave exactly the same result as **Calculate Mikktspace**. **Calculate Legacy** was worse: 8 % of the monkey's surface
  more than 5° off, against 4 %. **Normals: Calculate** was much worse, 50 to 56 %, because the map was *baked* against
  Blender's *normals* and Unity then works out its own.<sup>[[1]](#user-content-sources)</sup>
- **Some difference remains even when matched.** Unity's
  [Standard shader](https://docs.unity3d.com/2022.3/Documentation/Manual/shader-StandardShader.html) works out the
  bitangent (the *frame*'s third direction) at the vertices and blends it, while Blender's baker works it out for each
  pixel.<sup>[[4]](#user-content-sources)[[6]](#user-content-sources)</sup> That accounts for most of the 4 % on the
  coarse monkey, and shrinks on denser meshes.<sup>[[1]](#user-content-sources)</sup>
- **Not tested:** other shaders (Poiyomi, lilToon), other bakers, compressed *normal maps*, mirrored UVs, n-gons,
  [custom *normals*](https://docs.blender.org/manual/en/5.1/modeling/meshes/editing/mesh/normals.html), Android and
  Quest, Unity 6.

Next: [*Normal-map* *tangents* in detail](Normal-Map-Tangents-in-Detail) ·
[*Baking* *normal maps* for Unity](Baking-Normal-Maps-for-Unity) · [How we tested it](How-We-Tested-Normal-Maps)

## Sources

1. Our tests in Blender 5.3 and Unity 2022.3.22f1: [How we tested it](How-We-Tested-Normal-Maps).
2. Morten S. Mikkelsen, [MikkTSpace](https://github.com/mmikk/MikkTSpace), the header of `mikktspace.h`: "beware of quad
   triangulations".
3. Blender 5.3's FBX exporter (`io_scene_fbx`): the **Apply Modifiers** tooltip ("prevents exporting shape keys"), and
   **Triangulate Faces**, which calls `bmesh.ops.triangulate` with its default method (Beauty).
4. Blender 5.3 source: the baker,
   [`bake.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/render/intern/bake.cc)
   (`RE_bake_normal_world_to_tangent`), and its *tangents*,
   [`mesh_tangent.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/blenkernel/intern/mesh_tangent.cc),
   which hands quads to MikkTSpace as quads.
5. Unity Scripting API (2022.3):
   [ModelImporterTangents.CalculateMikk](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/ModelImporterTangents.CalculateMikk.html),
   "Morten Mikkelsen's tangent space algorithm".
6. Unity 2022.3.22f1's built-in shader source: `CreateTangentToWorldPerVertex` in `UnityStandardUtils.cginc`.
