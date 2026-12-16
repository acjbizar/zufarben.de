# [Zufärben](https://zufarben.de/)

Website + domain name, 2016. Hommage to Gerhard Richter. Inspired by creative coding.

![Screenshot.](https://netplasticism.com/images/screenshot-1024x768-567.jpg)

## Implementation

The artwork is self-contained in `www/index.html`, with 64 independent color cells arranged in an 8 × 8 grid. Each cell waits for a uniformly random 0–60 seconds and then transitions to an independently sampled 24-bit RGB color over a uniformly random 0.5–3.5 seconds, using quadratic ease-out. Startup samples the stationary renewal-process phase (length-weighted interval, uniformly sampled age), so the expected activity is approximately four simultaneously changing cells and two transition starts per second from the beginning.

One requestAnimationFrame loop (timer fallback) advances a fixed collection of cell states using elapsed time. Resizing changes geometry only, not the colors or clocks. Hidden documents pause and resume without catching up; exceptionally long frame gaps are capped at 250 ms of active animation time to avoid bursts after a stall. No external animation libraries, Canvas caches, accumulating tweens or analytics are required. There is no click interaction.
