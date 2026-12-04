# Depth of field

`2026` · feature 22 of 39 · [← Soft shadows (area lights)](Feature-Soft-shadows) · [All features](Features) · [Subsurface scattering →](Feature-Subsurface-scattering)

Photographers blur the foreground and background to pull the eye to the subject. A lens with an aperture does it here too. The far points of light turn into soft discs (bokeh), and with `aperture_blades 6` the discs become hexagons.

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2026/depth-of-field.png"><img src="images/2026/depth-of-field.png" width="500" alt="Top: plain (pinhole camera) and with a lens. Bottom: the same, engraved."></a><br><sub>Top: plain (pinhole camera) and with a lens. Bottom: the same, engraved.</sub></td>
</tr>
</table>

## How it works

A thin-lens camera. The pinhole ray is replaced by rays that start from random points on the lens disc and aim at the point where the pinhole ray would be in focus (`focus_distance` away). Things at that distance stay sharp; the farther from it, the more the rays disagree and the blurrier it gets. Bigger `aperture` means blurrier. It needs plenty of samples (`n 12` in the demo).

## In the scene file

```
begin_view
  ...
  n 12
  aperture        0.22     # lens radius; leave out for a pinhole camera
  focus_distance  18.6     # what is sharp
  aperture_blades 6        # hexagonal bokeh
end_view
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/depth_of_field.ray"><code>depth_of_field.ray</code></a>. In a movie, `aperture` and `focus_distance` can be tracks, so a focus pull is an animation.

---
[← Soft shadows (area lights)](Feature-Soft-shadows) · [All features](Features) · [Subsurface scattering →](Feature-Subsurface-scattering)
