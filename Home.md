Notes for [VRChat avatar creators](https://creators.vrchat.com/avatars/): things we found out the hard way while moving
avatars and textures between [Blender](https://www.blender.org) and [Unity](https://unity.com), each tested and written
up so you don't have to.

Every article starts with the short version, so you can stop there if that's all you need, or read on for the
details. Words in *italics* are used in their 3D meaning, which differs from their everyday one; the
[Glossary](Glossary) explains them.

## Articles

Each topic has a main article that explains the problem and the fix, with more pages under it that go further.

- [*Blend shapes* that don't change the lighting](Blend-Shapes-and-Lighting): why a
  [*shape*](Glossary#user-content-shape) can look right in Blender but oddly flat in Unity, and the two fixes.
  - [*Blend shape* *normals* in detail](Blend-Shape-Normals-in-Detail): what Blender exports, and what each Unity
    import setting does with it.
  - [Checking your own avatar](Checking-Your-Avatar): how to see whether your *shapes* are affected.
  - [How we tested it](How-We-Tested-Blend-Shapes): the method, the numbers and what we did not test.
- [*Normal maps* that light differently in Unity](Normal-Maps-and-Tangents): why a
  [*baked*](Glossary#user-content-bake) [*normal map*](Glossary#user-content-normal-map) can show creases in Unity that
  Blender doesn't, and how to *bake* so it matches.
  - [*Normal-map* *tangents* in detail](Normal-Map-Tangents-in-Detail): where the
    [*tangent frame*](Glossary#user-content-frame) comes from, and every *bake*, export and Unity setting we tried.
  - [*Baking* *normal maps* for Unity](Baking-Normal-Maps-for-Unity): a step-by-step checklist for Blender and Unity,
    and how to check the result.
  - [How we tested it](How-We-Tested-Normal-Maps): the method, the checks and what we did not test.
- [Textures that bend between Blender, Substance Painter and Unity](Quads-Triangles-and-Textures): why a texture
  painted in one program can bend inside the [quads](Glossary#user-content-quad-triangle-and-triangulating) in
  another, and how triangulating once in Blender fixes it.
  - [Quad splitting in detail](Quad-Splitting-in-Detail): how Blender, Unity and Substance 3D Painter each split a
    quad, what corner order is, and how to see and change it in Blender.
  - [How we tested it](How-We-Tested-Quad-Splitting): the test meshes, the measurements and what we did not test.

## Why you should, or shouldn't

Articles on one choice each: when it's worth doing, when it isn't, and what it costs.

- [Why use 16-bit EXR for smooth gradients](Why-Use-16-bit-EXR-for-Smooth-Gradients): when to save a *baked* emission
  map, or other smooth, dark data, as a 16-bit EXR instead of an 8-bit PNG, and what each choice costs in VRChat.
  - [How we tested it](How-We-Tested-16-bit-EXR): the test *bake*, the files, how Unity read them back, and what we
    did not test.
