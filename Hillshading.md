Hillshading is a method to give your maps better depth and dimension. There are three available hillshading options in this plugin.

## Simple hillshading
Simple hillshading compares the neighbour pixels in one iteration per tile. The slopescale can be used to adjust the visual height. It is much faster than advanced hillshading and gives quite good results if you have high resolution data. To enable set e.g.:
```javascript
tilelayer.updateOptions({
  hillshadeType: 'simple'
  hsSimpleSlopescale: 1.0
  hsSimpleAzimuth: 310
  hsSimpleAltitude: 70
})
```

## Pre-generated hillshading
Apply existing hillshading tiles. To enable set:
```javascript
tilelayer.updateOptions({
  hillshadeType: 'pregen'
  hsPregenUrl: '...'
})
```

## Advanced hillshading
Advanced hillshading is based on this [excellent article](https://wwwtyro.net/2019/03/21/advanced-map-shading.html) from Rye Terrell. It requires heavy ray tracing computations, and if you increase the iterations too much it will crash. The limit will depend on your device. Luckily if your tiles have ok resolution you do not need that many iterations to make it look good.

To enable set e.g.:
```javascript
tilelayer.updateOptions({
  hillshadeType: 'advanced'
  hsAdvPixelScale: 'auto',
  hsAdvSunRadiusMultiplier: 100,
  hsAdvSoftIterations: 20,
  hsAdvAmbientIterations: 20,
  hsAdvFinalSoftMultiplier: 1.2,
  hsAdvFinalAmbientMultiplier: 0.30,
})
```

As it can take a while to calculate this hillshading (depending on number of iterations used) the plugin will fire an event you can listen to: `calcHsAdvanced`. The event has a `status` property which is `true` when in progress and `false` if finished. E.g. to use:
```javascript
map.on("calcHsAdvanced", function(data) {
    if (data.status) {
        console.log("Calculating hillshading...")
    } else {
        console.log("Calculating hillshading...done")
    }
});
```

## Caveats
- Hillshading is currently only implemented with `glOperation: 'none'`
- Currently advanced hillshading relies on WebGL writing to float textures, which is not supported on all devices (iPhones not working). A workaround is available, but not implemented.