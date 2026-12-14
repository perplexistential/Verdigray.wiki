# Bloom and glare

`2026` · feature 31 of 49 · [← Clearcoat, sheen and soft plastics](Feature-Clearcoat-sheen-and-soft-plastics) · [All features](Features) · [Dispersion →](Feature-Dispersion)

In [Dave's eye in the mirrors](Feature-Daves-eye-in-the-mirrors) I loved one glow: the lamp reflected there is square, yet it has a soft, geometric roundness around it. That glow was originally a Phong trick. It was the [Phong highlight](Feature-Phong-lighting-and-shading) of the polished floor, seen in the bottom mirror, so only a surface set up that way could have it. Now it's a real effect: anything bright enough glows, in any scene.

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2026/bloom.png"><img src="images/2026/bloom.png" width="800" alt="Dave's eye in the mirrors, three times. Left: with the Phong highlight of the floor and mirrors switched off, the reflected lamp is a bare white shape with hard edges. Middle: with bloom, the lamp has a soft round blue-white halo. Right: with glare added, spikes of light fan out from the lamp, and a green star shines from the tip of the pyramid in the left mirror."></a><br><sub>Left: bloom off, a bare lamp. Middle: bloom. Right: bloom and glare. Re-rendered with my traced renderer, which only draws glare streaks through a lens or an aperture. This scene has neither, so the right panel matches the middle one.</sub></td>
</tr>
</table>

## How it works

A camera or an eye never keeps a very bright light inside its own outline. Some of it scatters on the way in and spills onto its surroundings. I imitate that after the picture is rendered and denoised, while its brightness values are still unclipped, and before the tone curve turns them into screen colours.

- **Bloom** takes only the light above a threshold, blurs it five times, from narrow to wide, and adds the average back. The narrow blurs make a tight bright core and the wide ones a long soft skirt, so even a square lamp ends up with a round halo (a sum of widening blurs, as Jorge Jimenez showed for *Call of Duty: Advanced Warfare*, SIGGRAPH 2014).
- **Glare** is the star you see in photos of lamps, made by the blades of a camera's aperture. I smear the same bright light in 4, 6 or 8 directions, each smear fading with distance (Masaki Kawase's light streaks, GDC 2003).

The spikes look most like stars on small bright points, such as the tip of that green pyramid. Off a large lamp they come out as broad soft beams.

## In the scene file

```
bloom 0.4              # strength of the glow (0 = off)
bloom_radius 0.08      # size of the widest blur, as a fraction of the picture's width
bloom_threshold 2      # only light brighter than this glows
glare 0.35             # strength of the star spikes (0 = off)
glare_streaks 6        # 4, 6 or 8
```

The same settings work from the command line (`--bloom`, `--bloom-radius`, `--bloom-threshold`, `--glare`, `--glare-streaks`). The old Whitted renderer's colours stop at white, so there I set the threshold below 1. Without these words, scenes render as before.

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/bloom_sheet.sh"><code>bloom_sheet.sh</code></a> renders the three panels from <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/daves_eye.ray"><code>daves_eye.ray</code></a>; the code is <a href="https://github.com/perplexistential/Verdigray/blob/main/src/bloom.cc"><code>src/bloom.cc</code></a>.

---
[← Clearcoat, sheen and soft plastics](Feature-Clearcoat-sheen-and-soft-plastics) · [All features](Features) · [Dispersion →](Feature-Dispersion)
