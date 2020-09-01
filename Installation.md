## Accessing the plugin

### With module loader

Install:
```
npm install --save leaflet.tilelayer.gloperations
```

Reference as ECMAScript module:
```javascript
import * as L from 'leaflet';
import GLOperations from 'leaflet.tilelayer.gloperations';
```

Or as CommonJS module:
```javascript
const L = require('leaflet');
const GLOperations = require('leaflet.tilelayer.gloperations');
```

### With script tag, fetching from CDN

```html
<!-- Leaflet -->
<script src="https://unpkg.com/leaflet/dist/leaflet.js"></script>
<!-- Leaflet.TileLayer.GLOperations -->
<script src="https://unpkg.com/leaflet.tilelayer.gloperations/dist/bundle.min.js"></script>
```

```javascript
// Leaflet exposed as global variable `L`
// plugin exposed as `L.TileLayer.GLOperations`
const { GLOperations } = L.TileLayer;
```