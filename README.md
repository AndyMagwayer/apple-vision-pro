# apple-vision-pro

## Diagnose blank artwork in the mock interface

The main photo in [index.html](index.html) loads from Unsplash, while icons such as Notes and Safari load from a separate GitHub Pages host. When the mock interface shell renders without artwork, check the photo and icon requests independently before changing [main.css](main.css).
