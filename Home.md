Notes for VRChat avatar creators: things we found out the hard way while moving avatars and textures between
Blender and Unity, each tested and written up so you don't have to.

Every article starts with the short version. Read on only if you want the details.

## Articles

- [Blend shapes that don't change the lighting](Blend-Shapes-and-Lighting): why a shape can look right in Blender but
  oddly flat in Unity, and the two fixes.
  - [Blend shape normals in detail](Blend-Shape-Normals-in-Detail): what Blender exports, and what each Unity import
    setting does with it.
  - [Checking your own avatar](Checking-Your-Avatar): how to see whether your shapes are affected.
  - [How we tested it](How-We-Tested-Blend-Shapes): the method, the numbers and what we did not test.
- [Normal maps that light differently in Unity](Normal-Maps-and-Tangents): why a baked normal map can show creases in
  Unity that Blender doesn't, and how to bake so it matches.
  - [Normal-map tangents in detail](Normal-Map-Tangents-in-Detail): where the tangent frame comes from, and every bake,
    export and Unity setting we tried.
  - [Baking normal maps for Unity](Baking-Normal-Maps-for-Unity): the steps in Blender and Unity, and how to check.
  - [How we tested it](How-We-Tested-Normal-Maps): the method, the checks and what we did not test.
