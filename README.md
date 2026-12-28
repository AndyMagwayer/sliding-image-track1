# sliding-image-track1

Source: [entry page](index.html).

## Distinguish cropping from track translation

[main.css](main.css) sets the individual image crop to `object-fit: cover` and `object-position: 100% center`, independently of the track's `transform: translate(0%, -50%)`. In a static test fixture compare `object-position: 0% center` and `100% center` on one image while leaving the track unchanged. A shifted crop is not movement of the gallery strip; future drag behavior should manage both deliberately.
