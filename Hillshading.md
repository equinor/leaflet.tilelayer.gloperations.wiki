Hillshading is a method to give your maps better depth and dimension. There are three available hillshading options in this plugin.

## Simple hillshading
Simple hillshading compares the neighbour pixels in one iteration per tile. The slopescale can be used to adjust the visual height. It is much faster than advanced hillshading and gives quite good results if you have high resolution data. To enable set e.g.:
- `hillshadeType: simple`
- `hsSimpleSlopescale: 1.0`
- `hsSimpleAzimuth: 310` (default)
- `hsSimpleAltitude: 70` (default)


## Pre-generated hillshading
Apply existing hillshading tiles. To enable set:
- `hillshadeType: pregen`
- `hsPregenUrl: ...`

## Advanced hillshading
Advanced hillshading is based on this [excellent article](https://wwwtyro.net/2019/03/21/advanced-map-shading.html) from Rye Terrell. It requires heavy ray tracing computations, and if you increase the iterations too much it will crash. The limit will depend on your device. Luckily if your tiles have ok resolution you do not need that many iterations to make it look good.



## Caveats
- Hillshading is currently only implemented with glOperation="none"
- Currently advanced hillshading relies on writing to float textures, which is not supported on all devices (iPhones not working). A workaround is available, but not implemented.