Experimental feature. WebGL is not used for calculating or drawing the contours (only for optionally smoothing the data). As a result this is much slower than the other available features.

Can set the contour interval and show as simple or illuminated lines. Index interval with different thickness can be set and optionally add labels.

Hypsometric tint can be applied for entire layer or above a certain depth (typically above sea level). Bathymetric tin can be applied below a certain depth (typically below sea level).

Can optionally smooth the input data with WebGL. Can set the size of the convolution kernel to use (size of area around each texel used for smoothing).

Caveats:
- Currently only working properly with `noDataValue: -999999` (default)
- Have to merge active tiles to a single canvas and is not using WebGL to draw the contours. Hence the contour option is quite slow to use.
- Contours are currently only implemented with `glOperation: 'none'`
- Index interval needs to be a multiple of countour interval.
- Labels are only implemented for `contourType: 'lines'`

As it takes a while to update the contours leaflet will fire an event you can listen to: `contourDrawing`. The event has a `status` property which is `true` when in progress and `false` if finished. E.g. to use:
```javascript
map.on("contourDrawing", function(data) {
    if (data.status) {
        console.log("Currently calculating contours")
    } else {
        console.log("Finished drawing contours")
    }
});
```