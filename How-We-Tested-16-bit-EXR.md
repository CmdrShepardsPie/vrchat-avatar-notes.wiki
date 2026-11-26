**For readers who want to check our work.** This page sets out what we built, the files we saved, how Unity read them
back, how we counted and checked the counting, and what we did not test. If you only want the fix, the short version
is [Why use 16-bit EXR for smooth gradients](Why-Use-16-bit-EXR-for-Smooth-Gradients).

**We [*baked*](Glossary#user-content-bake) the soft light from a glowing stripe onto a matte panel in Blender 5.3.0,
saved the *bake* in six ways, imported each file into Unity 2022.3.22f1 with different settings, and read back what
the graphics card samples. Then we counted how many levels each version keeps in the dark part of the gradient, and how
big its steps are.** Unity 2022.3.22f1 is VRChat's supported Unity version.<sup>[[1]](#user-content-sources)</sup>
Unity ran in batch mode on Windows, with Direct3D11 and linear colour space, in a new project holding only our test
scripts. The later sRGB check, item 6 below, ran the same way on Linux, with OpenGL and linear
colour space. We used no avatar files, and all numbers on this page are ours unless a source says otherwise.

## What we built: a glowing stripe over a matte panel

The scene is a floor 2 m by 1.6 m with a 0.2 m lip along its back edge. A 4 cm stripe on the lip has an **Emission**
shader at **Strength** 1, everything else is a 0.5 grey **Diffuse BSDF**, and the world is black, so the stripe is the
only light. A [UV](Glossary#user-content-uv) map at 512 [texels](Glossary#user-content-texel) per metre gives a
1024 × 1024 map with a soft gradient across the floor.

We *baked* **Combined** in Cycles, with Blender's default bake settings and 4096 samples, into a new 32-bit float
image, which is the reference for everything else. Its noise is at most about 1 % of an 8-bit sRGB step, a repeat
*bake* matched it to within 0.00001, and even a *bake* at 16 samples gave the same level counts, so noise doesn't hide
the bands. Every count uses one dark region of the map, rows 200 to 969 and columns 256 to 767: 394,240 texels, with
values from 0.00023 to 0.037 in linear light, where 1 is white.

## The files we saved, and how

| File | Levels | Largest step | Widest band (texels) |
| --- | --- | --- | --- |
| a. 8-bit PNG, sRGB | 54 | 0.0013 | 194 |
| b. 8-bit PNG, Non-Color | 10 | 0.0039 | 484 |
| c. 16-bit PNG, sRGB | 12,801 | 0.00016 | 7 |
| d. 16-bit PNG, Non-Color | 2,223 | 0.00017 | 23 |
| e. OpenEXR, **Float (Half)**, ZIP | 7,332 | 0.00017 | 4 |
| f. OpenEXR, **Float (Full)**, ZIP | 386,367 | 0.00016 | 2 |

For files c to f, the largest step is the gradient itself. File b stores 62 % of the region as 0. Both 8-bit files
match exact rounding, apart from 485 of file a's 1,048,576 texels, which are one level off. The 2048 × 2048 copies,
made for the memory figures, repeat each texel of the 1024 files 2 × 2, so they say nothing new about levels. The
4096 × 4096 sizes on the main page are our own arithmetic: 4 times Unity's 2048 × 2048 figure in bytes, which is
2.67 MB for DXT1 and 5.33 MB for BC7.

- **The beginner's way.** A *bake* into a new image at Blender's defaults (8-bit, sRGB, **Alpha** on), saved with
  **Image → Save As...** at its defaults, matched file a in 99.88 % of texels. It had no
  [*dither*](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/export/export-window/export-settings),
  as Blender's code suggests: *bakes* with the render **Dither** at 1.0 and at 0.0 differed in only 22 texels, which
  is the *bake*'s own run-to-run noise.<sup>[[2]](#user-content-sources)</sup> It was transparent outside the
  [*UV islands*](Glossary#user-content-island), so Unity gave it DXT5.
- **What keeps a file equal to the *bake*.** With **Save As Render** on and the default **AgX** view, 91.7 % of an
  8-bit PNG's texels changed, while the EXR stayed the same; with it off, the view doesn't matter. Setting **Color
  Space** to **Non-Color** before *baking* gave an exact Non-Color PNG, but changing it after *baking* erased the
  unsaved *bake*.
- **How the files were written.** Blender in the background has no dialogs, so scripts wrote the files, and several
  routes gave byte-identical files. One trap for scripts: setting a new image's file format to OpenEXR in code stored
  sRGB-encoded numbers (0.05 became 0.248), whereas in the **Save As** dialog, Blender's code switches to linear for
  OpenEXR.<sup>[[3]](#user-content-sources)</sup>

## How Unity read the files back

1. **Import.** For each file and setting, we changed the import settings, reimported, and recorded Unity's format.
   Fresh imports had **Format** on **Automatic**, **Compression** on **Normal Quality**, **Max Size** at 2048 and
   **sRGB (Color Texture)** on, for PNG and EXR alike, though for an EXR the Inspector hides **sRGB (Color Texture)**
   (item 6). Every format matched Unity's table,<sup>[[4]](#user-content-sources)</sup> and
   a 16-bit PNG got the same formats as an 8-bit one.
2. **Read-back.** A small shader read every texel at full size, unfiltered, into a 32-bit float render target, which we
   copied back and flipped, since Unity stores it bottom-up.
3. **Renders.** For the pictures, each texture was the
   [*emission*](https://docs.unity3d.com/2022.3/Documentation/Manual/StandardShaderMaterialParameterEmission.html) map
   of Unity's Standard shader on a black square.
4. **Memory.** We imported 2048 × 2048 copies, with all 12
   [mipmap](https://docs.unity3d.com/2022.3/Documentation/Manual/texture-mipmaps-introduction.html) levels, and took the
   size Unity's Inspector shows, such as 5.3 MB for BC6H.
5. **Labels.** We read the on-screen names on the main page from Unity itself: the **Format** lists, the format text
   under the preview, and how the Inspector prints sizes.
6. **The hidden sRGB setting.** We later repeated the sRGB check in Unity 2022.3.22f1 on Linux, with a small 16-bit
   EXR and an 8-bit PNG that a script wrote, each a row of flat grey patches, one of them 0.05. Unity reported the EXR
   as an [HDR](https://docs.unity3d.com/2022.3/Documentation/Manual/ImportingTextures.html#HDRTextures) file and the PNG as not,
   and both came in with **sRGB (Color Texture)** on. The Inspector draws that setting only when none of the selected
   files is HDR,<sup>[[5]](#user-content-sources)</sup> and in each of three runs, the Inspector's own check, which we
   called from a script, chose to hide it for the EXR, alone or selected with the PNG, and to show it for the PNG
   alone. With **Format** at **R 16 bit**, the EXR's 0.05 was stored as 16,238 of 65,535 and sampled as 0.248. With
   the setting turned off by a script, it sampled as 0.04999. On Windows, the clean ramp from 0 to 0.05, described
   [below](#user-content-checks-the-clean-ramp-and-the-counters-controls), had come out as 0.248 at its 0.05 too, at
   **R 16 bit** and at **RGBA 64 bit**. At BC6H and **RGBA Half**, on the *bake* and the clean ramp, and at **R Float**,
   on the *bake*, the setting made no difference: the read-backs were byte-identical with it on and off.

## How we counted levels and steps

**Levels** are the different values in the region, and the **largest step** is the biggest gap between neighbouring
levels. The **widest band** is the longest run of one value down the gradient. For the screen, we multiplied the
sampled values by the *emission* strength and converted them to the 8-bit levels an sRGB screen shows, on black and
without tone mapping. The **jump** is the biggest gap between those levels, so 1 is as smooth as a screen can be.

## A 32-bit EXR against a 16-bit one

Files e and f are the same *bake* saved as **Float (Half)** and **Float (Full)**, and we compared them, reading each
saved file's header to see what Blender really wrote. Setting **File Format** to **OpenEXR (.exr)** in **Image → Save
As...**, through the setting the dialog itself uses, gave **Float (Half)** when Blender had first suggested a 16-bit
PNG, as it does for a 32-bit float image, and **Float (Full)** when it had suggested an 8-bit PNG, as it does for an
8-bit image. Choosing **OpenEXR (.exr)** as the render output's **File Format** also gave **Float (Full)**. Blender's
code keeps the depth when OpenEXR allows it, and otherwise tries 32-bit first.<sup>[[6]](#user-content-sources)</sup>

In Unity, both files came out of the default BC6H alike, apart from 104 of the region's 394,240 texels, which differed
by about 0.00006 at most. With **RGBA Float** or **R Float**, the 32-bit file was exact and the 16-bit one was within
about 0.000015, yet both gave a jump of 1 at strengths 1 and 4. **R Float** kept only the red channel. At 2048 × 2048,
Unity's Inspector showed 85.3 MB for **RGBA Float** and 21.3 MB for **R Float**, the same for both files. Unity gave no
warning for either file. On disk, the 32-bit file was about 7 times the size of the 16-bit one: 10.0 MB against 1.4 MB
at 1024 × 1024, in Unity's units.

## Checks: the clean ramp and the counter's controls

- **The counter.** On a known-smooth float ramp of 1024 texels, it found 1024 levels. On known-banded 8-bit ramps from
  0 to 0.05, it found exactly the levels rounding predicts: 64 for sRGB and 14 for Non-Color.
- **The clean ramp.** That ramp, written into all six formats without a *bake*, gave exact rounding in both 8-bit
  files and 1024 levels in the others, which agrees with the *bake*'s counts.
- **Readers and read-back.** Our PNG reader matched the Pillow library on three 8-bit files, uncompressed 8-bit samples
  equalled their file values, and **RGBA Half** samples equalled the EXR exactly.
- **Renders.** A render at strength 0 was black, so only the *emission* showed, and the 8-bit renders were within one
  level of our screen arithmetic.
- **Repeats.** Three runs of the Unity part, each from a fresh import, gave byte-identical read-backs.
- **Trying to prove it wrong.** The only undithered 8-bit case as smooth as the EXR was the sRGB file, uncompressed or
  at **High Quality**, at strength 1. The EXR never banded: BC6H kept a jump of 1 up to strength 32.

## What we did not test

- **Android and Quest.** We have no Quest, and we didn't build for Android. Android uses other formats,
  such as ASTC and ETC.<sup>[[7]](#user-content-sources)</sup>
- **Substance 3D Painter,** which isn't installed, so its *dithering* is from Adobe's documentation
  only.<sup>[[8]](#user-content-sources)</sup>
- **Other Unity versions, graphics APIs and graphics cards.** Apart from the sRGB check in item 6, every Unity run
  used one graphics card with Direct3D11. That card decodes sRGB coarsely near white, and others may differ.
- **Real avatars and VRChat itself.** The Standard shader stood in for an avatar's shader, and we didn't compare
  Unity's memory figures with VRChat's Texture Memory stat.
- **Bloom,** since we brightened the *emission* by multiplying it, and **a viewing test**: we judged visibility from the
  screen-level jumps.
- **Clicking through Blender's Save As dialog.**

Back: [Why use 16-bit EXR for smooth gradients](Why-Use-16-bit-EXR-for-Smooth-Gradients)

## Sources

1. VRChat: [Current Unity version](https://creators.vrchat.com/sdk/upgrade/current-unity-version/) (2022.3.22f1).
2. Blender 5.3 source: a *bake* into an 8-bit image uses the image's own *dither*
   ([`object_bake_api.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/editors/object/object_bake_api.cc#L288-L313)),
   which is 0 by default
   ([`IMB_imbuf_types.hh`](https://github.com/blender/blender/blob/v5.3.0/source/blender/imbuf/IMB_imbuf_types.hh#L249)).
3. Blender 5.3 source: `BKE_image_format_update_color_space_for_type`, called by `BKE_image_format_set`, in
   [`image_format.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/blenkernel/intern/image_format.cc),
   and `BKE_image_save_options_init` in
   [`image_save.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/blenkernel/intern/image_save.cc).
4. Unity Manual (2022.3): [Texture Import Settings](https://docs.unity3d.com/2022.3/Documentation/Manual/class-TextureImporter.html),
   the table of default formats for Windows, Linux and macOS.
5. Unity's C# reference source, 2022.3.22f1: the Inspector draws **sRGB (Color Texture)** only when no selected
   file is HDR ([`TextureImporterInspector.cs` L965-L971](https://github.com/Unity-Technologies/UnityCsReference/blob/babc05f171b53c8a6c3f34cc080e950c9b50eb71/Editor/Mono/ImportSettings/TextureImporterInspector.cs#L965-L971)), counting HDR files with
   `IsSourceTextureHDR` ([L1625-L1641](https://github.com/Unity-Technologies/UnityCsReference/blob/babc05f171b53c8a6c3f34cc080e950c9b50eb71/Editor/Mono/ImportSettings/TextureImporterInspector.cs#L1625-L1641)).
6. Blender 5.3 source: `BKE_image_format_set` keeps a usable depth
   ([`image_format.cc` L152-L158](https://github.com/blender/blender/blob/v5.3.0/source/blender/blenkernel/intern/image_format.cc#L152-L158)),
   OpenEXR allows 16 and 32 bits
   ([L398-L399](https://github.com/blender/blender/blob/v5.3.0/source/blender/blenkernel/intern/image_format.cc#L398-L399)),
   and the first valid depth tried is 32
   ([L435-L452](https://github.com/blender/blender/blob/v5.3.0/source/blender/blenkernel/intern/image_format.cc#L435-L452)).
7. Unity Manual (2022.3): [Recommended and supported texture formats, by platform](https://docs.unity3d.com/2022.3/Documentation/Manual/class-TextureImporterOverride.html).
8. Adobe, Substance 3D Painter: [Export settings](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/export/export-window/export-settings).
