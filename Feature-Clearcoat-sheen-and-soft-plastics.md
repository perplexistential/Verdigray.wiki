# Clearcoat, sheen and soft plastics

`2026` · feature 30 of 32 · [← Studio and sky lighting](Feature-Studio-and-sky-lighting) · [All features](Features) · [Dave's eye in the mirrors →](Feature-Daves-eye-in-the-mirrors)

I'm after a Pixar and Disney look, and the materials in those films are mostly not metal or glass. They're toy plastic, car paint, varnished furniture and velvet cushions. Each one is a surface with a second thin layer on top: a shine over a colour, a coat of lacquer over paint or wood, a soft glow along the edges of cloth. So I gave the path tracer those layers.

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2026/layered-materials.png"><img src="images/2026/layered-materials.png" width="800" alt="Five balls on a grey floor in a photo studio. A matte blue plastic ball; a glossy yellow toy-plastic ball with soft highlights; a deep red car-paint ball with sharp clearcoat reflections of the softboxes over a blurrier red sheen; a wooden ball with grain under a glossy varnish; a crimson velvet ball, dark in the middle and bright at the edges."></a><br><sub>Matte plastic, glossy soft plastic, red car paint, varnished wood, velvet. Lit only by the studio map; 480 px each, 11 to 13 s on 8 threads.</sub></td>
</tr>
</table>

## How it works

The layers follow the Disney "principled" material (Brent Burley's SIGGRAPH 2012 and 2015 course notes) and Blender's Principled BSDF, built on the microfacet code I wrote for the metals.

- **Soft plastic** is a colour under a clear, shiny skin. Light either bounces off the skin (more of it at grazing angles, as Fresnel says, like a window you look at sideways) or goes in and comes back out coloured. What the skin reflects, the colour loses, so a glossy toy doesn't glow at its edges (Ashikhmin and Shirley's coupling, as in the pbrt book).
- **Clearcoat** is a second, thin, sharp shine on top of anything, metal included. The car paint is a rough red metal under a mirror-smooth coat: the blurry red is the paint, and the crisp softbox reflections are the coat. The varnished wood is the same idea over my old wood texture.
- **Sheen** is the soft rim of velvet and cloth. Tiny fibres catch the light when you look along them, so the edges glow and the middle stays dark. It's the "Charlie" sheen from Sony Imageworks (Estevez and Kulla, SIGGRAPH 2017), as Google's Filament and glTF use it.

At every bounce the path tracer picks one layer to follow, choosing each about as often as it reflects light, and blends that with the light it samples directly, so the shiny coats and the soft cloth both come out clean.

Not done: metallic flakes in the paint, a tinted coat, and the small energy correction that keeps very rough plastic from reading a little dark. The old Whitted renderer ignores the layers.

## In the scene file

```
begin_material
  color .95 .62 .06
  plastic                  # colour under a shiny skin
  roughness 0.18           # 0 = mirror-sharp, 1 = very soft
  clearcoat 1              # a thin sharp coat on top (0 to 1)
  clearcoat_roughness 0.03
  sheen 1                  # velvet rim (0 to 1)
  sheen_tint 0.5           # white (0) to the colour's hue (1)
  sheen_roughness 0.5
end_material
```

Materials without these words render exactly as before.

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/make_layered.py"><code>make_layered.py</code></a> writes the five <code>layered_*.ray</code> scenes and <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/layered_sheet.sh"><code>layered_sheet.sh</code></a> renders them; the code is <a href="https://github.com/perplexistential/Verdigray/blob/main/src/principled.h"><code>src/principled.h</code></a>.

---
[← Studio and sky lighting](Feature-Studio-and-sky-lighting) · [All features](Features) · [Dave's eye in the mirrors →](Feature-Daves-eye-in-the-mirrors)
