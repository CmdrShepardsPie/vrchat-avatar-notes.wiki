**You can see in a minute whether your avatar's blend shapes change the lighting.** Turn the shape on in Unity and
light it from the side: if the moved area is lit like the surface it came from, its normals didn't follow.

For a quick answer without looking: select your avatar's FBX in Unity and open the **Model** tab of its import
settings. If **Legacy Blend Shape Normals** is ticked and **Normals** is **Import**, no shape on that model changed
the lighting in our tests.<sup>[[1]](#user-content-sources)</sup>

## Check by eye in Unity

1. In Unity, select the avatar's body and open its **Skinned Mesh Renderer**.
2. Under **BlendShapes**, set the shape you care about to **100**.<sup>[[2]](#user-content-sources)</sup>
3. Look at it in the Scene view with a light from the side, and compare with Blender's viewport with the same shape on.
   A shape that is too flat, or has highlights where the old surface had them, is affected.

![A test cushion with a bulge shape going from 0 to 100 and back, three ways side by side: in Blender the bulge is shaded as a
dome; in Unity with Legacy on, no dome shows at all; in Unity with Import and a Blender 5.3 file, the dome
shows.](images/bulge-animation.gif)

*Left: Blender, the correct look. Middle: Unity with Legacy on, the shape moves but its lighting doesn't. Right: Unity
with Import.<sup>[[1]](#user-content-sources)</sup>*

## Check every shape with an editor script

This editor script lists, for each shape, how many of its moving vertices get no normal change in
Unity.<sup>[[3]](#user-content-sources)</sup> Save it as `BlendShapeNormalsCheck.cs` in a folder named `Editor`, select the avatar's
body (the object with the Skinned Mesh Renderer) and choose **Tools → Check Blend Shape Normals**. The list appears in
the Console.

```csharp
// In an Editor folder. Lists the blend shapes of the selected object's mesh whose moving vertices get no normal change.
using UnityEditor;
using UnityEngine;

public static class BlendShapeNormalsCheck
{
    [MenuItem("Tools/Check Blend Shape Normals")]
    static void Check()
    {
        var smr = Selection.activeGameObject ? Selection.activeGameObject.GetComponentInChildren<SkinnedMeshRenderer>() : null;
        if (smr == null) { Debug.Log("Select an object with a Skinned Mesh Renderer."); return; }
        var mesh = smr.sharedMesh; int n = mesh.vertexCount;
        float toMetres = smr.transform.lossyScale.x;
        var dv = new Vector3[n]; var dn = new Vector3[n]; var dt = new Vector3[n];
        int none = 0, some = 0;
        for (int s = 0; s < mesh.blendShapeCount; s++)
        {
            mesh.GetBlendShapeFrameVertices(s, mesh.GetBlendShapeFrameCount(s) - 1, dv, dn, dt);
            int moving = 0, flat = 0;
            for (int i = 0; i < n; i++)
            {
                if (dv[i].magnitude * toMetres < 0.0001f) continue; // ignore moves under 0.1 mm
                moving++;
                if (dn[i].sqrMagnitude == 0) flat++;
            }
            if (flat == 0) continue;
            if (flat == moving) none++; else some++;
            Debug.Log($"{mesh.GetBlendShapeName(s)}: {flat} of {moving} moving vertices get no normal change");
        }
        Debug.Log($"Of {mesh.blendShapeCount} shapes, {none} get no normal changes at all and {some} miss some.");
    }
}
```

What to expect, from our tests:<sup>[[4]](#user-content-sources)</sup>

- **Legacy on:** nearly every shape gets no normal changes at all (222 of 224 on the avatar base we tested).
- **Legacy off, Import, a file from Blender 5.1 or later:** on the avatar base, 1 shape with none and 26 missing
  some: 14 of them 1 to 3 vertices, the most 467 of 3,065. The missing vertices there are parts that move without
  turning, which have no normal change to keep. On a model made in Blender at scale 1, small moves are also skipped:
  our test bulge missed 22 of 215 moving vertices, the ones moving under about 3 mm.
- So a shape that only moves a part without bending or turning it rightly changes no normals: check what a listed
  shape does before worrying about it.
- An empty list only means every moving vertex gets some normal change: with Blend Shape Normals on **Calculate**,
  they can still be wrong.

## After re-exporting or changing import settings

If you re-export the FBX or change its import settings, check once that the rig, the Humanoid avatar and your
shapes' order are as before. Some settings point to a shape by its place in the list: the shape weights saved in your
Unity scene<sup>[[5]](#user-content-sources)</sup> and the VRChat avatar descriptor's eyelid shapes,<sup>[[6]](#user-content-sources)</sup> so a
changed order moves them to the wrong shapes.

## Sources

1. Our tests: [How we tested it](How-We-Tested-Blend-Shapes).
2. Unity: [Manual, Work with blend shapes (2022.3)](https://docs.unity3d.com/2022.3/Documentation/Manual/BlendShapes.html),
   blend shape weights from 0 to 100.
3. Unity Scripting API (2022.3):
   [Mesh.GetBlendShapeFrameVertices](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Mesh.GetBlendShapeFrameVertices.html),
   which gives each shape's vertex, normal and tangent changes.
4. The script's results on our test files, run in Unity 2022.3.22f1: [How we tested it](How-We-Tested-Blend-Shapes).
5. Unity Scripting API (2022.3):
   [SkinnedMeshRenderer.SetBlendShapeWeight](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/SkinnedMeshRenderer.SetBlendShapeWeight.html),
   which takes the shape's index; Unity's scene and prefab files save weight overrides by position too
   (`m_BlendShapeWeights.Array.data[29]`, from our own project files).
6. VRChat SDK 3.10.6: the avatar descriptor's eye-look editor (`VRCAvatarDescriptorEditor3EyeLook.cs`) stores the
   eyelid shapes as index numbers.
