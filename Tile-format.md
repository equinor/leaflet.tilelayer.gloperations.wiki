## Tile format

PNG files are used as an interchange format for getting floating-point raster data to the browser, primarily because it seems to be the most common format for raster data on map tile servers. The approach is similar to the way [DEM](https://en.wikipedia.org/wiki/Digital_elevation_model) tiles often encode non-color values into the RGBA channels (or more abstractly the 32 bits) of each pixel in a PNG file. DEM tiles typically encode 32-bit integers, though, while we encode 32-bit floats, which have a much wider range but uneven resolution throughout that range.

Given access to the binary pixel data, producing these tiles is trivial. We just take a buffer full of 32-bit floats and hand that over to a PNG encoder, which assumes it's getting RGBA pixels. Compression is of course not as good when you abuse the format like this.

Could add support for other tile formats, but for now this component assumes it's getting PNG files encoded with 32-bit floats.