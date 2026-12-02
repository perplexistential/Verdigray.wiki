# Supersampling (anti-aliasing)

`2007 (college)` · feature 7 of 27 · [← Glossy (blurred) reflection](Feature-Glossy-reflection) · [All features](Features) · [Motion blur →](Feature-Motion-blur)

With one ray per pixel, edges look like stairs and glossy blur looks like static. Shooting many rays per pixel and averaging them fixes both.

<table>
<tr>
<td valign="top" align="center" width="33%"><a href="images/historic/desert_x1000_01spp.png"><img src="images/historic/desert_x1000_01spp.png" width="300" alt="1 sample per pixel"></a><br><sub>1 sample per pixel</sub></td>
<td valign="top" align="center" width="33%"><a href="images/historic/desert_x1000_16spp.png"><img src="images/historic/desert_x1000_16spp.png" width="300" alt="16 samples per pixel"></a><br><sub>16 samples per pixel</sub></td>
<td valign="top" align="center" width="33%"><a href="images/historic/desert_x1000_256spp_20.2Hours.png"><img src="images/historic/desert_x1000_256spp_20.2Hours.png" width="300" alt="256 samples per pixel: 20.2 hours in 2007"></a><br><sub>256 samples per pixel: 20.2 hours in 2007</sub></td>
</tr>
</table>

Scene: desert.ray, 1000 px wide.

## How it works

Each pixel is cut into an n × n grid. One ray goes through a random point inside each cell (jittered, so there is no regular pattern). The pixel is the average. `n` of 4 means 16 samples per pixel, `n` of 16 means 256. The 256-sample picture above took 20.2 hours on one thread in 2007. In 2026 the work was made adaptive and fast: see [Speed](Feature-Speed).

## In the scene file

```
begin_view
  ...
  n 4          # 4 x 4 = 16 samples per pixel
end_view
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/desert.ray"><code>desert.ray</code></a>. More in the [Historic gallery](Historic-Supersampling-and-motion-blur).

---
[← Glossy (blurred) reflection](Feature-Glossy-reflection) · [All features](Features) · [Motion blur →](Feature-Motion-blur)
