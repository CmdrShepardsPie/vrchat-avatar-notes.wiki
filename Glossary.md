**Some words mean one thing in 3D modelling and another in everyday English.** On these pages the 3D meaning is
always in *italics*, and the first time a page uses one, it links here. Setting and menu names, like **Blend Shape
Normals**, stay in bold as Unity and Blender show them.

## Words that also have an everyday meaning

### *normal*

The direction a point of the surface faces. Lighting is worked out from it. Not "normal" as in "usual". A [mesh](#user-content-mesh) stores
its *normals* at each [vertex](#user-content-vertex) or [*face corner*](#user-content-face-corner); ones you edit by hand are called custom *normals*.<sup>[[1]](#user-content-sources)</sup>

Read more: [Blender manual, Mesh structure](https://docs.blender.org/manual/en/5.1/modeling/meshes/structure.html).

### *normal map*

An image that adds small detail, like bumps and scratches, without adding to the mesh. Each pixel tilts the [*normal*](#user-content-normal)
at that point, so the light catches it. Not a map of places.<sup>[[2]](#user-content-sources)</sup>

Read more: [Unity manual, Normal map](https://docs.unity3d.com/2022.3/Documentation/Manual/StandardShaderMaterialParameterNormalMap.html).

### *tangent*

A direction along the surface (sideways, not outwards). A [*normal map*](#user-content-normal-map) is read against it. Not "going off on a
tangent".<sup>[[3]](#user-content-sources)</sup>

Read more: [MikkTSpace](https://github.com/mmikk/MikkTSpace).

### *frame*

The *tangent frame*: three directions at each point of the surface, used to read a *normal map*. They are the
*normal* (outwards), the [*tangent*](#user-content-tangent) (sideways) and the bitangent (sideways the other way). Not a frame of animation or
a picture frame.<sup>[[3]](#user-content-sources)</sup>

### *bake*

To work something out once and store it. *Baking* a *normal map* records detail from a detailed model into an image;
*baking* a [*shape*](#user-content-shape) into a mesh makes it permanent. Not cooking.

Read more: [Blender manual, Render Baking](https://docs.blender.org/manual/en/5.1/render/cycles/baking.html).

### *shape*

A *blend shape*: a saved change to the mesh that you can turn on and off, or part-way (its [*weight*](#user-content-weight)), like a mouth *shape*, a blink or
a body change. Blender calls them *shape keys*; Unity calls them *blend shapes*. Not "shape" as in the outline of
something.<sup>[[4]](#user-content-sources)[[5]](#user-content-sources)</sup>

Read more: [Blender manual, Shape keys](https://docs.blender.org/manual/en/5.1/animation/shape_keys/introduction.html) and [Unity manual, Blend shapes](https://docs.unity3d.com/2022.3/Documentation/Manual/BlendShapes.html).

### *weight*

How far a *shape* is turned on: 0 to 100 in Unity, 0 to 1 (its **Value**) in Blender.<sup>[[4]](#user-content-sources)[[5]](#user-content-sources)</sup>
Not heaviness, and not the bone weights from weight painting, which set how much each bone moves a vertex.

Read more: [Unity manual, Blend shapes](https://docs.unity3d.com/2022.3/Documentation/Manual/BlendShapes.html).

### *basis*

Blender's rest *shape*: the mesh with no other *shape* on. **Apply to Basis** makes a *shape* part of
it.<sup>[[5]](#user-content-sources)</sup>

Read more: [Blender manual, Shape Keys panel](https://docs.blender.org/manual/en/5.1/animation/shape_keys/shape_keys_panel.html).

### *face*

One flat piece of a mesh, usually a triangle or a [quad](#user-content-quad-triangle-and-triangulating) (four-sided). Not an avatar's face.

Read more: [Blender manual, Mesh structure](https://docs.blender.org/manual/en/5.1/modeling/meshes/structure.html).

### *face corner*

A [*face*](#user-content-face)'s corner at one vertex. One vertex can have a different *normal* for each *face* that meets
there.<sup>[[1]](#user-content-sources)</sup>

### *edge*

The line between two neighbouring vertices of a mesh. Not the outer border of something.

Read more: [Blender manual, Mesh structure](https://docs.blender.org/manual/en/5.1/modeling/meshes/structure.html).

### *island*

A *UV island*: one connected piece of a [UV](#user-content-uv) layout.

Read more: [Blender manual, UV unwrapping](https://docs.blender.org/manual/en/5.1/modeling/meshes/uv/unwrapping/introduction.html).

### *seam*

An [*edge*](#user-content-edge) where the UV layout cuts the surface apart, so the two sides lie in different places in the texture. A
marking painted across a *seam* has to be painted on both sides. Not a sewn seam, though the idea is alike.

Read more: [Blender manual, Seams](https://docs.blender.org/manual/en/5.1/modeling/meshes/uv/unwrapping/seams.html).

### *material*

The settings that say how part of a model looks: its [shader](https://docs.unity3d.com/2022.3/Documentation/Manual/shader-StandardShader.html) and its textures.<sup>[[6]](#user-content-sources)</sup> Not
"material" as in fabric or stuff.

Read more: [Unity manual, Materials](https://docs.unity3d.com/2022.3/Documentation/Manual/Materials.html).

## Other terms on these pages

### mesh

The surface of a 3D model: vertices joined into *faces*.

Read more: [Blender manual, Mesh structure](https://docs.blender.org/manual/en/5.1/modeling/meshes/structure.html) and [Unity manual, Mesh asset](https://docs.unity3d.com/2022.3/Documentation/Manual/class-Mesh.html).

### vertex

A point of a mesh (plural vertices). Vertices are joined into *faces*.

### quad, triangle and triangulating

Four- and three-sided *faces*. Triangulating splits each quad into two triangles along one of its two diagonals.

Read more: [Blender manual, Triangulate Faces](https://docs.blender.org/manual/en/5.1/modeling/meshes/editing/face/triangulate_faces.html).

### UV

The 2D layout that tells each point of the surface which pixel of a texture it uses.

Read more: [Blender manual, UV unwrapping](https://docs.blender.org/manual/en/5.1/modeling/meshes/uv/unwrapping/introduction.html).

### texel

One pixel of a texture, as it lands on the surface.

### MikkTSpace

The standard way to work out *tangents*, used by both Blender<sup>[[7]](#user-content-sources)</sup> and
Unity.<sup>[[8]](#user-content-sources)</sup>

Read more: [MikkTSpace on GitHub](https://github.com/mmikk/MikkTSpace).

### FBX

The model file format avatars are moved in from Blender to Unity.

Read more: [Blender manual, FBX](https://docs.blender.org/manual/en/5.1/addons/import_export/scene_fbx.html) and [Unity manual, Importing a model](https://docs.unity3d.com/2022.3/Documentation/Manual/ImportingModelFiles.html).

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
