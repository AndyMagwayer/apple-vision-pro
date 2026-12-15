# apple-vision-pro

## Known HTML wiring issue

The page references `main.js` with a stylesheet link instead of a script tag. Do not assume the mock-up has a working pointer interaction just because it renders. Check the HTML wiring before debugging the `#parallax` container.

**Source to inspect:** [`index.html`](index.html), [`main.css`](main.css).
