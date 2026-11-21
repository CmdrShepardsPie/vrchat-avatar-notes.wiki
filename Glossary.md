**Some words mean one thing in 3D modelling and another in everyday English.** On these pages the 3D meaning is
always in *italics*, and the first time a page uses one, it links here. Setting and menu names, like **Blend Shape
Normals**, stay in bold as Unity and Blender show them.

This page explains those words first, and then the other 3D terms the articles use.

## Words that also have an everyday meaning

### *normal*

A *normal* is the direction a point of the surface faces. Lighting is worked out from it, so a point whose *normal*
is wrong is lit as if it faced a different way. It doesn't mean "normal" as in "usual". A [mesh](#user-content-mesh)
stores its *normals* at each [vertex](#user-content-vertex) or [*face corner*](#user-content-face-corner); ones you
edit by hand are called custom *normals*.<sup>[[1]](#user-content-sources)</sup>

Read more: [Blender manual, Mesh structure](https://docs.blender.org/manual/en/5.1/modeling/meshes/structure.html).

### *normal map*

A *normal map* is an image that adds small detail, like bumps and scratches, without adding to the mesh. Each pixel
tilts the [*normal*](#user-content-normal) at that point, so the light catches the detail. It isn't a map of
places.<sup>[[2]](#user-content-sources)</sup>

Read more:
[Unity manual, Normal map](https://docs.unity3d.com/2022.3/Documentation/Manual/StandardShaderMaterialParameterNormalMap.html).

### *tangent*

A *tangent* is a direction along the surface, sideways rather than outwards, that follows the left-to-right axis of
the texture. A [*normal map*](#user-content-normal-map) is read against it. It has nothing to do with "going off
on a tangent".<sup>[[3]](#user-content-sources)</sup>

Read more: [MikkTSpace](https://github.com/mmikk/MikkTSpace).

### *frame*

*Frame* is short for *tangent frame*: the three directions at each point of the surface that a *normal map* is read
against. They are the *normal*, which points outwards, and two sideways directions: the
[*tangent*](#user-content-tangent), and the bitangent, which runs the other way. It isn't a frame of animation or a
picture frame.<sup>[[3]](#user-content-sources)</sup>

### *bake*

To *bake* something is to work it out once and store the result. *Baking* a *normal map* records detail from a
detailed model into an image; *baking* a [*shape*](#user-content-shape) into a mesh makes it permanent. It has
nothing to do with cooking.

Read more: [Blender manual, Render Baking](https://docs.blender.org/manual/en/5.1/render/cycles/baking.html).

### *shape*

On these pages, a *shape* means a *blend shape*: a saved change to the mesh, like a mouth *shape*, a blink or a body
change. You can turn it on and off, or part of the way on with its [*weight*](#user-content-weight). Blender calls
them *shape keys*; Unity calls them *blend shapes*. The word doesn't mean "shape" as in the outline of
something.<sup>[[4]](#user-content-sources)[[5]](#user-content-sources)</sup>

Read more: [Blender manual, Shape keys](https://docs.blender.org/manual/en/5.1/animation/shape_keys/introduction.html)
and [Unity manual, Blend shapes](https://docs.unity3d.com/2022.3/Documentation/Manual/BlendShapes.html).

### *weight*

A *shape*'s *weight* is how far it is turned on: 0 to 100 in Unity, and 0 to 1 in Blender, where it is called
**Value**.<sup>[[4]](#user-content-sources)[[5]](#user-content-sources)</sup> It isn't heaviness, nor the bone
weights from weight painting, which set how much each bone moves a vertex.

Read more: [Unity manual, Blend shapes](https://docs.unity3d.com/2022.3/Documentation/Manual/BlendShapes.html).

### *basis*

The *basis* is Blender's rest *shape*: the mesh with no other *shape* turned on. **Apply to Basis** makes a *shape*
part of it.<sup>[[5]](#user-content-sources)</sup>

Read more:
[Blender manual, Shape Keys panel](https://docs.blender.org/manual/en/5.1/animation/shape_keys/shape_keys_panel.html).

### *face*

A *face* is one flat piece of a mesh, usually a triangle or a [quad](#user-content-quad-triangle-and-triangulating).
It doesn't mean an avatar's face.

Read more: [Blender manual, Mesh structure](https://docs.blender.org/manual/en/5.1/modeling/meshes/structure.html).

### *face corner*

A *face corner* is a [*face*](#user-content-face)'s corner at one vertex. Where several *faces* meet at a vertex, each
one has its own corner there, so the vertex can have a different *normal* for each of those
*faces*.<sup>[[1]](#user-content-sources)</sup>

### *edge*

An *edge* is the line between two neighbouring vertices of a mesh. It isn't the outer border of something.

Read more: [Blender manual, Mesh structure](https://docs.blender.org/manual/en/5.1/modeling/meshes/structure.html).

### *island*

*Island* is short for *UV island*: one connected piece of a [UV](#user-content-uv) layout.

Read more:
[Blender manual, UV unwrapping](https://docs.blender.org/manual/en/5.1/modeling/meshes/uv/unwrapping/introduction.html).

### *seam*

A *seam* is an [*edge*](#user-content-edge) where the UV layout cuts the surface apart, so the two sides lie in
different places in the texture. This means a marking painted across a *seam* has to be painted on both sides. It
isn't a sewn seam, though the idea is alike.

Read more: [Blender manual, Seams](https://docs.blender.org/manual/en/5.1/modeling/meshes/uv/unwrapping/seams.html).

### *material*

A *material* is the set of settings that say how part of a model looks: its
[shader](https://docs.unity3d.com/2022.3/Documentation/Manual/shader-StandardShader.html) and its
textures.<sup>[[6]](#user-content-sources)</sup> It doesn't mean "material" as in fabric or stuff.

Read more: [Unity manual, Materials](https://docs.unity3d.com/2022.3/Documentation/Manual/Materials.html).

## Other terms on these pages

### mesh

A mesh is the surface of a 3D model: vertices joined into *faces*.

Read more: [Blender manual, Mesh structure](https://docs.blender.org/manual/en/5.1/modeling/meshes/structure.html)
and [Unity manual, Mesh asset](https://docs.unity3d.com/2022.3/Documentation/Manual/class-Mesh.html).

### vertex

A vertex is a point of a mesh; the plural is vertices. Vertices are joined into *faces*.

### quad, triangle and triangulating

A quad is a four-sided *face*, and a triangle is a three-sided one. Triangulating splits each quad into two triangles
along one of its two diagonals.

Read more:
[Blender manual, Triangulate Faces](https://docs.blender.org/manual/en/5.1/modeling/meshes/editing/face/triangulate_faces.html).

### UV

The UVs are the 2D layout that tells each point of the surface which pixel of a texture it uses.

Read more:
[Blender manual, UV unwrapping](https://docs.blender.org/manual/en/5.1/modeling/meshes/uv/unwrapping/introduction.html).

### texel

A texel is one pixel of a texture, as it lands on the surface.

### MikkTSpace

MikkTSpace is the standard way to work out *tangents*. Both Blender<sup>[[7]](#user-content-sources)</sup> and
Unity<sup>[[8]](#user-content-sources)</sup> use it.

Read more: [MikkTSpace on GitHub](https://github.com/mmikk/MikkTSpace).

### FBX

FBX is the model file format avatars are moved in from Blender to Unity.

Read more: [Blender manual, FBX](https://docs.blender.org/manual/en/5.1/addons/import_export/scene_fbx.html) and
[Unity manual, Importing a model](https://docs.unity3d.com/2022.3/Documentation/Manual/ImportingModelFiles.html).

## Sources

1. Blender: [Manual, Editing Normals (5.1)](https://docs.blender.org/manual/en/5.1/modeling/meshes/editing/mesh/normals.html),
   custom split *normals* belong to *face corners*.
2. Unity: [Manual, Normal map (Bump mapping) (2022.3)](https://docs.unity3d.com/2022.3/Documentation/Manual/StandardShaderMaterialParameterNormalMap.html).
3. [MikkTSpace](https://github.com/mmikk/MikkTSpace), the *tangent* space standard.
4. Unity: [Manual, Work with blend shapes (2022.3)](https://docs.unity3d.com/2022.3/Documentation/Manual/BlendShapes.html),
   *weights* from 0 to 100.
5. Blender: [Manual, Shape Keys panel (5.1)](https://docs.blender.org/manual/en/5.1/animation/shape_keys/shape_keys_panel.html),
   **Value** from 0 to 1 and **Apply to Basis**.
6. Unity: [Manual, Materials (2022.3)](https://docs.unity3d.com/2022.3/Documentation/Manual/Materials.html).
7. Blender 5.3 source: [`mesh_tangent.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/blenkernel/intern/mesh_tangent.cc),
   which works out *tangents* with MikkTSpace.
8. Unity Scripting API (2022.3):
   [ModelImporterTangents.CalculateMikk](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/ModelImporterTangents.CalculateMikk.html),
   "Morten Mikkelsen's tangent space algorithm".
