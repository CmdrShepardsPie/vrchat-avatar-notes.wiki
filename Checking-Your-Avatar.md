**You can check in about a minute whether your avatar's [*blend shapes*](Glossary#user-content-shape) change its
lighting.** When they don't, a *shape* can look flat or shine in the wrong places in Unity, even though it looks fine in
Blender. There are three ways to check, from the quickest to the most thorough. If your avatar turns out to be affected,
[*Blend shapes* and lighting](Blend-Shapes-and-Lighting) has the fix.

## Quickest check: look at the import settings

This check doesn't look at the avatar itself, only at how Unity imports it. In Unity, click your avatar's
[FBX](Glossary#user-content-fbx) file. In the
[Inspector](https://docs.unity3d.com/2022.3/Documentation/Manual/UsingTheInspector.html), open the
[**Model** tab](https://docs.unity3d.com/2022.3/Documentation/Manual/FBXImporter-Model.html) of its import settings. If
**Legacy Blend Shape Normals** is ticked and **Normals** is **Import**, no *shape* on that model changed the lighting in
our tests.<sup>[[1]](#user-content-sources)</sup> If the settings are different, the next two checks tell you more.

## Check by looking, in Unity and Blender

This check needs no setup, and it shows you what the problem looks like. You turn the *shape* on, light it from the
side, and compare it with Blender, where a *shape* always looks right. If the moved part is still lit like the surface
it came from, its [*normals*](Glossary#user-content-normal) didn't follow it.

1. In Unity, select the avatar's body. In the Inspector, find its
   [**Skinned Mesh Renderer**](https://docs.unity3d.com/2022.3/Documentation/Manual/class-SkinnedMeshRenderer.html).
2. Under **BlendShapes**, set the *shape* you care about to **100**, which means fully
   on.<sup>[[2]](#user-content-sources)</sup>
3. Look at it in the Scene view (Unity's 3D view), with a light from the side.
4. Compare it with Blender's viewport, with the same *shape* on. A *shape* that is too flat, or has highlights where the
   old surface had them, is affected.

The animation below shows what to look for. It turns the *shape* on our test [mesh](Glossary#user-content-mesh) from 0
to 100 and back. The test mesh is a rounded cushion with one *shape* that pushes a bulge out of its surface.

![A test cushion with a bulge shape going from 0 to 100 and back, three ways side by side: in Blender the bulge is shaded as a
dome; in Unity with Legacy on, no dome shows at all; in Unity with Import and a Blender 5.3 file, the dome
shows.](images/bulge-animation.gif)

On the left is Blender, which shows the correct look. In the middle is Unity with Legacy on, where the *shape* moves but
its lighting doesn't, so no dome shows at all. On the right is Unity with **Import**, where the dome
shows.<sup>[[1]](#user-content-sources)</sup>

## Check every *shape* at once with a script

Looking works for one *shape* at a time, but an avatar can have many. This check is for people comfortable adding a
script to Unity. The editor script below goes through the selected mesh and lists, *shape* by *shape*, how many moving
[vertices](Glossary#user-content-vertex) get no *normal* change in Unity.<sup>[[3]](#user-content-sources)</sup> Those
vertices keep the lighting they had at rest, which is a problem only where the *shape* bends or turns them.

1. Save the script below as `BlendShapeNormalsCheck.cs` in an
   [Editor folder](https://docs.unity3d.com/2022.3/Documentation/Manual/SpecialFolders.html): a folder named `Editor`,
   anywhere inside your project's **Assets** folder.
2. Select the avatar's body: the object with the **Skinned Mesh Renderer**.
3. In Unity's menu bar, choose **Tools → Check Blend Shape Normals**.
4. Read the list in the [Console](https://docs.unity3d.com/2022.3/Documentation/Manual/Console.html) window.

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

### What the script's results mean

Read the list with a little care, because not every *shape* it names has a lighting problem. Here's what to expect,
based on running it on our test files:<sup>[[4]](#user-content-sources)</sup>

- **Legacy on:** nearly every *shape* gets no *normal* changes at all (222 of 224 on the avatar base we tested).
- **Legacy off, Import, a file from Blender 5.1 or later:** on the avatar base, 1 *shape* got no *normal* changes and 26
  missed some. Of those 26, 14 missed only 1 to 3 vertices, and the most any of them missed was 467 of 3,065. The
  missing vertices there are parts that move without turning, which have no *normal* change to keep. On a model made in
  Blender at scale 1, small moves are also skipped: our test bulge missed 22 of 215 moving vertices, the ones moving
  under about 3 mm.
- So a *shape* that only moves a part, without bending or turning it, rightly changes no *normals*, but the script still
  lists it. Check what a listed *shape* does before worrying about it.
- An empty list only means every moving vertex gets some *normal* change. It doesn't prove the lighting is right: with
  **Blend Shape Normals** on **Calculate**, those changes can still be wrong.

## After you re-export: check the rig and the *shape* order

Whenever you re-export the FBX or change its import settings, as both fixes do, check once afterwards that three things
are as they were before: the rig (the skeleton), the
[Humanoid avatar](https://docs.unity3d.com/2022.3/Documentation/Manual/ConfiguringtheAvatar.html), and the order of your
*shapes*.

The order matters because some settings remember a *shape* not by its name but by its place in the list. One of them is
the *shape* [*weights*](Glossary#user-content-weight) saved in your Unity scene.<sup>[[5]](#user-content-sources)</sup>
Another is the choice of eyelid *shapes* in the VRChat
[avatar descriptor](https://creators.vrchat.com/avatars/creating-your-first-avatar/).<sup>[[6]](#user-content-sources)</sup>
So if the order changes, those settings end up pointing at the wrong *shapes*.

## Sources

1. Our tests: [How we tested it](How-We-Tested-Blend-Shapes).
2. Unity: [Manual, Work with blend shapes
   (2022.3)](https://docs.unity3d.com/2022.3/Documentation/Manual/BlendShapes.html), *blend shape* *weights* from 0
   to 100.
3. Unity Scripting API (2022.3):
   [Mesh.GetBlendShapeFrameVertices](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Mesh.GetBlendShapeFrameVertices.html),
   which gives each *shape*'s vertex, *normal* and *tangent* changes.
4. The script's results on our test files, run in Unity 2022.3.22f1: [How we tested it](How-We-Tested-Blend-Shapes).
5. Unity Scripting API (2022.3):
   [SkinnedMeshRenderer.SetBlendShapeWeight](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/SkinnedMeshRenderer.SetBlendShapeWeight.html),
   which takes the *shape*'s index; Unity's scene and prefab files save *weight* overrides by position too
   (`m_BlendShapeWeights.Array.data[29]`, from our own project files).
6. VRChat SDK 3.10.6: the avatar descriptor's eye-look editor (`VRCAvatarDescriptorEditor3EyeLook.cs`) stores the eyelid
   *shapes* as index numbers.
