# Iridescence

`2026` · feature 36 of 38 · [← Hair and fur](Feature-Hair-and-fur) · [All features](Features) · [Dave's eye in the mirrors →](Feature-Daves-eye-in-the-mirrors)

Some colours aren't made by pigment at all. A soap bubble is clear water, and an oil slick is clear oil on a dark puddle, yet both swirl with rainbows that shift as you move your head. The colour comes from thickness. The film is only a few hundred nanometres thick, about the size of a wavelength of light. Light bounces off its top and off its bottom, and the two reflections overlap. Where they line up, a colour gets stronger. Where they cancel, it disappears. Which colour wins depends on how thick the film is and on the angle you look from. This is called thin-film interference. Now my renderer can put such a film on glass, on metal, on plastic and on a clearcoat.

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/2026/iridescence-bubbles.png"><img src="images/2026/iridescence-bubbles.png" width="390" alt="Four soap bubbles floating against a blue sky with white clouds. They are almost clear: the clouds show through them. Swirls of pink, green, blue and gold drift over their surfaces, and each bubble shows a pale rectangular reflection of a window."></a><br><sub>Soap bubbles against the sky: each is one sphere whose thin wall is a film of soapy water, 350 to 600 nm thick, with the thickness swirled by noise. 480x480 on 8 threads: 3 s.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/2026/iridescence-oil.png"><img src="images/2026/iridescence-oil.png" width="390" alt="Two dark mirror-like balls on a wet black floor in front of a bright white wall. The floor is covered in bands of rainbow colour like an oil slick on a puddle. The left ball shows patches of purple, blue and bronze. The right ball has an even pale blue sheen."></a><br><sub>An oil slick on a dark, wet floor, a ball of tempered steel (straw, bronze, purple and blue patches) and a ball of anodised titanium (an even blue). 8 s.</sub></td>
</tr>
<tr>
<td valign="top" align="center" width="50%"><a href="images/2026/iridescence-coat.png"><img src="images/2026/iridescence-coat.png" width="390" alt="Two glossy balls on a grey floor in a photo studio. The left one is magenta where it faces the light, darkening to deep plum. The right one is green and teal, like a beetle's shell."></a><br><sub>A film on the clearcoat: chameleon car paint (magenta) and a beetle shell (green and teal). The colour changes from the middle of each ball to its edge. 8 s.</sub></td>
<td valign="top"></td>
</tr>
</table>

## How it works

**The film.** The obvious way to render this is to trace a few separate wavelengths and add them up. That turns thick or uneven films into speckled colour noise, because the colours change faster than a few samples can follow. I used Belcour and Barla's method instead, from [A Practical Extension to Microfacet Theory for the Modeling of Varying Iridescence](https://doi.org/10.1145/3072959.3073620) (SIGGRAPH 2017). It adds up every reflection inside the film, the one that bounces once, the one that bounces twice and so on, and turns that sum into a colour exactly, with a few cosines and exponentials. A thick film fades smoothly to its average colour, as a real one does.

The film can sit on glass, on plastic or on metal. Metals take a little extra work. My metals are just a colour, so I convert that colour into the metal's complex refractive index using Gulbrandsen's [Artist Friendly Metallic Fresnel](https://jcgt.org/published/0003/04/03/) (2014). This is what makes steel's temper colours come out right: a layer of iron oxide 20 to 60 nm thick goes from straw to bronze to purple to blue, just like on a blade.

I didn't trust my copy of the formulas, so I wrote a slow check that does it the long way: every quarter of a nanometre, with complex numbers, then adds it all up against the eye's colour curves. It caught two mistakes on metals. My version and the slow one now agree to about 2%.

**The soap bubble.** A bubble's wall is far thinner than anything I could build from two spheres, and two spheres would bend the light twice. So I made one sphere with a *thin wall*: the sphere's surface is the film itself. Light that the film doesn't reflect goes straight through without bending. Shadows pass through it too, so a bubble doesn't cast a solid black shadow, and the sky behind it is lit just like the sky around it.

**Where it shows.** A film only shows its colours where it reflects something bright. In my studio photo, with dark walls, the oil slick nearly disappeared. So I added white softboxes, the way a photographer would. The bubbles float in front of a bright sky, because real bubble photos are bright.

Iridescence only works in path tracing.

## In the scene file

```
begin_material                  # a soap bubble
  refract_index 1.33
  refract_extinct 0 0 0
  thin_walled on                # a wall with no inside: light goes straight through
  thin_film 420 1.33            # a film 420 nm thick, of index 1.33 (soapy water)
  thin_film_noise 1.3 0.65      # vary the thickness: noise scale, and by up to 65%
end_material

begin_material                  # tempered steel
  metal iron
  roughness 0.18
  thin_film 40 2.6              # iron oxide
  thin_film_noise 0.7 0.6
end_material

begin_material                  # chameleon car paint: the film goes on the clearcoat
  metal .08 .08 .1
  roughness 0.35
  clearcoat 1
  thin_film 330 2.4
end_material
```

The film goes on the top layer: the clearcoat if there is one, otherwise the metal or plastic, otherwise the glass. Scenes without these words render exactly as before.

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/make_iridescence.py"><code>make_iridescence.py</code></a> writes the three scenes, and <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/iridescence_sheet.sh"><code>iridescence_sheet.sh</code></a> renders them. The code is in <a href="https://github.com/perplexistential/Verdigray/blob/main/src/thin_film.h"><code>src/thin_film.h</code></a>, and the check is <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/thin_film_check.cc"><code>tools/thin_film_check.cc</code></a>.

---
[← Hair and fur](Feature-Hair-and-fur) · [All features](Features) · [Dave's eye in the mirrors →](Feature-Daves-eye-in-the-mirrors)
