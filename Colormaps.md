Two types of colormaps are supported:
* **Color scales**: interpolates between the specified colors and offsets. It is very flexible and can be used to make a linear or logarithmic scale, or more custom scales.
* **Sentinel values**: Only color specified values. No interpolation between.

## Color scales

Here's an example color scale:

```javascript
const colorScale = [
  { offset: 0, color: 'rgb(255, 0, 0)'},
  { offset: 1, color: 'rgb(0, 0, 255)'},
];

const tilelayer = new GLOperations({ colorScale, /* ... */ });
```

This tells the renderer to color pixels with value 0 (or less) red and value 1 (or greater) blue. Pixels with values between 0 and 1 will get a blend of red and blue, because colors are linearly interpolated between each pair of adjacent stops. You can have as few as two or as many as `colorscaleMaxLength` color stops in a color scale.

Colors can be specified with rgb format, hex format or set to transparent. Formats can be mixed. Offsets need to be increasing, but otherwise can be set as required. Example:
```javascript
const colorScale = [
  { offset: 0, color: 'transparent'},
  { offset: 0.01, color: '#FF0000'},
  { offset: 100, color: 'rgb(0, 255, 0)'},
  { offset: 1000, color: '#0000FF'},
  { offset: 1000.01, color: 'transparent'},
];
```

## Sentinel values

In addition to color scales it is possible to specify one or more "sentinel values", which map discrete values to colors. The format for specifying sentinel values is the same as that for color scales (except that the `label` property is required for sentinel values). Example:

```javascript
const sentinelValues = [
  { offset: 0, color: 'rgb(255, 0, 0)', label: 'zero' },
  { offset: 1, color: 'rgb(0, 0, 255)', label: 'one' },
];

const tilelayer = new GLOperations({ sentinelValues, /* ... */ });
```

Now pixels whose values are _exactly_ 0 will be colored red and pixels whose values are _exactly_ 1 will be colored blue. We haven't specified what to do for values other than 0 or 1, so the behavior for such values would be undefined in this case. Sentinel values only match the precise value specified (within a tiny margin of error). The maximum number of sentinel values the component will accept can be accessed/set via `sentinelMaxLength`.
