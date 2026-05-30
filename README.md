# Relationshapez: Cantor Fractal

This project is a single-file HTML explorer for the Cantor fractal. It is designed for mobile-friendly classroom use with a minimal interface and the GW buff and blue color scheme.

The live version will be available at:

https://relationshapez.github.io/cantor_fractal/

## Files

- `index.html` — the Cantor fractal explorer.
- `README.md` — this documentation file.

## How to Use

Open `index.html` in a web browser.

Use **Max** to choose the largest stage displayed. The current limit is 18 stages. At stage 0, the top row is a solid interval from 0 to 1. Each row below it shows the next stage of the Cantor construction, where the middle third of each remaining interval has been removed.

Use **Animate** to step through the construction automatically. Use **Pause** to stop the animation.

Use the arrow buttons to move backward or forward by one stage when the animation is paused.

Use **Speed** to control the animation speed. At the slowest speed, the explorer highlights the middle thirds before removing them.

The drawing area is vertically scrollable so that higher stages can be inspected. You can also drag to pan and use trackpad, mouse-wheel, or pinch gestures to zoom. The top of the drawing area shows the approximate horizontal coordinate range currently visible in both base 10 and base 3, which makes it easier to know which part of the interval you are inspecting. Zooming is especially helpful at high stages, when some intervals become smaller than a screen pixel at the default scale.

Use **Reset** to return to stage 0 and reset the zoom and pan view. Changing stages or resuming the animation does not reset the zoom or pan view.

## Classroom Notes

The Cantor fractal begins with the interval from 0 to 1. At each stage, remove the open middle third from every interval that remains. The first few stages are:

- Stage 0: one interval.
- Stage 1: two intervals.
- Stage 2: four intervals.
- Stage 3: eight intervals.

In general, stage `n` contains `2^n` intervals, each of length `1/3^n`.

## Performance Notes

The number of visible intervals grows quickly. Stage `n` contains `2^n` intervals, so stage 18 contains 262,144 intervals in the final row. Because this explorer draws every row from stage 0 through the selected maximum, the total number of intervals drawn through stage `n` is:

```text
1 + 2 + 4 + ... + 2^n = 2^(n+1) - 1
```

At stage 18, that is 524,287 total intervals across the displayed rows. This is useful for exploration, but it can be demanding on mobile devices. If the page feels slow, reduce **Max**, pause the animation, or zoom into a smaller region before inspecting the highest stages.

The zoom range is intentionally capped at the point where the visible horizontal range approximately matches the length of one smallest interval from the selected maximum stage. In other words, if **Max** is 18, the deepest zoom shows a horizontal span of about `1/3^18`. This allows a final-stage interval to fill the display without zooming beyond the resolution of the currently selected construction.

## License

Copyright (c) 2026 Alan Miller.

This project is released under the **MIT License**.

See the [`LICENSE`](LICENSE) file for the full license text.
