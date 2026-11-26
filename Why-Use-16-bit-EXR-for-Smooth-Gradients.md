**If you [*bake*](Glossary#user-content-bake) soft, dim light into a texture, such as a glow whose bounce light fades
into the dark, and save it as an 8-bit PNG, Unity can show the fade as a staircase of bands. Saved as a 16-bit EXR, it
stays smooth, and Unity's default import keeps it smooth, for the same memory as a PNG at Unity's High Quality
compression.**<sup>[[1]](#user-content-sources)</sup> Our test used a *baked*
[*emission*](https://docs.unity3d.com/2022.3/Documentation/Manual/StandardShaderMaterialParameterEmission.html) map,
the kind of texture that makes part of an avatar glow.

![Three dark grey gradients side by side. The left one is a few wide, flat bands that end in solid black, the middle
one has many thin bands, and the right one is smooth.](images/exr-blender-bands.png)

To show this, we *baked* the light from a thin glowing stripe onto a matte grey panel in Blender, and saved it three
ways. The picture shows the dark part, where the bounce light fades away, brightened 8 times so that the bands show on
a web page. The 8-bit Non-Color PNG on the left has a few wide steps and is black over most of the fade, the 8-bit
[sRGB](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/TextureImporter-sRGBTexture.html) PNG in the
middle has many thin bands, and the 16-bit EXR on the right is smooth.<sup>[[1]](#user-content-sources)</sup>

## What to do: save the *bake* as an EXR, and keep Unity's defaults

These steps are for Blender 5.3 and for Unity 2022.3.22f1, VRChat's supported Unity
version.<sup>[[1]](#user-content-sources)[[2]](#user-content-sources)</sup>

**In Blender**

1. In **Render Properties**, set **Render Engine** to **Cycles**. Blender *bakes* with Cycles, and the **Bake** panel
   only appears when Cycles is chosen.<sup>[[3]](#user-content-sources)</sup>
2. In the Image Editor, choose **Image → New...**, tick **32-bit Float**, and create the image at the size you want. A
   float image keeps the *bake* at full precision.<sup>[[1]](#user-content-sources)</sup>
3. In the [*material*](Glossary#user-content-material) you're *baking*, add an **Image Texture** node with the new
   image and click the node, because Blender *bakes* into the active **Image Texture**
   node.<sup>[[1]](#user-content-sources)</sup>
4. In **Render Properties → Bake**, set **Bake Type** to what you need, for example **Combined**, and click
   **Bake**.<sup>[[1]](#user-content-sources)</sup>
5. Choose **Image → Save As...**. For a float image, Blender suggests a 16-bit PNG, so set **File Format** to
   **OpenEXR (.exr)** and **Color Depth** to **Float (Half)**. Check that the dialog's **Color Space** shows **Linear
   Rec.709**, then save. **Color** can be **RGB**, since the format Unity gives an EXR by default has no
   alpha.<sup>[[1]](#user-content-sources)[[4]](#user-content-sources)</sup>

**In Unity**

1. Drag the .exr file into your project's Assets folder.
2. Click the file, and in the Inspector leave **Format** on **Automatic** and **Compression** on **Normal Quality**,
   which are the defaults. If you changed either of them, set it back and click
   **Apply**.<sup>[[1]](#user-content-sources)</sup>
3. Check that the line under the preview at the bottom of the Inspector names a BC6H format. Unity 2022.3 shows it as
   "RGB Compressed BC6H UFloat".<sup>[[1]](#user-content-sources)[[5]](#user-content-sources)</sup>
4. Use the texture as your *material*'s *emission* map, as you would a PNG.

### For a single soft mask

A smooth mask in one channel, such as one that fades the *emission*'s strength, can be saved as an EXR in the same
way. We tested an RGB *bake* rather than a one-channel mask, but nothing in the steps changes. If you'd rather keep a
PNG:

1. Follow steps 1 to 3 above, and before *baking*, set the image's **Color Space** to **Non-Color** in the Image
   Editor's sidebar, on the **Image** tab.
2. *Bake* as in step 4, then choose **Image → Save As...** and keep the PNG that Blender suggests, with **Color
   Depth** at **16**.
3. In Unity, click the file, untick **sRGB (Color Texture)**, set **Format** to **R 16 bit**, and click **Apply**.

That keeps the file's values exactly, at twice the memory of BC6H, but only in the red channel, so your shader has to
read the mask from red.<sup>[[1]](#user-content-sources)</sup>

## Mistakes that bring the bands back, or cost too much

All of these come from our tests, except the note on transparency.<sup>[[1]](#user-content-sources)</sup>

- **A Non-Color PNG at Unity's defaults.** Unity ticks **sRGB (Color Texture)** for every PNG it imports, which makes
  a Non-Color PNG far too dark, so untick it for Non-Color files.
- **An EXR at R 16 bit or RGBA 64 bit.** For an EXR, Unity's Inspector hides **sRGB (Color Texture)**, but the setting
  is still on. That's harmless at the default BC6H, at **RGBA Half** and at **R Float**. With **Format** set to **R 16
  bit** or **RGBA 64 bit**, though, Unity stores the values sRGB-encoded and the graphics card doesn't decode them, so
  the darks come out several times too bright. The Inspector shows no box that you could untick. So for an EXR, leave
  **Format** at **Automatic**. If you need it uncompressed, **RGBA Half** keeps a 16-bit EXR exactly, for the same
  memory as **RGBA 64 bit**, which is 8 times that of BC6H. **R Float** keeps one channel exactly, at twice the memory
  of **R 16 bit**. For a mask at **R 16 bit**, use the 16-bit PNG in
  [For a single soft mask](#user-content-for-a-single-soft-mask), because Unity shows the box for a PNG.
- **Baking into an 8-bit image.** If you leave **32-bit Float** unticked in **Image → New...**, the *bake* is stored
  with 8-bit steps, and saving it as an EXR can't bring back levels it never had. A sign of this is that when you set
  **File Format** to **OpenEXR (.exr)** in **Image → Save As...**, Blender sets **Color Depth** to **Float (Full)**
  rather than **Float (Half)**.
- **Float (Full), or a 32-bit format in Unity.** Blender also sets **Float (Full)** when you choose **OpenEXR (.exr)**
  as the render output's **File Format**. Unity imports a 32-bit EXR without any warning, but by default it stores it
  just as it stores a 16-bit one, as BC6H, so the extra bits only make the file several times larger. **RGBA Float**
  keeps all 32 bits, and so does **R Float**, but only in the red channel, so it suits a one-channel mask only. They
  cost 85.3 MB and 21.3 MB for a 2048 × 2048 texture, and in our test they measured no smoother on screen than the
  16-bit file.
- **Compression set to None.** An EXR then becomes **RGBA Half**, at 8 times the memory of BC6H. At 2048 × 2048, that
  is more than VRChat's whole Excellent limit for a PC avatar.<sup>[[6]](#user-content-sources)</sup>
- **A 16-bit PNG on its own.** Unity gives it 8-bit formats unless you choose a 16-bit **Format**, and even then only
  a Non-Color one with **sRGB (Color Texture)** unticked comes out right, because the graphics card doesn't decode sRGB
  in those formats.
- **Transparency.** BC6H has no alpha channel, so an EXR at Unity's default format can't carry
  transparency.<sup>[[4]](#user-content-sources)</sup>
- **Changing the Color Space after baking.** In Blender, this erases the *bake* of an image that hasn't been saved
  yet, so set the **Color Space** before *baking*, or save first.
- **Save As Render with an 8-bit PNG.** With Blender's default **AgX** view, **Save As Render** changes the PNG's
  values, so leave it off. An EXR isn't affected.

## Why it happens: few dark levels, compression and brightening

Three things add up to the bands you see.

**An 8-bit file has few levels in the dark.** It stores each colour channel as one of 256 levels from black to white,
and a dim *bake* uses only the lowest of them. A Non-Color file spaces its levels evenly, so a dark fade gets just a
handful, much of it stored as pure black. An sRGB file packs more levels into the dark, about five times as many here,
but still only dozens, while a 16-bit EXR has thousands.<sup>[[1]](#user-content-sources)</sup>

**Unity compresses PNGs by default.** Its default, **Normal Quality**, stores an ordinary PNG as **RGB Compressed
DXT1|BC1** (DXT1 for short), which about halved the levels of both 8-bit files. An EXR gets **RGB HDR Compressed
BC6H**, which is made for 16-bit half-float colour, and its fade stayed smooth.<sup>[[1]](#user-content-sources)[[4]](#user-content-sources)[[5]](#user-content-sources)</sup>

**Brightening makes the steps bigger.** An *emission* strength above 1 scales every step up on screen. At four times
the brightness, an 8-bit sRGB file's steps are four times as tall, while the EXR's stay too small to
see.<sup>[[1]](#user-content-sources)</sup> A world's
[bloom](https://docs.unity3d.com/Packages/com.unity.postprocessing@3.4/manual/Bloom.html) may make the bands stand
out further, though we didn't test it.

The picture below shows the files after Unity's default import, each as the *emission* map of a black surface with
Unity's [Standard shader](https://docs.unity3d.com/2022.3/Documentation/Manual/shader-StandardShader.html), rendered and
brightened 8 times. The second panel is the one exception to the defaults: it is the Non-Color PNG with **sRGB (Color
Texture)** unticked. DXT1 leaves both 8-bit PNGs with coarse, blocky bands, the Non-Color one at Unity's default is far
too dark as well, and the EXR stays smooth.<sup>[[1]](#user-content-sources)</sup>

![Four dark gradients. The first three have coarse horizontal bands with speckled edges, and the first two are mostly
black; the fourth is smooth.](images/exr-unity-default.png)

## When 8-bit is still fine

You don't need an EXR for everything. Ordinary colour textures, such as a base colour map, are usually fine as 8-bit
sRGB PNGs, and so are masks with hard edges, because they rarely hold the kind of long, dim gradient that bands. That
part is our reasoning rather than a test. Even an *emission* map can
stay 8-bit if it's saved as sRGB, imported with **sRGB (Color Texture)** ticked and **Compression** set to **High
Quality**, and shown at strength 1 without bloom. It then measured as smooth on screen as the EXR, though it loses that
under Unity's default **Normal Quality**, or once the *emission* is brightened.<sup>[[1]](#user-content-sources)</sup>

Imported with matching settings, an sRGB file and a Non-Color file come out equally bright. The sRGB file just puts
more of its levels in the darks and fewer near white, which is why it bands much less in a dim
*bake*.<sup>[[1]](#user-content-sources)</sup>

## Does *dithering* help?

[*Dithering*](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/export/export-window/export-settings)
can hide an 8-bit file's bands, but it isn't always on offer, and Unity's default compression undoes it.

- Blender doesn't *dither* *bakes*, or images saved with **Image → Save As...**. Its **Dither** setting only affects
  renders.<sup>[[1]](#user-content-sources)[[7]](#user-content-sources)</sup>
- Substance 3D Painter's export offers "8 + dithering" for PNG and TGA files, which we couldn't test, as we don't
  have Painter.<sup>[[8]](#user-content-sources)</sup>
- Our own *dither*, a stand-in, hid an 8-bit sRGB file's bands when Unity kept the texture uncompressed or at **High
  Quality**, but Unity's default **Normal Quality** wiped it out. On a Non-Color file, it only turned the bands into
  grain.<sup>[[1]](#user-content-sources)</sup>

The picture shows what the graphics card reads from four of these textures, brightened 8 times: the sRGB file without
*dither* at **High Quality**, the same file *dithered* at **High Quality** and at Unity's default, and a *dithered*
Non-Color file at **High Quality**.<sup>[[1]](#user-content-sources)</sup>

![Four dark gradients: one with bands, one smooth and slightly grainy, one with blocky bands, and one very
grainy.](images/exr-dither.png)

Since **High Quality** costs as much memory as BC6H, *dithering* saves nothing over an EXR in Unity on
PC.<sup>[[1]](#user-content-sources)</sup>

## What it costs: memory, and VRChat's performance rank

Unity's Inspector shows these sizes for one 2048 × 2048 texture with
[mipmaps](https://docs.unity3d.com/2022.3/Documentation/Manual/texture-mipmaps-introduction.html):<sup>[[1]](#user-content-sources)</sup>

| Format, as Unity names it | When Unity uses it | Memory |
| --- | --- | --- |
| **RGB Compressed DXT1\|BC1** | a PNG without transparency, by default | 2.7 MB |
| **RGBA Compressed DXT5\|BC3** | a PNG with transparency, by default | 5.3 MB (our arithmetic) |
| **RGB(A) Compressed BC7** | a PNG at **High Quality** | 5.3 MB |
| **RGB HDR Compressed BC6H** | an EXR, by default | 5.3 MB |
| **R 16 bit** | only when you choose it | 10.7 MB |
| **RGB 24 bit** | a PNG without transparency at **None** | 16.0 MB |
| **RGBA Half** | an EXR at **None** | 42.7 MB |

VRChat's Texture Memory limits for a PC avatar are 40 MB for Excellent, 75 MB for Good, 110 MB for Medium and 150 MB
for Poor.<sup>[[6]](#user-content-sources)</sup> So switching an *emission* map from a default DXT1 PNG to an EXR
doubles its memory, while switching from **High Quality**, or from a PNG with transparency, costs nothing. In our test,
a *bake* saved from Blender's default new image was such a PNG, because it's transparent outside the
[*UV islands*](Glossary#user-content-island). A
single **RGBA Half** texture, though, is over the Excellent limit on its own. These are Unity's figures, which we didn't
check against VRChat's own count.<sup>[[1]](#user-content-sources)</sup>

A bigger 8-bit texture doesn't add the dark levels an 8-bit file lacks. An 8-bit file has the same 256 levels at any
size, and a dim fade uses the same few of them however many texels it covers, so an 8-bit PNG at 4096 × 4096 still has
far fewer dark levels than an EXR at 2048 × 2048, and it bands as soon as the *emission* is brightened. It also costs
more if you raise **Max Size** from its default of 2048 to keep it at full size: 10.7 MB as DXT1, or 21.3 MB at **High
Quality** (BC7), against 5.3 MB for the EXR as BC6H, by our arithmetic.<sup>[[1]](#user-content-sources)</sup>

## On Quest and Android: what the docs say (untested)

We have no Quest and didn't build for Android, so this section comes from the documentation only. Android has no BC6H:
for HDR textures such as an EXR, Unity's only compressed format there is ASTC HDR, which needs device support. Without
it, Unity decompresses the texture at run time to RGB9e5 or **RGBA Half**, depending on alpha, though a footnote on
the same page says RGB9e5 only.<sup>[[9]](#user-content-sources)</sup> By our arithmetic, at 1024 × 1024 with mipmaps,
that is 5.3 MB as RGB9e5 and 10.7 MB as **RGBA Half**, in Unity's units, against VRChat's mobile Texture Memory limits of 10, 18, 25 and
40 MB,<sup>[[6]](#user-content-sources)</sup> and VRChat advises 1k textures at most on
Quest.<sup>[[10]](#user-content-sources)</sup> Ordinary 8-bit textures use ASTC or ETC there, so our DXT1 and BC7
results don't carry over either.<sup>[[9]](#user-content-sources)</sup> Of VRChat's mobile shaders, only Toon
Standard's description mentions *emission* maps.<sup>[[11]](#user-content-sources)</sup>

So if you make an Android version, check its texture memory before you rely on an EXR. Building for Android needs
Unity's Android Build Support, which VRChat's Unity page asks you to install,<sup>[[2]](#user-content-sources)</sup>
and VRChat shows an avatar's Texture Memory in its **Avatar Stats**.<sup>[[6]](#user-content-sources)</sup> We
couldn't test what a Quest does with an EXR, or what VRChat counts for it.

## Technical detail: the numbers behind this page

These numbers are from our tests, in the dark part of the *bake*, whose values run from 0.00023 to 0.037 in linear
light, where 1 is white.<sup>[[1]](#user-content-sources)</sup> "Levels" counts the different values its
[texels](Glossary#user-content-texel) hold. "Jump" is the largest gap between the shades an 8-bit screen shows with the
*emission* on black, so 1 is as smooth as a screen allows.

| File, and how Unity stores it | Levels | Jump at strength 1 | Jump at strength 4 |
| --- | --- | --- | --- |
| The 32-bit float *bake* itself | 386,367 | 1 | 1 |
| 16-bit EXR, BC6H (the default) | 7,061 | 1 | 1 |
| 16-bit EXR, **RGBA Half** (**Compression** **None**) | 7,332 | 1 | 1 |
| 8-bit sRGB PNG, BC7 (**High Quality**) or uncompressed | 54 | 1 | 4 |
| 8-bit sRGB PNG, DXT1 (the default) | 28 | 3 | 8 |
| 8-bit Non-Color PNG, sRGB off, BC7 or uncompressed | 10 | 13 | 34 |
| 8-bit Non-Color PNG, sRGB off, DXT1 | 5 | 22 | 50 |

- **In the files,** the 8-bit Non-Color PNG stores 62 % of the region as pure black.
  [How we tested it](How-We-Tested-16-bit-EXR) gives every file's steps and band widths.
- **BC6H's worst error** in the darkest band, from 0.0002 to 0.0005, was about 1 % of the value, against 34 % for the
  uncompressed 8-bit sRGB file and 100 % under DXT1. Its jump stayed at 1 up to strength 32.
- **Mismatched settings.** We measured these on separate test images rather than the *bake*, as
  [How we tested it](How-We-Tested-16-bit-EXR) describes. A Non-Color PNG with **sRGB (Color Texture)** ticked
  samples 0.05 as 0.004. An EXR at **R 16 bit** or **RGBA 64 bit**, with that setting on and hidden, samples 0.05 as
  0.248, about 5 times too bright, because Unity stores sRGB-encoded values in those formats and the graphics card
  doesn't decode them.
- **Near white,** above 0.9, the files' largest step is 0.0089 for 8-bit sRGB and 0.0039 for Non-Color, while below
  0.05 it is 0.0017 against 0.0039.

Next: [How we tested it](How-We-Tested-16-bit-EXR)

## Sources

1. Our tests in Blender 5.3 and Unity 2022.3.22f1: [How we tested it](How-We-Tested-16-bit-EXR).
2. VRChat: [Current Unity version](https://creators.vrchat.com/sdk/upgrade/current-unity-version/) (2022.3.22f1),
   which also asks you to install Unity's Android Build Support.
3. Blender 5.3 source: the **Bake** panel is drawn for Cycles only
   ([`ui.py`, `CYCLES_RENDER_PT_bake`](https://github.com/blender/blender/blob/v5.3.0/intern/cycles/blender/addon/ui.py#L2107-L2111)).
4. Microsoft: [BC6H format](https://learn.microsoft.com/en-us/windows/win32/direct3d11/bc6h-format), three colour
   channels with a 16-bit value each, and no alpha channel.
5. Unity Manual (2022.3): [Texture Import Settings](https://docs.unity3d.com/2022.3/Documentation/Manual/class-TextureImporter.html),
   the table of default formats for Windows, Linux and macOS: DXT1 for RGB at **Normal Quality**, BC7 at **High
   Quality**, and BC6H for HDR at every **Compression** setting except **None**, which gives **RGBA Half**.
6. VRChat: [Performance Ranking System](https://creators.vrchat.com/avatars/avatar-performance-ranking-system/), the
   Texture Memory limits for PC (40, 75, 110 and 150 MB) and for mobile (10, 18, 25 and 40 MB), for Excellent, Good,
   Medium and Poor, and the in-game **Avatar Stats** that show them.
7. Blender 5.3 source: the render **Dither** setting
   ([`DNA_scene_types.h`](https://github.com/blender/blender/blob/v5.3.0/source/blender/makesdna/DNA_scene_types.h#L970))
   is applied to render results
   ([`image.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/blenkernel/intern/image.cc#L4734),
   [`image_save.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/blenkernel/intern/image_save.cc#L1151));
   a *bake* into an 8-bit image uses the image's own *dither*
   ([`object_bake_api.cc`](https://github.com/blender/blender/blob/v5.3.0/source/blender/editors/object/object_bake_api.cc#L288-L313)),
   which is 0 by default
   ([`IMB_imbuf_types.hh`](https://github.com/blender/blender/blob/v5.3.0/source/blender/imbuf/IMB_imbuf_types.hh#L249)).
8. Adobe, Substance 3D Painter: [Export settings](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/export/export-window/export-settings),
   the table of file formats (PNG: 8, 8 + dithering and 16; TGA: 8 and 8 + dithering) and the section on dithering.
9. Unity Manual (2022.3): [Recommended and supported texture formats, by platform](https://docs.unity3d.com/2022.3/Documentation/Manual/class-TextureImporterOverride.html):
   ASTC HDR as Android's only compressed HDR format, and the device support it needs; the table of supported formats,
   which marks BC6H as not supported on Android; decompression at run time to
   RGB9e5 or RGBA Half, depending on alpha, with a footnote that says RGB9E5; and Android's default format, chosen in
   Player Settings from ASTC, ETC2 and ETC.
10. VRChat: [Quest content optimization](https://creators.vrchat.com/platforms/android/quest-content-optimization/),
   which advises 1k (1024 × 1024) textures at most.
11. VRChat: [Quest content limitations](https://creators.vrchat.com/platforms/android/quest-content-limitations/), the
    mobile shaders, of which only Toon Standard lists *emission* maps among its features.
