# sliding-image-track1

Source: [entry page](index.html).

## Check credit text against an actual toggled menu state

[main.css](main.css) has a `body.menu-toggled > .meta-link > span` selector that switches the credit text from white to dark. The checked-in markup does not apply that body class and supplies no menu script. If placing the track inside a light menu, update that state explicitly and test credit text contrast in each state rather than assuming the selector itself switches themes.
