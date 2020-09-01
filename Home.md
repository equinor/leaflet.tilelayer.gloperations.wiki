**Leaflet.TileLayer.GLOperations** is a custom Leaflet TileLayer using WebGL to do operations on floating-point pixels.

## Demo

Try it out [here](https://equinor.github.io/leaflet.tilelayer.gloperations/). You can find the demo code in the `gh-pages` branch.

## Features

- GPU rendering
- A small configuration language for describing how to colorize pixels
- (optional) animated per-pixel transitions when changing URL or color scales
- Raw (float) pixel value(s) provided to mouse event handlers
- A simple declarative API
- Load multiple tile layers, do operations on them and return result layer:
  - Difference between two tile layers
  - Analysis of multiple tile layers (supports 1-6 layers currently). Filter values and use a multiplier for each layer.
- Hillshading
  - On-the-fly
  - Pre-generated hillshading tiles
- Contours
  - Lines and index lines with optional labels
  - Illuminated lines
  - Hypsometric and bathymetric tint
  - Smooth input data with WebGL

Caveats:
- Not working properly on mobile devices at the moment.

### Attribution

Based on [Leaflet.TileLayer.GLColorScale](https://github.com/ihmeuw/leaflet.tilelayer.glcolorscale) from [IHME](http://www.healthdata.org/). Read their [article](https://github.com/ihmeuw/leaflet.tilelayer.glcolorscale/blob/master/article/article.md) for the background of their plugin.