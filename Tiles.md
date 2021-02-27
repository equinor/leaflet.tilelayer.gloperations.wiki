# Tile format

PNG files are used as an interchange format for getting floating-point raster data to the browser, primarily because it seems to be the most common format for raster data on map tile servers. Two tile formats are currently supported.

### DEM format
[DEM](https://en.wikipedia.org/wiki/Digital_elevation_model) tiles are commonly used by basemap providers to provide elevation data. They encode elevation data into the RGB(A) channels (or more abstractly the 24/32 bits) of each pixel in a PNG file. The following equation is used to decode the elevation data: `height = -10000 + ((R * 256 * 256 + G * 256 + B) * 0.1)`. If you need support for a different format please open a new issue. 

To use DEM format set `tileFormat: dem`.

### Float32 format (default)
Float32 is the default tile format and recommended if you are producing your own custom tiles. Given access to the binary pixel data, producing these tiles is trivial. We just take a buffer full of 32-bit floats and hand that over to a PNG encoder, which assumes it's getting RGBA pixels. Compression is of course not as good when you abuse the format like this.

Example of how to use python to encode floats to a png:
```python
import numpy as np
from PIL import Image

imgsize = (256, 256)
floats = np.full((imgsize[0], imgsize[1]), 3.14, dtype="float32")
bytes = floats.tobytes()

img = Image.frombytes("RGBA", imgsize, bytes)
img.save('encoded.png')
```

This format typically have a much wider range than DEM format, but uneven resolution throughout that range.

To use Float32 format you do not have to set any options as it is default. If you are reverting back from DEM format set `tileFormat: float32`.

## No-data value

Typically with raster tiles, one will want some pixels to be fully transparent. We support this behavior with a special kind of sentinel value, called the "no-data value." By encoding a no-data value into your raster tiles for pixels that should be transparent and then specifying this value via the `nodataValue` property of the `Options` object, you can tell the tile layer to render these pixels as fully transparent.

Any valid 32-bit float can be chosen for a sentinel value or the no-data value, but it's wise to choose a value that's well outside the range of expected data values. The default values is `-999999`