# sliding-image-track1

Source: [entry page](index.html).


## Keep selection suppression local to the moving strip

[main.css](main.css) sets `user-select: none` only on `#image-track`, not the fixed `.meta-link` controls. The image elements also set `draggable="false"` in [index.html](index.html). If adapting the track for pointer gestures, retain the scope of these choices rather than disabling selection for the entire document; verify that the neighboring credit text still remains selectable in a preview.
