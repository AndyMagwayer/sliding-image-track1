# sliding-image-track1

Browser prototype. Source: [index.html](index.html), [main.css](main.css).

## Crop and position are controlled separately

[`main.css`](main.css) gives each image a `40vmin` by `56vmin` frame. `object-fit: cover` fills that frame while `object-position: 100% center` anchors the crop to the right edge. For a subject that is cut off, adjust its object position before changing the frame size for the whole strip.
