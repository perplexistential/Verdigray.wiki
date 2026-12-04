# Movies

`2026` · feature 19 of 42 · [← Render the gallery in one command](Feature-Render-the-gallery) · [All features](Features) · [OBJ meshes →](Feature-OBJ-meshes)

A normal scene file plus a short list of keyframes becomes a movie. This one is Leister's cross-hatched sphere with a light circling it: the lines stay put in the world while the ink thickens, thins and swings round.

<a href="images/2026/movie_copper_orbit.mp4"><img src="images/2026/movie_copper_orbit.gif" width="480" alt="the copper orbit movie, looping"></a>
<br><sub>The copper orbit, 5 s at 24 fps (shown here at 12 fps, 480 px). Click for the full 640 x 400 mp4.</sub>

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2026/movie_copper_orbit_still.png"><img src="images/2026/movie_copper_orbit_still.png" width="400" alt="One frame of the movie, a still from the same scene."></a><br><sub>One frame of the movie, a still from the same scene.</sub></td>
</tr>
</table>

## How it works

The scene has a `begin_animation` block with *tracks*: a named number that moves between keyframes, eased in and out. Anywhere in the scene, a `{expression}` in curly braces is worked out for each frame from the track names, the time `t` and ordinary maths. `movie.py` renders every frame (with a fixed random seed so frames don't flicker), then ffmpeg joins them into an mp4. Needs `ffmpeg` and `magick`.

## In the scene file

```
begin_animation
  duration 5
  fps 24
  track angle                 # a number that changes over time
    key 0   -40  ease_in_out
    key 5   320
  end_track
end_animation

begin_light
  position {7*sin(rad(angle))} {lift} {7*cos(rad(angle))}
  color 1 1 1
end_light
```

Run it with `make movie` or `./movie.py scenes/movie_copper_orbit.ray [--frames N] [--still SECONDS]`. Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/movie_copper_orbit.ray"><code>movie_copper_orbit.ray</code></a>.

---
[← Render the gallery in one command](Feature-Render-the-gallery) · [All features](Features) · [OBJ meshes →](Feature-OBJ-meshes)
