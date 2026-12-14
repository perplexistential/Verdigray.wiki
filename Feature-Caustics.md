# Caustics

`2026` · feature 28 of 49 · [← Penumbra showcase](Feature-Penumbra-showcase) · [All features](Features) · [Studio and sky lighting →](Feature-Studio-and-sky-lighting)

Glass and wine bend light. A glass of red wine works like a lens: inside its shadow on the cloth, it gathers the lamp's light into a bright, red-tinted patch. That patch is a caustic. Here two lamps throw two shadows that overlap like a Venn diagram, and each one holds its own red light.

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2026/caustics.png"><img src="images/2026/caustics.png" width="600" alt="A glass of red wine on a pale cloth, lit by two warm lamps behind it. Its two shadows overlap. Bottom: two smaller renders of the same scene."></a><br><sub>Top: the hero render, 960x720. Re-rendered with traced caustics. I no longer use <code>caustic_photons</code> here, so both bottom panels have caustics on, whatever their labels say.</sub></td>
</tr>
</table>

## How it works

A [path tracer](Feature-Path-tracing-and-filmic-tone) starts its rays at the camera. To find a caustic, a ray from the cloth would have to bounce through the glass and the wine and happen to hit a small lamp. That almost never happens, so all you get is speckle. A **caustic photon map** (Henrik Wann Jensen, 1996) works from the other end. Before rendering, millions of "photons" leave the lamps aimed at the glass, bend through the glass and the wine, and are stored where they land on the cloth. When the camera looks at the cloth, the photons nearest the point say how much focused light arrived there. The path tracer then stops looking for that same light itself, so it is not counted twice.

The red comes from the wine itself: on its way through, the wine absorbs green and blue (Beer's law, the existing `refract_extinct` line). Caustics work only with path tracing. Not done: fog does not touch the photons.

## In the scene file

```
caustic_photons 12000000   # photons sent from the lamps; 0 (the default) = off
caustic_k 100              # photons averaged at each point
caustic_radius 0.06        # how far to look for them (scene units)
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/caustics_wine.ray"><code>caustics_wine.ray</code></a>; the code is <a href="https://github.com/perplexistential/Verdigray/blob/main/src/photon.cc"><code>src/photon.cc</code></a>.

---
[← Penumbra showcase](Feature-Penumbra-showcase) · [All features](Features) · [Studio and sky lighting →](Feature-Studio-and-sky-lighting)
