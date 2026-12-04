# Speed: threads, adaptive sampling, BVH

`2026` · feature 15 of 37 · [← Copperplate engraving](Feature-Copperplate-engraving) · [All features](Features) · [Leister check and fixes →](Feature-Leister-check-and-fixes)

The 2007 tracer needed 20 hours for its biggest picture (the 256-sample desert). In 2026 three changes made it much faster, each checked by comparing the images. The renderer makes the same pictures; it just finds them sooner.

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/new/heavy_field_900px.png"><img src="images/new/heavy_field_900px.png" width="500" alt="heavy_field: a 3200-triangle terrain and 100 cubes. 92.7 s before the BVH work, 0.35 s after."></a><br><sub>heavy_field: a 3200-triangle terrain and 100 cubes. 92.7 s before the BVH work, 0.35 s after.</sub></td>
</tr>
</table>

## How it works

1. **Threads and tiles.** The picture is cut into 16 × 16 pixel tiles on a work queue, and all cores take tiles. Each thread has its own random-number generator (the old global `rand()` took a lock on every sample, so 8 threads were *slower* than 1). `--seed` still gives the same image at any thread count.
2. **Adaptive sampling.** Take a few samples per pixel first; take the full n × n only where the samples or the neighbours disagree, which is the edges, shadows and blur. Only 3 to 24% of pixels needed the full count.
3. **BVH and Embree.** A *bounding volume hierarchy* is a tree of boxes: a ray skips every box it misses, so it tests a handful of triangles instead of all 4000. `--accel brute|bvh|embree`; the default is Intel Embree 4 when it is installed.

Seconds on an 8-core desktop, 1 thread / 8 threads:

| scene | before the speed work | after threads, tiles and adaptive sampling |
|---|---|---|
| part2, 400 px | 1.23 / 2.49 | 0.30 / 0.08 (**31x** at 8 threads) |
| desert_1, 300 px | 4.76 / 2.28 | 2.88 / 0.82 |
| ass4_refract, 500 px | 6.00 / 3.87 | 2.61 / 0.81 |

| scene | before BVH | with the BVH |
|---|---|---|
| heavy_field (4100 faces) | 92.66 s | 0.37 s (**about 260x**) |

## In the scene file, and on the command line

Nothing in the scene file: these are renderer flags.

```
./mray --threads 8 --accel embree < scenes/desert_1.ray > out.ppm
./mray --sampling fixed ...        # the old full n x n everywhere
```

All the numbers, caveats and per-step tables: [Speed](Speed).

---
[← Copperplate engraving](Feature-Copperplate-engraving) · [All features](Features) · [Leister check and fixes →](Feature-Leister-check-and-fixes)
