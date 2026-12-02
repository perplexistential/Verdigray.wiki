# Copperplate engraving

`2007 (college)` · feature 14 of 29 · [← Silhouette edges](Feature-Silhouette-edges) · [All features](Features) · [Speed: threads, adaptive sampling, BVH →](Feature-Speed)

The end point of the course project, and the look the whole project is named for. Light and dark are not shades of grey but *line thickness*: thick ink lines in shadow, thin in the light, like an old engraved print. The lines wrap around the objects in 3D.

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/historic/cp_desert_2.png"><img src="images/historic/cp_desert_2.png" width="400" alt="2007: the desert scene as a copperplate engraving."></a><br><sub>2007: the desert scene as a copperplate engraving.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/new/ass4_refract.png"><img src="images/new/ass4_refract.png" width="400" alt="Today: ass4_refract, with today's renderer, 500 x 500 in 0.4 s."></a><br><sub>Today: ass4_refract, with today's renderer, 500 x 500 in 0.4 s.</sub></td>
</tr>
</table>

## How it works

After Wolfgang Leister's 1994 paper "Computer Generated Copper Plates": each hit point is tested against one or two stacks of parallel planes (*laminae*). Each stack gives a sawtooth wave along the plane's direction; a tone term, which is the shaded brightness, shifts the wave up or down. The heart of it:

    κ = (sawtooth from the planes) + (h − hb) · hf      paper if κ ≥ 0.5, ink otherwise

(h is the shaded brightness, 0 to 1; `hb` and `hf` are the offset and gain of the tone term.) Darker means lower κ, so ink wins more of each period: a thicker line. The planes are fixed in the world, so the lines stay glued to the objects.

## In the scene file

```
begin_material
  color .5 .5 1
  edge_color 0 0 0
  begin_hatch
    hb 1.0               # tone term (h - hb) * hf
    hf 1.0
    begin_lamina
      a 0.4              # line spacing
      e 5 7 5 50         # plane coefficients: the line direction
      c 1.0
      d 1.0
    end_lamina
  end_hatch
end_material
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/ass4_refract.ray"><code>ass4_refract.ray</code></a>, <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/desert_1.ray"><code>desert_1.ray</code></a>. Details: [Copperplate engraving (Leister)](Copperplate-engraving-Leister), the [Historic engravings](Historic-Copperplate-engravings), the [final paper](https://github.com/perplexistential/Verdigray/blob/main/docs/final-paper-ray_traced_copperplate_engravings.pdf) and the [slides](https://github.com/perplexistential/Verdigray/blob/main/docs/presentation/NPR_final_pres.ppt).

*That is the end of the 2007 project. Everything from here on was added in 2026.*

---
[← Silhouette edges](Feature-Silhouette-edges) · [All features](Features) · [Speed: threads, adaptive sampling, BVH →](Feature-Speed)
