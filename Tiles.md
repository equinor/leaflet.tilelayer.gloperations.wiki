## Tile format

PNG files are used as an interchange format for getting floating-point raster data to the browser, primarily because it seems to be the most common format for raster data on map tile servers. The approach is similar to the way [DEM](https://en.wikipedia.org/wiki/Digital_elevation_model) tiles often encode non-color values into the RGBA channels (or more abstractly the 32 bits) of each pixel in a PNG file. DEM tiles typically encode 32-bit integers, though, while we encode 32-bit floats, which have a much wider range but uneven resolution throughout that range.

Given access to the binary pixel data, producing these tiles is trivial. We just take a buffer full of 32-bit floats and hand that over to a PNG encoder, which assumes it's getting RGBA pixels. Compression is of course not as good when you abuse the format like this.

Could add support for other tile formats, but for now this component assumes it's getting PNG files encoded with 32-bit floats.

## No-data value

Typically with raster tiles, one will want some pixels (e.g. pixels over oceans or other bodies of water) to be fully transparent. We support this behavior with a special kind of sentinel value, called the "no-data value." By encoding a no-data value into your raster tiles for pixels that should be transparent and then specifying this value via the `nodataValue` property of the `Options` object, you can tell the tile layer to render these pixels as fully transparent.

Any valid 32-bit float can be chosen for a sentinel value or the no-data value, but it's wise to choose a value that's well outside the range of expected data values. The default values is `-999999`