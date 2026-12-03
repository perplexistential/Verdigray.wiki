# Dispersion

`2026` · feature 32 of 34 · [← Bloom and glare](Feature-Bloom-and-glare) · [All features](Features) · [Dave's eye in the mirrors →](Feature-Daves-eye-in-the-mirrors)

Glass bends violet light a little more than red. Usually you can't see it, but a prism shows it off: white light goes in and comes out as a rainbow. Until now my glass bent every colour by the same amount. Now it can split light by wavelength, both in the path tracer and in the [caustic](Feature-Caustics) photons it throws onto the table.

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2026/dispersion-prism.png"><img src="images/2026/dispersion-prism.png" width="800" alt="A triangular glass prism on a grey table. A white beam from a slit in a black card runs along the table into the prism, and two long rainbow bands fan out of it across the table, violet on one edge and red on the other."></a><br><sub>A dense flint prism (SF11-like: index 1.785, Abbe number 25.7). One small lamp shines through a slit in a black card; the prism bends the beam about 65 degrees and spreads it into a rainbow fan. 960x720, 18 s on 8 threads, of which the photon map takes 1.6 s.</sub></td>
</tr>
</table>

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/2026/dispersion-gem.png"><img src="images/2026/dispersion-gem.png" width="400" alt="A round brilliant-cut gem, table up, on black. Its facets flash with spots of red, orange, green and blue among white reflections."></a><br><sub>A brilliant-cut gem under the studio light: the coloured flashes are its "fire". 17 s.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/2026/dispersion-wine.png"><img src="images/2026/dispersion-wine.png" width="400" alt="The glass of red wine from the Caustics page, with dispersion on. Its overlapping shadows and red caustics look almost the same; the white arcs at their edges are a little softer."></a><br><sub>The caustics wine glass with dispersion on. 46 s.</sub></td>
</tr>
</table>

To be honest about the gem: it has diamond's index (2.42), but I gave it an Abbe number of 20, where a real diamond's is about 55. That is more than twice the spread of a real diamond, so the fire shows up at this size. The prism and the wine glass use real values. With real glass and water (Abbe numbers 45 and 55), the wine glass only softens the white arcs of its caustic a little. I kept it that way, because that is how real glass behaves.

## How it works

How much glass spreads colours is given by one number from glass catalogues, the **Abbe number**. Window glass is about 60, dense flint about 25, diamond and water about 55, and the lower the number, the wider the rainbow. From the glass's usual index and its Abbe number I fit Cauchy's formula, n = A + B / λ², which gives the index at every wavelength.

My renderer works in red, green and blue, not in wavelengths. So a ray stays plain RGB until it first goes through dispersive glass. There it picks a single wavelength: its colour becomes that wavelength's colour, and every dispersive surface it meets after that bends it by that wavelength's index. This is the "hero wavelength" idea of Alexander Wilkie and his co-authors (EGSR 2014), cut down to one wavelength at the glass, the way pbrt-v4 handles dispersive glass. The wavelength colours come from Chris Wyman, Peter-Pike Sloan and Peter Shirley's simple formulas for the CIE colour-matching curves (JCGT 2013), balanced so that white light stays white on average. Photons for the caustic map do the same thing, so their caustics split into rainbows too.

Each photon now carries one pure colour instead of white, so the caustic map needs more of them to look smooth. The wine glass uses twice as many photons as before.

## In the scene file

```
begin_material
  ...
  refract_extinct .99 .99 .99
  refract_index 1.785     # the index at 587.6 nm (yellow)
  dispersion 25.7         # the Abbe number (0 or no line = off)
end_material
```

It works only with path tracing; the Whitted renderer ignores it. Scenes without `dispersion` render exactly as before.

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/make_dispersion.py"><code>make_dispersion.py</code></a> writes the prism, the gem and the three scenes, and <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/dispersion_sheet.sh"><code>dispersion_sheet.sh</code></a> renders them. The code is <a href="https://github.com/perplexistential/Verdigray/blob/main/src/spectrum.h"><code>src/spectrum.h</code></a>.

---
[← Bloom and glare](Feature-Bloom-and-glare) · [All features](Features) · [Dave's eye in the mirrors →](Feature-Daves-eye-in-the-mirrors)
