# Fluorescence

`2026` · feature 41 of 47 · [← From Blender](Feature-From-Blender) · [All features](Features) · [Lamps with real spectra →](Feature-Lamps-with-real-spectra)

Some things glow. A highlighter pen looks brighter than white paper, and under a blacklight it shines. The dye takes in light the eye can't use (ultraviolet, or blue) and gives it back out as a band of a longer wavelength. Until now my renderer could only reflect light, never change its colour. Now a surface can fluoresce.

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/2026/spectral-fluor-day.png"><img src="images/2026/spectral-fluor-day.png" width="400" alt="A desk in daylight: a sheet of pale paper with five horizontal strokes of highlighter and a small dark ink bar, a long white lamp above, and three grey-brown rocks on the right. The strokes look pale."></a><br><sub>Daylight: the dyes are pale and the rock is grey. 17 s.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/2026/spectral-fluor-uv.png"><img src="images/2026/spectral-fluor-uv.png" width="400" alt="The same desk under a blacklight: the paper glows violet, the highlighter strokes glow yellow-green, pale blue-green and orange, the ink stays black, and the rocks glow orange. The background is black."></a><br><sub>Blacklight: the dyes glow, the ink stays dark. 19 s.</sub></td>
</tr>
</table>

640 px wide, 144 samples per pixel on 8 threads. The same desk in both; only the lamps differ (the tube is lit only in the second).

To be honest about the paper: it glows more violet than a real optical brightener does. The lamp's own visible violet lines reflect off the paper too, and I haven't taken them out.

## The idea behind these four pages

The next four features (this one, [Lamps with real spectra](Feature-Lamps-with-real-spectra), [Metamerism](Feature-Metamerism) and [Absorption and mixing paints](Feature-Absorption-and-mixing-paints)) share one change, so I explain it once here.

My renderer works in red, green and blue. For these effects it needs wavelengths. So when a scene uses any of the new words, each camera path carries one wavelength. It is the hero wavelength from [Dispersion](Feature-Dispersion), but now it is picked at the camera, not at the glass. I fold a reference white (a 6504 K blackbody) into the path's weight, so every plain RGB colour, light and sky still averages to exactly what it was. A plain RGB colour becomes a smooth reflectance curve at that wavelength: three overlapping bands, exact for colours inside sRGB.

Scenes without the new words render byte for byte as before. I checked that on 12 old scenes.

It has a price: a single wavelength per path adds colour noise. So these scenes use fixed sampling and more samples. They are path tracing only. The Whitted renderer and the photon [caustics](Feature-Caustics) just use each lamp's RGB colour, and the caustic map is switched off in such scenes.

## How it works

Light that reaches a dye is either reflected by the surface under it, or taken in by the dye and given back at a longer wavelength. My paths run backwards, from the camera towards the lights. So a path at a green wavelength that picks the dye goes on at a shorter wavelength the dye took in, ultraviolet or blue, and looks for light there. The dye takes in everything shorter than its edge. What comes out is a band around the emission wavelength, and it always comes out longer, so with less energy: the light is scaled by the wavelength in over the wavelength out. This is Andrew Glassner's re-radiation model (1994), with a smooth bump in place of measured dye data.

## In the scene file

```
begin_material
  color 1 1 1
  fluorescence 470 520 0.9 40   # absorb below 470 nm, emit around 520 nm, yield 0.9, width 40 nm
end_material

begin_light
  spectrum blacklight           # 365 nm plus the mercury lines
  ...
end_light
```

The yield and the width are optional. The desk uses a yellow highlighter (`470 520 0.9 40`), an orange-pink one (`560 595 0.8 45`), an optical brightener in the paper (`390 440 0.8 50`) and a calcite-like rock (`380 615 0.5 60`). The ink has no dye, so it stays dark.

To be honest, it is a simple model. It works only on plain diffuse surfaces, not on metal, plastic coats or hair. And one absorb edge can't make a real pink dye, which takes in green but lets blue through.

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/make_spectral.py"><code>make_spectral.py</code></a> writes the scenes, and <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/spectral_sheet.sh"><code>spectral_sheet.sh</code></a> renders them. The code is <a href="https://github.com/perplexistential/Verdigray/blob/main/src/spectral.h"><code>src/spectral.h</code></a>.

---
[← From Blender](Feature-From-Blender) · [All features](Features) · [Lamps with real spectra →](Feature-Lamps-with-real-spectra)
