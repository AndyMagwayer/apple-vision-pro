# apple-vision-pro

Browser prototype. See [index.html](index.html) for the entry page.

## Review the interface on narrow screens

[`main.css`](main.css) gives each app a 5rem circle, with 3.5rem spaces between app tiles and a 5rem gap from the sidebar. The 800px maximum on `.ui` does not by itself make those fixed tile sizes shrink. At a mobile width, inspect `.ui`, `.icons .row` and the body's hidden overflow if an icon becomes clipped. Reduce spacing and tile sizes together or allow the layout to reflow; check the app rows and sidebar after resizing.
