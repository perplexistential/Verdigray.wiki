# Verdigray

<p align="center"><a href="video/daves_eye_showcase_1080p.mp4"><img src="images/2026/daves_eye_showcase_720p.webp" width="100%" alt="Dave's eye: a floating eyeball among mirror shards and a green pyramid, a rainbow on the stone floor, the camera orbiting once (looping preview; click for the 1080p video)"></a></p>

*In this loop of Dave's eye I show off path tracing under a studio HDRI, a glass cornea, subsurface scattering, clearcoat and soft plastic, thin-film iridescence, a prism's rainbow (dispersion through photon-mapped caustics), a bumped stone floor, bloom and glare, depth of field with hexagonal bokeh, motion blur, vignetting, film grain and chromatic aberration. [Watch it in 1080p](video/daves_eye_showcase_1080p.mp4) (10 s, 23 MB).*

<table>
<tr>
<td align="center" width="33%"><a href="images/2026/marble_bust_hero.png"><img src="images/2026/marble_bust_hero.png" width="300" alt="marble bust"></a><br><sub>Marble</sub></td>
<td align="center" width="33%"><a href="images/2026/marble_bust_engraving.png"><img src="images/2026/marble_bust_engraving.png" width="300" alt="marble bust as a copperplate engraving"></a><br><sub>Engraved</sub></td>
<td align="center" width="33%"><a href="images/2026/marble_bust_stipple.png"><img src="images/2026/marble_bust_stipple.png" width="300" alt="marble bust, stippled"></a><br><sub>Stippled</sub></td>
</tr>
</table>

*One scanned statue (Aphrodite), three ways: all from the same ray tracer. See [The marble bust](Feature-The-marble-bust).*

Verdigray began in 2007 as a grad-school ray tracer (an Advanced Computer Graphics course project) and is now a fast, multi-threaded one. **The goal of the raytracer is making art**: its signature is the *copperplate engraving* look, where hatching lines follow Leister's 1994 paper "Computer Generated Copper Plates". The code is at [github.com/perplexistential/Verdigray](https://github.com/perplexistential/Verdigray).

**New here? Start with [Features](Features):** the story of the ray tracer, one feature at a time, from the 2007 college version (rays, lighting, shadows, glass) to everything added in 2026. The rest of the wiki is a browsable gallery of what it makes. Pick a page below, or use the sidebar.

<table>
<tr>
<td align="center" width="33%"><a href="Features"><img src="images/thumbs/features.png" alt="Features"></a><br><b><a href="Features">Features</a></b><br>The story, feature by feature: 48 short pages, 2007 college to 2026.</td>
<td align="center" width="33%"><a href="New-renders-2026"><img src="images/thumbs/new.png" alt="New renders (2026)"></a><br><b><a href="New-renders-2026">New renders (2026)</a></b><br>Six scenes from <code>make gallery-render</code>, with render times.</td>
<td align="center" width="33%"><a href="Copper-looks"><img src="images/thumbs/copper.png" alt="Copper looks"></a><br><b><a href="Copper-looks">Copper looks</a></b><br>Six ink-and-paper colour schemes, and how to set them.</td>
</tr>
<tr>
<td align="center" width="33%"><a href="Copperplate-engraving-Leister"><img src="images/thumbs/leister.png" alt="Copperplate engraving (Leister)"></a><br><b><a href="Copperplate-engraving-Leister">Copperplate engraving (Leister)</a></b><br>What it is, the check against the paper, before and after the fix.</td>
<td align="center" width="33%"><a href="Historic-gallery-2007"><img src="images/thumbs/historic.png" alt="Historic gallery (2007)"></a><br><b><a href="Historic-gallery-2007">Historic gallery (2007)</a></b><br>All 147 renders from the original project, in 8 topics.</td>
<td align="center" width="33%"><a href="Speed"><img src="images/thumbs/speed.png" alt="Speed"></a><br><b><a href="Speed">Speed</a></b><br>Before and after timings: up to 31x on threads and sampling, 260x on a heavy scene.</td>
</tr>
</table>
