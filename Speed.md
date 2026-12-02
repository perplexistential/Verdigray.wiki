# Speed

Back to [Home](Home).

In 2007 a 256-sample-per-pixel desert render took 20.2 hours on one thread. In 2026 the tracer got three speed-ups, each checked by comparing the images pixel for pixel or by eye. All times are wall-clock seconds on one 8-core desktop CPU.

1. **Threads, RNG and compiler flags.** glibc's `rand()` takes a global lock per sample, so 8 threads were *slower* than 1 on small scenes. A per-thread random generator, 16x16 pixel tiles on a work queue and `-O3 -march=native -flto` fixed that. `--seed` makes renders reproducible at any thread count.
2. **Adaptive supersampling.** A few samples per pixel first; the full n x n only where samples or neighbours differ. `--sampling fixed` brings back the old behaviour. 3-24% of pixels end up fully sampled.
3. **Space partitioning.** One accelerator interface with three backends: `brute` (the original loop), `bvh` (our own SAH-built bounding volume hierarchy) and `embree` (Intel Embree 4, the default; the build falls back to `bvh` if Embree is not installed). `--accel brute|bvh|embree`.

## Threads, RNG and sampling

Seconds, "1 thread / 8 threads", cumulative per step:

| step | part2 400px | ass3_original 200px | ass4_refract 500px | desert_1 300px | ass4_texture 200px |
|---|---|---|---|---|---|
| baseline (rand()) | 1.23 / 2.49 | 0.34 / 0.61 | 6.00 / 3.87 | 4.76 / 2.28 | 0.88 / 1.12 |
| + per-thread RNG | 1.10 / 0.24 | 0.35 / 0.07 | 6.39 / 1.95 | 4.99 / 1.53 | 0.88 / 0.37 |
| + `-O3 -march=native -flto` | 1.07 / 0.23 | 0.27 / 0.06 | 5.92 / 1.78 | 4.41 / 1.46 | 0.72 / 0.34 |
| + tiles on a work queue | 0.86 / 0.21 | 0.26 / 0.06 | 5.13 / 1.62 | 4.18 / 1.38 | 0.67 / 0.34 |
| + adaptive sampling | 0.30 / 0.08 | 0.12 / 0.03 | 2.61 / 0.81 | 2.88 / 0.82 | 0.50 / 0.24 |

At 8 threads, baseline to final: part2 **31x**, ass3_original 20x, ass4_refract 4.8x, desert_1 2.8x, ass4_texture 4.7x. Single runs; the last row was timed before a review fix and the box was not perfectly quiet.

## Space partitioning (BVH and Embree)

Seconds, all cores. "base" is the tracer before this step (after the threading work). Images from all three backends are pixel-identical to base on every scene.

| scene | base | brute | bvh | embree |
|---|---|---|---|---|
| part2 | 0.13 | 0.11 | 0.11 | 0.11 |
| ass3_original | 0.04 | 0.04 | 0.04 | 0.04 |
| ass4_refract | 0.88 | 0.38 | 0.35 | 0.45 |
| desert_1 | 0.84 | 0.43 | 0.30 | 0.37 |
| ass4_texture | 0.24 | 0.22 | 0.21 | 0.22 |
| tone_shading | 0.11 | 0.08 | 0.07 | 0.08 |
| heavy_field (4100 faces) | **92.66** | 21.37 | **0.37** | **0.35** |

On the heavy scene the BVH is about **260x** faster than the original loop (322 s on one thread to 0.6 s). On small scenes Embree is no faster than our own BVH (sometimes about 20% slower), because every candidate hit is re-checked in double precision to stay pixel-exact; it wins from roughly 80k triangles.

Source notes: render timings are from the 2026-12-01 speed work; see also [New renders (2026)](New-renders-2026) for current render times of the gallery scenes.
