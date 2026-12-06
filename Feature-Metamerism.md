# Metamerism

`2026` · feature 43 of 49 · [← Lamps with real spectra](Feature-Lamps-with-real-spectra) · [All features](Features) · [Absorption and mixing paints →](Feature-Absorption-and-mixing-paints)

Two surfaces can match under one light and differ under another. You may have seen it with paint that matched in the shop and clashed at home. It happens because the eye (and a camera) adds a whole spectrum up into just three numbers, so different spectra can give the same three. Here are two grey swatches, A on the left and B on the right.

<table>
<tr>
<td valign="top" align="center" width="33%"><a href="images/2026/spectral-meta-daylight.png"><img src="images/2026/spectral-meta-daylight.png" width="260" alt="Two identical-looking light grey rectangles side by side on a darker grey backdrop."></a><br><sub>Daylight: A and B look the same. 16 s.</sub></td>
<td valign="top" align="center" width="33%"><a href="images/2026/spectral-meta-tungsten.png"><img src="images/2026/spectral-meta-tungsten.png" width="260" alt="The same two rectangles under warm light: the left one is a greenish yellow, the right one a pinker tan."></a><br><sub>Tungsten: A turns greener and B pinker. 16 s.</sub></td>
<td valign="top" align="center" width="33%"><a href="images/2026/spectral-meta-sodium.png"><img src="images/2026/spectral-meta-sodium.png" width="260" alt="The same two rectangles under orange sodium light: the left one is a bright yellow, the right one a dull dark orange."></a><br><sub>Sodium: A is about five times brighter. 16 s.</sub></td>
</tr>
</table>

640 px wide, 144 samples per pixel on 8 threads. A and B are two different reflectance curves, and I made them so they match in daylight.

## How it works

A surface can now have its own reflectance curve, not just an RGB colour. I give it as points: a wavelength and a reflectance from 0 to 1, with straight lines between them. Its daylight colour is worked out from the curve, so it needs no `color` line.

To design the pair I wrote a small tool, <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/metamer_pair.cc"><code>tools/metamer_pair.cc</code></a>. You give it a colour and a lamp, and it adds a "metameric black" to the colour. That is a curve the camera can't see under daylight but can see under the other lamp (the idea is from Wyszecki and Stiles, *Color Science*, 2nd ed.). It samples the curve every 10 nm, then corrects it so the daylight match is exact again. With `pair` it makes both swatches, one pushed each way.

To be honest, it can't aim at a spiky lamp like the fluorescent tube. Points every 10 nm can't hold its narrow lines.

## In the scene file

```
begin_material
  reflectance 380 0.499 390 0.499 400 0.503 410 0.543 420 0.583 430 0.594 ...   # nm, then 0 to 1; up to 730 nm
end_material
```

To make a pair: `metamer_pair R G B LAMP [STRENGTH [pair]]` prints the `reflectance` line. Both swatches use the shared setup from [Fluorescence](Feature-Fluorescence): one wavelength per path, path tracing only.

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/make_spectral.py"><code>make_spectral.py</code></a> writes the scenes, and <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/spectral_sheet.sh"><code>spectral_sheet.sh</code></a> renders them. The designer is <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/metamer_pair.cc"><code>metamer_pair.cc</code></a>, and the code is <a href="https://github.com/perplexistential/Verdigray/blob/main/src/spectral.h"><code>src/spectral.h</code></a>.

---
[← Lamps with real spectra](Feature-Lamps-with-real-spectra) · [All features](Features) · [Absorption and mixing paints →](Feature-Absorption-and-mixing-paints)
