# Fog

`2026` · feature 26 of 36 · [← Path tracing and filmic tone](Feature-Path-tracing-and-filmic-tone) · [All features](Features) · [Penumbra showcase →](Feature-Penumbra-showcase)

Air is not empty. A little haze fades the far end of a room, tints it, and makes lights glow. Here is the same still life, the [penumbra showcase](Feature-Penumbra-showcase), without fog and with a light warm haze.

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2026/fog.png"><img src="images/2026/fog.png" width="700" alt="The wine still life. Left: no fog (83 s). Right: fog density 0.015, fog_color 1 0.85 0.6, fog_g 0.5 (116 s)."></a><br><sub>Left: no fog (83 s). Right: <code>fog density 0.015</code>, <code>fog_color 1 0.85 0.6</code>, <code>fog_g 0.5</code> (116 s). Same scene and settings on both sides: 960x720, up to 16 samples per pixel, AgX, denoised, 8 threads.</sub></td>
</tr>
</table>

## How it works

The fog is a haze that fills the scene evenly. A ray can scatter off it at a random distance along its path, so light bounces off the haze as well as off the walls: that is why the ceiling panels glow. Every ray, shadow rays too, is dimmed by exp(−density × distance), so the far side of the table loses light and fades into the fog colour. In this scene one unit is 10 cm, so density 0.015 per unit lets a ray crossing the 20-unit table keep about 74% of its light.

`fog_color` is the colour the fog scatters, written like a material colour. `fog_g` sets which way it scatters: above 0 favours forward, below 0 backward, 0 is even. Fog works only with [path tracing](Feature-Path-tracing-and-filmic-tone); the original ray tracer ignores it. Not done: light shafts, and fog that varies or has a texture.

## In the scene file

```
fog density 0.015        # per scene unit; 0, "fog off" or no line = no fog
fog_color 1 0.85 0.6     # a warm haze
fog_g 0.5                # -0.99 to 0.99
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/penumbra_wine.ray"><code>penumbra_wine.ray</code></a> with the three fog lines added after <code>denoise on</code>; leave them out for the left half. Note that hatching, stippling, edges, tone shading and subsurface probe rays are not dimmed by the fog.

---
[← Path tracing and filmic tone](Feature-Path-tracing-and-filmic-tone) · [All features](Features) · [Penumbra showcase →](Feature-Penumbra-showcase)
