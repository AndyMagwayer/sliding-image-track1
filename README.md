# sliding-image-track1

Browser prototype. Source: [index.html](index.html), [main.css](main.css).

## Keep attribution above the viewport crop

[main.css](main.css) clips the page with `overflow: hidden` and puts the attribution controls at fixed bottom offsets, outside the picture strip. In a short embedded viewport, test the credit controls independently of the photo layout; do not hide them to make the visual crop fit.
