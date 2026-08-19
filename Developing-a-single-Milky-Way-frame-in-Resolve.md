A worked walkthrough: taking one Milky Way frame from a camera RAW file to a stretched, viewable image in DaVinci Resolve Studio 21, using the DCTLs from this toolkit.

Everything here was walked through on real material — a Sony ILCE-7M2 frame, 20 mm f/1.6, 13 s, ISO 1000, with moderate light pollution near the horizon. The numbers are measured, not estimated.

## What this covers, and what it does not

**Covers:** getting scene-linear data into Resolve, confirming you actually got it, and the stretch and green-cast removal that follow.

**Does not cover:** stacking, registration and background extraction — those belong in [Siril](https://siril.org) before Resolve and are explained in [limitations.md](https://github.com/BjoernLindner/resolve-astro-toolkit/blob/main/docs/limitations.md). Nor gradient removal or star reduction, because those Fusion macros are not built yet. Nor ICC soft proofing, which Resolve cannot do at all.

So this is one link of the chain in [workflow.md](https://github.com/BjoernLindner/resolve-astro-toolkit/blob/main/docs/workflow.md), not the whole chain. It is the link the toolkit exists for.

---

## 1. Starting point

Either a camera RAW file straight from the card, or a 16-bit linear TIFF out of Siril. This walkthrough uses the RAW, on the Photo page.

A single unstacked frame is enough to learn the workflow, but it is not what you would print. Stacking gains more than any processing step — noise falls with 1/√N, so 16 frames means roughly 75 % less noise. Do that in Siril first when it matters.

## 2. Decode the RAW to linear

**This is the step that decides whether everything after it is right or wrong.** `AstroStretch` computes an arcsinh curve, and that maths assumes scene-linear data. On gamma-encoded data it is simply wrong — and the result looks plausible enough that you may not notice.

Four settings matter:

| Setting | Value | Why |
|---|---|---|
| Gamma | **Linear** | The one that decides it |
| Color space | your delivery primaries if offered — Adobe RGB for print | The gamut conversion is correct here, on linear data |
| Auto tone normalization | **off** | It rescales each image's range on its own, which is the stretch's job — and with it on, two frames of the same scene are not comparable |
| Sharpness | **0.00** | Sharpening at decode amplifies noise and bloats stars |

### The trap: these settings live on the image

> ⚠️ Changing **Project Settings → Camera Raw** will appear to do nothing for an image that is already in your album.

Images carry their own RAW settings and those win. You can toggle the project Gamma between `Linear` and `sRGB` and get a byte-identical histogram — which is exactly what happened while writing this page.

Resolve's manual explains why: `Decode Using` governs whether raw media is decoded *"using the original Camera Metadata settings (the default selection)"* or from the project, and that is a property of each clip. The project dropdown only sets a default for what comes in later.

The project settings are still worth setting, so newly imported images start out right:

![Camera Raw in Project Settings](images/camera-raw-project.png)

But the controls that take effect for an image already in the album are in **Inspector → RAW tab**:

![Camera Raw in the Inspector RAW tab](images/camera-raw-inspector.png)

For a whole set, select the images in the filmstrip before changing anything, then check the second image afterwards to confirm it took.

**The viewer will go almost black.** That is correct. Lifting it is what `AstroStretch` is for.

## 3. Confirm you actually got linear

Do not trust the dropdowns — check the image. Put `AstroStretch` on a node with **Bypass** ticked, and look at the histogram.

Gamma-encoded, on the 0–1023 scale Resolve's scopes use, the mass sits mid-scale with a peak around **384**:

![Histogram of gamma-encoded data](images/histogram-gamma.png)

Linear, the peak drops to around **100** and the mass collapses into the left quarter — visible in the Inspector screenshot above.

The jump is unmistakable, which is what makes this a better check than reading settings back. Resolve's naming actively misleads here: `Rec.709 (Scene)` reads as scene-referred but is not linear, and under plain `DaVinci YRGB` the timeline colour space setting is largely inert, so changing it alone fixes nothing.

## 4. The node chain

If the RAW is decoded to linear, **you do not need a Color Space Transform node at all.** The DCTL is node 01.

If you do need one — a TIFF source, or a decoder with no linear option — set it to your delivery primaries with **Linear** gamma, and **Tone Mapping to None**. Tone mapping compresses tones non-linearly and destroys the linearity the stretch depends on.

**Do not close the chain with `CST Linear → Adobe RGB`.** `AstroStretch` *is* the transfer function; after it the data is display-referred, not linear light. A closing CST applies a second curve and lifts the image twice. The full reasoning is in [workflow.md](https://github.com/BjoernLindner/resolve-astro-toolkit/blob/main/docs/workflow.md#where-the-colour-space-transforms-belong).

## 5. Black point, then stretch

Light pollution raises the linear floor. On the test frame the sky sat at roughly 10 % *while linear*, purely from the glow near the horizon. Stretch first and you amplify that pedestal along with the signal.

![AstroStretch controls](images/astrostretch-controls.png)

1. Tick **Clip Warning**
2. Raise **Black Point** slowly until the sky darkens — stop before red appears in the image
3. Then raise **Arcsinh Stretch**

Two things worth knowing before you start:

- **Useful black point values are very small.** On the test frame 0.018 crushed most of the foreground. The usable range was 0.002–0.005. Move in small steps.
- **Raise the stretch by doubling** — 25, 50, 100, 200 — not in increments of five. Arcsinh responds logarithmically: 25 to 30 does almost nothing, 25 to 400 is a different image.

The default of **25 is a sound starting point** on linear data. On the test frame it put the sky at 13–25 %, close to the 8–15 % background target. Leave **Preserve Color** at 1.0 unless you want stars bleaching towards white.

**Never let the black point clip.** A night sky crushed to zero does not just lose structure, it produces visible banding in large-format print. That is what the clip warning is for.

## 6. The green cast

Every stretched astro image develops one — the Bayer matrix has twice as many green photosites, and the stretch amplifies that along with everything else. `AstroSCNR` after the stretch, before final saturation.

Set **Amount** to 1.0, judge the effect, then dial back until the sky is neutral without the foreground losing its green. If the foreground suffers, restrict the node to the sky with a Power Window.

Careful with real airglow: green night-sky glow is a real phenomenon. If you want it, keep Amount well below 1.0.

## 7. What is still missing

- **Gradient removal** — [`AstroGradient`](https://github.com/BjoernLindner/resolve-astro-toolkit/issues/1) is not built. Use GraXpert or Siril's background extraction before Resolve.
- **Star reduction** — [`AstroStarReduce`](https://github.com/BjoernLindner/resolve-astro-toolkit/issues/2) is not built, and is marked experimental for a measured reason: on a dense Milky Way field there is no window size that removes stars reliably and preserves structure reliably.
- **Soft proofing** — Resolve's colour management is LUT-based and cannot load a paper profile. Take the 16-bit TIFF to Affinity Photo, Photoshop or darktable for that.

## One practical note

If you edit a DCTL and reload it, **`Update Lists` does not reliably reload a DCTL that is already applied to a node.** Restart Resolve. This cost real debugging time — a fix judged against a stale build looks like a fix that did not work.
