# Leister check and fixes

`2026` · feature 16 of 46 · [← Speed: threads, adaptive sampling, BVH](Feature-Speed) · [All features](Features) · [Copper colours →](Feature-Copper-colours)

In 2026 the engraving code was checked against the equations of Leister's paper. It was mostly right, with four deviations, and the fix made the cross-hatch (lines crossing in two directions) work for the first time.

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/leister/crosshatch-after.png"><img src="images/leister/crosshatch-after.png" width="400" alt="After the fix: a cross-hatched sphere, two families of lines (Leister's Fig. 2(4))."></a><br><sub>After the fix: a cross-hatched sphere, two families of lines (Leister's Fig. 2(4)).</sub></td>
<td valign="top" align="center" width="50%"><a href="images/leister/leister-fix-side-by-side.png"><img src="images/leister/leister-fix-side-by-side.png" width="300" alt="Before (left) and after (right) the fix, four scenes. The bottom row is the cross-hatch."></a><br><sub>Before (left) and after (right) the fix, four scenes. The bottom row is the cross-hatch.</sub></td>
</tr>
</table>

## How it works

The deviations: a depth-ring term that was always on and tinted every hatch; the sawtooth was wrong for negative plane distances; the union of two laminae (Leister's Eq. 4) was wrong, which broke the cross-hatch trick; and the tone term was added once per lamina instead of once. Most of the "wild" look of the old renders was the scene's *parameters*, though: lines too far apart, and planes facing the camera so they made ovals. The recipe: one lamina per object, line spacing about a fifteenth of the object's width, plane normals at right angles to the view.

The cross-hatch is the union (Eq. 4) of two sawtooths with `c` of 1 and −1: paper only where *both* are light.

## In the scene file

```
begin_hatch
  hb 0.2
  hf 0.8
  begin_lamina
    a 1
    e 5.893 5.893 0 0
    c 1.0
    d 0.0
  end_lamina
  begin_lamina
    a 1
    e 5.893 -5.893 0 0
    c -1.0        # c = -1 on the second: crossed lines
    d 0.0
  end_lamina
end_hatch
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/leister_crosshatch.ray"><code>leister_crosshatch.ray</code></a>. The full check, with a before/after table: [Copperplate engraving (Leister)](Copperplate-engraving-Leister) and [`leister-check.md`](https://github.com/perplexistential/Verdigray/blob/main/docs/notes/leister-check.md).

---
[← Speed: threads, adaptive sampling, BVH](Feature-Speed) · [All features](Features) · [Copper colours →](Feature-Copper-colours)
