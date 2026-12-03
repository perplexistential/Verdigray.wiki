# Silhouette edges

`2007 (college)` · feature 13 of 33 · [← Tone shading](Feature-Tone-shading) · [All features](Features) · [Copperplate engraving →](Feature-Copperplate-engraving)

Black lines trace the outline of the spheres and the slabs. With tone shading, it makes a picture look drawn rather than photographed, and the outline is what the copperplate engravings use to keep shapes crisp.

<table>
<tr>
<td valign="top" align="center" width="33%"><a href="images/historic/edges_wrong.png"><img src="images/historic/edges_wrong.png" width="300" alt="A bug along the way: the edge lands on the wrong sphere."></a><br><sub>A bug along the way: the edge lands on the wrong sphere.</sub></td>
<td valign="top" align="center" width="33%"><a href="images/historic/edges_correct.png"><img src="images/historic/edges_correct.png" width="300" alt="Right: a thin black edge on each sphere."></a><br><sub>Right: a thin black edge on each sphere.</sub></td>
<td valign="top" align="center" width="33%"><a href="images/historic/edges_tone_5.png"><img src="images/historic/edges_tone_5.png" width="300" alt="Edges plus tone shading. Scene: tone_shading.ray."></a><br><sub>Edges plus tone shading. Scene: tone_shading.ray.</sub></td>
</tr>
</table>

## How it works

On a sphere, a point is on the silhouette when the surface turns edge-on to the eye: the angle between the view ray and the surface normal is close to 90 degrees. If |ray · normal| is smaller than the edge width, the pixel gets the edge colour. On polygons, the line is drawn along the face's outline. A bigger `edge_width` makes a thicker line.

## In the scene file

```
begin_material
  color .5 .5 1
  phong 5
  edge_color 0 0 0       # black ink
  edge_width 0.03        # optional: line thickness
end_material
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/tone_shading.ray"><code>tone_shading.ray</code></a>. More in the [Historic gallery](Historic-Silhouette-edges).

---
[← Tone shading](Feature-Tone-shading) · [All features](Features) · [Copperplate engraving →](Feature-Copperplate-engraving)
