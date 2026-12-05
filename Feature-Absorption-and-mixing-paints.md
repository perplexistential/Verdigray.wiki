# Absorption and mixing paints

`2026` · feature 44 of 47 · [← Metamerism](Feature-Metamerism) · [All features](Features) · [Dave's eye in the mirrors →](Feature-Daves-eye-in-the-mirrors)

Two more things that depend on wavelength. Water and coloured glass take some colours out of light and let others through, and paints mix by taking colours away, not by adding them.

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2026/spectral-water.png"><img src="images/2026/spectral-water.png" width="800" alt="A tall block of blue water in the middle of a pale scene. A yellow ball stands on the left and a white ball on the right. Inside the block, a ball that should be red looks black. The water is pale blue at the top and a deeper blue-green near the bottom."></a><br><sub>Water, 8 m per scene unit. The red ball behind the tank goes dark, because water takes the red out first. 640 px wide, 256 samples per pixel. 33 s.</sub></td>
</tr>
</table>

<table>
<tr>
<td valign="top" align="center" width="33%"><a href="images/2026/spectral-didy-daylight.png"><img src="images/2026/spectral-didy-daylight.png" width="260" alt="A block of glass in daylight, a faint lavender, with a grey wall behind."></a><br><sub>Didymium glass, daylight: faint lavender. 40 s.</sub></td>
<td valign="top" align="center" width="33%"><a href="images/2026/spectral-didy-tungsten.png"><img src="images/2026/spectral-didy-tungsten.png" width="260" alt="The same glass block under warm tungsten light, a warm pinkish brown."></a><br><sub>Tungsten: warmer. 40 s.</sub></td>
<td valign="top" align="center" width="33%"><a href="images/2026/spectral-didy-sodium.png"><img src="images/2026/spectral-didy-sodium.png" width="260" alt="The same glass block under orange sodium light, almost black."></a><br><sub>Sodium: nearly black. 40 s.</sub></td>
</tr>
</table>

The three glass pictures are 640 px wide, 256 samples per pixel on 8 threads.

## Absorption

In glass, light that goes a distance x is left with exp(minus the absorption times x) at each wavelength. That is Beer's law, now at the path's wavelength. Water uses Pope and Fry's 1997 measurements of pure water, so red goes first and depth turns it blue-green. Didymium is the glass in glassblowers' goggles. I model it as a set of absorption bands, strongest at 584 nm. It is a model, not measured data. It looks lavender in daylight and almost black under sodium, because it eats exactly the sodium line.

To be honest about spheres: put `absorption` on a mesh, not a sphere. A glass sphere in path mode has an old bug where the ray inside never finds the far side, so the demo uses a block. I have that bug queued to fix.

## Mixing paints

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2026/spectral-paints.png"><img src="images/2026/spectral-paints.png" width="800" alt="Four square paint swatches on a pale surface, left to right: a blue one, a yellow one, a green one and a dull beige one."></a><br><sub>Left to right: blue, yellow, the two mixed as paint (green), and the two averaged as RGB (beige). 16 s.</sub></td>
</tr>
</table>

Mixing blue and yellow paint gives green. Averaging their RGB colours gives beige. My mix works per wavelength, with Kubelka-Munk theory using one constant: each paint's ratio of absorption to scattering adds up by amount, and the result is the mixed reflectance.

To be honest, the blue and yellow come out green only if the blue is greenish, like phthalo (`0 .45 .7`). A violet-blue makes a dark teal, as real paints do.

## In the scene file

```
begin_material
  refract_index 1.33
  absorption water 8          # or: didymium D, or: L1 A1 L2 A2 ... (per unit length)
end_material

begin_material
  pigment 1 0 .45 .7          # amount, then R G B; repeat for each paint
  pigment 1 .98 .85 .1
end_material
```

For water, the number is metres per scene unit. It uses the shared setup from [Fluorescence](Feature-Fluorescence): one wavelength per path, path tracing only.

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/make_spectral.py"><code>make_spectral.py</code></a> writes the scenes, and <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/spectral_sheet.sh"><code>spectral_sheet.sh</code></a> renders them. The code is <a href="https://github.com/perplexistential/Verdigray/blob/main/src/spectral.h"><code>src/spectral.h</code></a>.

---
[← Metamerism](Feature-Metamerism) · [All features](Features) · [Dave's eye in the mirrors →](Feature-Daves-eye-in-the-mirrors)
