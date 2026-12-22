# Isolated visual checks

All images were captured in a private Xvfb session using a synthetic GTK client and a solid-color desktop. No live desktop content is included. “Before” and “after” in the filenames refer to the installed build and the candidate build unless they follow “window”.

## #321 — Desktop menu at 125% scale

* `321-before.png` — The installed build clips the last row and bottom edge.
* `321-after.png` — The candidate displays all six rows and the complete border.

Both crops use the same screen coordinates. The native window measured 205×196 before and 256×245 after.

## #323 — Rounded corners while a window moves

* `323-before-window-before.png` and `323-before-window-after.png` — Installed build, with the synthetic window initially behind the menu and then moved away. The corner keeps the captured background color.
* `323-after-window-before.png` and `323-after-window-after.png` — Candidate build with the same movement. The outside corner follows the scene beneath it.
* Files ending in `-corner.png` enlarge the upper-left 32×32 pixels using nearest-neighbor scaling.

Xvfb lacked COMPOSITE and XKB in this environment. These checks exercise the X11 snapshot path. The compositor-owned path and real hardware remain unverified.
