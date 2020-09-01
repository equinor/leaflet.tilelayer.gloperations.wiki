## Updating the component

Rather than providing multiple methods for changing state or behavior as many built-in Leaflet components do, this tile layer has a single method, `updateOptions`. The API is designed to be simple and declarative, like that of a React component. You create a component by passing an `Options` object to the constructor:

```javascript
const tileLayer = new GLOperations({ /* ... */ });
```

You update a component by passing an `Options` object to `updateOptions`:

```javascript
tileLayer.updateOptions({ /* ... */ });
```