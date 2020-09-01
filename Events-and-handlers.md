## Events and handlers

You can register handler functions for some events by passing them as properties on the `Options` object when the component is created. Note that this is a bit different from the way handlers are registered on typical Leaflet components. The following table shows the mapping of `Options` properties to corresponding events:

| Property      | Event       |
| ------------- | ----------- |
| onload        | load        |
| onclick       | click       |
| ondblclick    | dblclick    |
| onmousedown   | mousedown   |
| onmouseup     | mouseup     |
| onmouseover   | mouseover   |
| onmouseout    | mouseout    |
| onmousemove   | mousemove   |
| oncontextmenu | contextmenu |

This component extends the Event object provided to Leaflet mouse event handlers, adding an object `pixelValues` that represents the value(s) of the pixel under the cursor. The property `pixelValue` will always be present. For `glOperation=none` this value will be `undefined` if the pixel has the `nodata` value. If the pixel value matches a sentinel value, the `SentinelValue` object will be provided as `pixelValue`. Otherwise, `pixelValue` will match the numerical value of the pixel. For `glOperation=diff` or `glOperation=multi` the value will be the result of the operation.

It is possible to return values from extra layers. Set the property `extraPixelLayers` (max 6) and set `operationUrlA-F`. `pixelValues` will then return extra properties `pixelValueA` etc. E.g. if you are using `glOperation=multi` with 5 layers: set `extraPixelLayers=5` and `pixelValues` will contain both the result from the operation and values from all the input tileLayers.

Here's an example of registering a handler for the the `click` event:
```javascript
const tileLayer = new GLOperations({
  // ...
  onclick: ({ pixelValues }) => {
    if (pixelValues.pixelValue === undefined) {
      // Do nothing for `nodata`.
      return;
    } else if (typeof pixelValues.pixelValue === 'number') {
      // Numerical pixelValue: alert with value
      alert(pixelValues.pixelValue);
    } else {
      // Sentinel value: alert with label
      // If you're not using sentinel values, no need to worry about this case.
      alert(pixelValues.pixelValue.label);
    }
    alert(pixelValues.pixelValue);
  },
});
```