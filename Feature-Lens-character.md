# Lens character

`2026` · feature 37 of 49 · [← Iridescence](Feature-Iridescence) · [All features](Features) · [Fire →](Feature-Fire)

A perfect camera makes a picture that looks computed. A real one leaves its fingerprints: the little lamps behind the table swell into hexagons, the shape of the opening in the lens. Their edges pick up a thin orange or blue fringe, because glass bends each colour a slightly different amount. The corners get darker, and the whole frame carries a fine grain, like film. Now my renderer can do all of that, so a picture feels filmed.

<p align="center"><a href="images/2026/lens-wine.png"><img src="images/2026/lens-wine.png" width="800" alt="A still life of a wine glass, a green bottle, a pear, a cork, a wedge of cheese and grapes on a cream tablecloth in warm side light. The glass is sharp. Behind the table, dozens of small coloured lamps have blurred into soft orange, cream and blue hexagons. The corners are darker and a fine grain covers the picture."></a><br><sub>My wine still life with a few dozen small lamps added behind it, through the lens: depth of field with a six-bladed opening, colour fringes, darker corners and grain. 960x720 on 8 threads, 144 samples a pixel: 745 s.<br>Re-rendered with the traced lens.</sub></p>

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/2026/lens-bokeh-crop.png"><img src="images/2026/lens-bokeh-crop.png" width="390" alt="A close-up of the blurred lamps: soft-edged hexagons in cream, pale blue and orange against a brown wall, with visible grain."></a><br><sub>Close up: each lamp has become a hexagon.<br>Re-rendered with the traced lens.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/2026/lens-fringe-crop.png"><img src="images/2026/lens-fringe-crop.png" width="390" alt="A close-up of the top left corner: blurred lamps with a thin orange edge on one side and a thin blue edge on the other."></a><br><sub>The top left corner: orange on one edge, blue on the opposite one.<br>Re-rendered with the traced lens.</sub></td>
</tr>
<tr>
<td valign="top" align="center" width="50%"><a href="images/2026/lens-wine-clean.png"><img src="images/2026/lens-wine-clean.png" width="390" alt="The same still life with everything sharp from front to back. The lamps behind are tiny bright dots."></a><br><sub>The same scene through a pinhole: everything sharp, and the lamps are just dots. 328 s.</sub></td>
<td valign="top"></td>
</tr>
</table>

## How it works

**The shape of the blur.** My [depth of field](Feature-Depth-of-field) already sends each ray from a random point on the lens. If I only pick points inside a hexagon, every out-of-focus highlight comes out as a hexagon. Real lenses also squeeze those shapes toward the edges of the frame, into "cat's eyes", because the barrel of the lens gets in the way. I do the same by cutting the opening with a second circle that slides further across it the closer a pixel is to a corner.

**Colour fringes.** A lens magnifies red a tiny bit more than blue. I could trace each colour through the lens separately, but that would mean three rays for every one, or a lot of coloured noise. Stretching the finished picture slightly differently for each colour does the same thing for this kind of fringe, so that is what I do, spread smoothly across the spectrum so there are no three ghost copies. It only makes the sideways fringes. It doesn't make colours focus at different distances.

**Darker corners.** Less light reaches the corners of a real camera, following a rule photographers call cos⁴. I have the true physical version, based on how wide the view is, and a second one with a strength I can simply turn up to taste.

**Grain.** The grain goes on last, after the tone curve. It is strongest in the middle tones and weaker in deep shadow and bright light. In a movie it changes on every frame, as film grain does, but the same frame always gets the same grain.

**One catch.** Normally I save time by giving a pixel only four samples unless they disagree. A tiny lamp behind a wide lens is easy to miss with four, and its hexagon came out blotchy. For this picture every pixel takes all of its samples.

## In the scene file

```
begin_view
  # ... the usual view lines ...
  aperture 0.37                 # depth of field: the size of the lens opening
  focus_distance 9.6
  aperture_blades 6             # hexagonal blur
  aperture_rotation 15          # turn the hexagons, in degrees
  bokeh_cat_eye 0.35            # squeeze them toward the edges of the frame
  chromatic_aberration 0.004    # red magnified, blue shrunk, by this much
  vignette 0.55                 # darker corners, to taste (natural_vignette: the physical one)
  film_grain 0.017 1.6          # strength, and grain size in pixels
end_view
```

There is also `lens_distortion`, which bends straight lines into a barrel or a pincushion. All of it is off unless asked for, and older scenes render as before. To render this one I add `--sampling fixed`.

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/make_lens.py"><code>make_lens.py</code></a> writes the scene, and <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/lens_sheet.sh"><code>lens_sheet.sh</code></a> renders it. The code is in <a href="https://github.com/perplexistential/Verdigray/blob/main/src/lens.cc"><code>src/lens.cc</code></a>.

---
[← Iridescence](Feature-Iridescence) · [All features](Features) · [Fire →](Feature-Fire)
