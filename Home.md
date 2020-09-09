<p align="center">
  <img width="645px" src="./images/gloperations_logo.png">
<p>

**Leaflet.TileLayer.GLOperations** is a custom Leaflet TileLayer using WebGL to do operations on and colorize floating-point pixels.

## Demo

Try it out [here](https://equinor.github.io/leaflet.tilelayer.gloperations/). You can find the demo code in the `gh-pages` branch.

## Features

- GPU rendering
- A simple declarative API
- A small configuration language for describing how to colorize pixels
  - Interpolated color scale
  - Sentinel values with optional labels
- Raw float pixel value(s) provided to mouse event handlers
- _(optional)_ Hillshading
- _(optional)_ Contours
- _(optional)_ Animated per-pixel transitions when changing URL or colormaps
- _(optional)_ Load multiple tile layers, do operations on them and return result layer:
  - Difference between two tile layers
  - Analysis of multiple tile layers (supports 1-6 layers currently). Filter values and use a multiplier for each layer.
  - Return pixel values for both input and result layers

Caveats:
- Not working properly on mobile devices at the moment.

### Attribution

Based on [Leaflet.TileLayer.GLColorScale](https://github.com/ihmeuw/leaflet.tilelayer.glcolorscale) from [IHME](http://www.healthdata.org/). Read their [article](https://github.com/ihmeuw/leaflet.tilelayer.glcolorscale/blob/master/article/article.md) for the background of their plugin.