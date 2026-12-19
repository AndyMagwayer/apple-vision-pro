# apple-vision-pro

## Find the independent CSS motion layers

In [main.css](main.css), the interface fade and the three-second rotation are separate animations. When restyling a static preview, inspect the affected element’s computed animation name before changing its duration; CSS animation and pointer-driven motion are separate concerns.
