# apple-vision-pro

An augmented-interface visual experiment. [Entry page](index.html), [styles](main.css).

## Inspect the selector's positioning context

`.selector` uses `position: absolute`, `top: .25rem`, `left: .25rem`. The surrounding `.sidebar` is not positioned; the nearest positioned ancestor is `.agumented-ui`, which spans the entire viewport. If the selection circle appears in a corner rather than behind the first sidebar icon, inspect its containing block in DevTools before adjusting offsets. Positioning the sidebar itself would make these offsets relative to the intended sidebar component. This documentation describes the existing CSS, not an applied fix.
