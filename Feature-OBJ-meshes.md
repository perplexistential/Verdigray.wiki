# OBJ meshes

`2026` · feature 20 of 31 · [← Movies](Feature-Movies) · [All features](Features) · [Soft shadows (area lights) →](Feature-Soft-shadows)

Until 2026 every object was a sphere or a hand-written polygon list. Now a scene can load a standard `.obj` model, so scanned statues and anything from a 3D package can be rendered, or engraved.

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2026/marble-bust-first.png"><img src="images/2026/marble-bust-first.png" width="500" alt="The first render of the bust: matte marble, one soft light."></a><br><sub>The first render of the bust: matte marble, one soft light.</sub></td>
</tr>
</table>

## How it works

The loader (tinyobjloader) reads the triangles; the scene scales, centres, turns and moves them. 250,000 triangles load in about 0.25 s and render quickly because of the [BVH](Feature-Speed). With `smooth 1` the shading is smoothed across triangle edges, so the marble looks round and not faceted. The mesh takes a material like any other object, so a mesh can be engraved, stippled or glowing.

## In the scene file

```
begin_mesh
  file "../models/aphrodite.obj"
  scale 0.04
  recenter
  rotate 180 0 0
  smooth 1
  begin_material
    color .93 .92 .89
    phong 6
  end_material
end_mesh
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/marble_bust.ray"><code>marble_bust.ray</code></a>.

**Credit.** The bust is a marble Roman copy of Praxiteles' Aphrodite (2nd century), in the Usher Gallery, Lincoln, scanned in 2013 and published by Three D Scans ([threedscans.com/lincoln/aphrodite](https://threedscans.com/lincoln/aphrodite/)), an archive started by Oliver Laric. The scan has no per-model licence text, so the model is not in the repo: `make fetch-models` downloads it and thins it to 250,000 triangles.

---
[← Movies](Feature-Movies) · [All features](Features) · [Soft shadows (area lights) →](Feature-Soft-shadows)
