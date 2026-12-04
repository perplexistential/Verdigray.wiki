# From Blender

`2026` · feature 40 of 42 · [← The cheetah](Feature-The-cheetah) · [All features](Features) · [Dave's eye in the mirrors →](Feature-Daves-eye-in-the-mirrors)

I wanted to lay a scene out in Blender and render it in my own renderer, so I wrote an exporter. This is one test room twice: Blender's Cycles on the left, my renderer on the right, from the exported files.

<p align="center"><a href="images/2026/blender-bridge.png"><img src="images/2026/blender-bridge.png" width="900" alt="Two renders of the same room side by side, Blender Cycles on the left and Verdigray on the right: a plank floor, a red wall, a green wall, a window onto a sky, a floor lamp, a glossy blue sphere, a glass ball, a gold monkey head on a studded block and a small glowing cube. The layout and materials match; the right picture has deeper shadows and stronger colours."></a><br><sub>960 x 640, 64 samples, denoised: Cycles 131 s, mine 245 s, on a shared 8-thread laptop with other work running.</sub></p>

## One command

```sh
flatpak run --command=/app/blender/blender org.blender.Blender -b room.blend --python tools/blender/export_verdigray.py -- out/room
```

It runs Blender without opening a window and writes a scene file, the meshes, the textures and the sky. Then I render from inside that folder:

```sh
cd out/room && ../../mray < scene.ray | magick - -flip ../room.png
```

## What comes across

The camera with its depth of field, the meshes, the lights (point, spot, area and sun), the sky picture around the scene, and Blender's main material: colour and image textures, roughness, metal, glass, glow, [clearcoat and sheen](Feature-Clearcoat-sheen-and-soft-plastics) and normal maps. For the structure and the unit conversions I followed the <a href="https://github.com/mitsuba-renderer/mitsuba-blender">Mitsuba 3 Blender add-on</a>.

## What doesn't, yet

Materials built from node graphs and procedural textures don't come across (a shader I don't know turns grey, with a warning), and neither do hair, particles, volumes or animation. The pictures are not identical: my [filmic tone curve](Feature-Path-tracing-and-filmic-tone) has more contrast than Blender's, so my shadows are deeper and my colours stronger.

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/blender/export_verdigray.py"><code>export_verdigray.py</code></a> is the exporter, and <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/blender/make_test_room.py"><code>make_test_room.py</code></a> builds the test room. The full list of what is supported is in the <a href="https://github.com/perplexistential/Verdigray/blob/main/README.md#from-blender">README</a>.

---
[← The cheetah](Feature-The-cheetah) · [All features](Features) · [Dave's eye in the mirrors →](Feature-Daves-eye-in-the-mirrors)
