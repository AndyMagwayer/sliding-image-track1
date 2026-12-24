# sliding-image-track1

Browser prototype. See [index.html](index.html) for the entry page.

## Estimate the initially visible part of the track

[`main.css`](main.css) places `#image-track` at `left: 50%` and starts it at `translate(0%, -50%)`. Eight images in [`index.html`](index.html), each `40vmin` wide with seven `4vmin` gaps, form a strip spanning `348vmin` before flex shrinkage. Because the page hides overflow, only part of the strip is visible at first. To preview the full set in the static demo, inspect the track's computed dimensions and position before changing individual photos.
