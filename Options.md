This TileLayer accepts all the same options as `Leaflet.GridLayer` and `Leaflet.TileLayer`. It also accepts these additional options:

| Option              | Type            | Default   | Description |
| ----------------    | --------------- | --------- | ----------- |
| url                 | String          | undefined | tile URL
| nodataValue         | Number          | undefined | pixel value to interpret as no-data
| colorscaleMaxLength | Number          | 16        | max length of `colorScale` array
| sentinelMaxLength   | Number          | 16        | max length of `sentinelValues` array
| colorScale          | Color[]         | []        | array of color stops used for linear interpolation
| sentinelValues      | SentinelValue[] | []        | array of fixed values to be matched exactly
| preloadUrl          | String          | undefined | tile URL to preload in the background
| transitions         | Boolean         | true      | whether to show pixel transitions when changing URL or color scales
| transitionTimeMs    | Number          | 800       | duration of pixel transitions, in miliseconds
| extraPixelLayers    | Number          | 0         | Return pixel value from extra layers. E.g. set to 1 and set operationUrlA to the extra tileLayer. (Does not work for diff and multiAnalyze) | glOperation      | String          | 'none'    | Options: none, diff, multi
| glOperation         | String          | 'none'    | Options: none, diff or multi
| multiLayers         | Number          | 0         | Set the number of tileLayers to use as input when using `glOperation=multi` (max 6)
| operationUrlA       | String          | undefined | tile URL
| operationUrlB       | String          | undefined | tile URL
| operationUrlC       | String          | undefined | tile URL
| operationUrlD       | String          | undefined | tile URL
| operationUrlE       | String          | undefined | tile URL
| operationUrlF       | String          | undefined | tile URL
| filterLowA          | Number          | 0         | Filter pixels below this value when using `glOperation=multi`
| filterHighA         | Number          | 100000    | Filter pixels above this value when using `glOperation=multi`
| filterLowB          | Number          | 0         | Filter pixels below this value when using `glOperation=multi`
| filterHighB         | Number          | 100000    | Filter pixels above this value when using `glOperation=multi`
| filterLowC          | Number          | 0         | Filter pixels below this value when using `glOperation=multi`
| filterHighC         | Number          | 100000    | Filter pixels above this value when using `glOperation=multi`
| filterLowD          | Number          | 0         | Filter pixels below this value when using `glOperation=multi`
| filterHighD         | Number          | 100000    | Filter pixels above this value when using `glOperation=multi`
| filterLowE          | Number          | 0         | Filter pixels below this value when using `glOperation=multi`
| filterHighE         | Number          | 100000    | Filter pixels above this value when using `glOperation=multi`
| filterLowF          | Number          | 0         | Filter pixels below this value when using `glOperation=multi`
| filterHighF         | Number          | 100000    | Filter pixels above this value when using `glOperation=multi`
| multiplierA         | Number          | 1         | Multiply the values of this tileLayer by this number when using `glOperation=multi`
| multiplierB         | Number          | 1         | Multiply the values of this tileLayer by this number when using `glOperation=multi`
| multiplierC         | Number          | 1         | Multiply the values of this tileLayer by this number when using `glOperation=multi`
| multiplierD         | Number          | 1         | Multiply the values of this tileLayer by this number when using `glOperation=multi`
| multiplierE         | Number          | 1         | Multiply the values of this tileLayer by this number when using `glOperation=multi`
| multiplierF         | Number          | 1         | Multiply the values of this tileLayer by this number when using `glOperation=multi`
| hillshadeType       | String          | 'none'    | none, simple, advanced or pregen
| hsSimpleZoomdelta       | Number          | 0         | Used to calculate map units from pixel distance
| hsSimpleSlopescale      | Number          | 3.0       | Scale elevation to increase/decrease hillshading
| hsSimpleAzimuth         | Number          | 315       | Sun direction in degrees
| hsSimpleAltitude        | Number          | 70        | Sun altitude in degrees
| hsPregenUrl             | String          | ''        | Url to pre-generated hillshading tiles
| hsAdvValueScale        | Number          | 1.0       | Used to scale the tile values to change the hillshading effect (currently only used in adv.hs.). Also possible to give a different scale for each zoom level by using an object, e.g. `hsValueScale: {0: 0.25, 1: 0.50, 2: 1.00, 3: 2.00}`
| hsAdvPixelScale        | Number \| string | 'auto'         | Used to calculate map units from pixel distance. Use 'auto' if your map is using a standard CRS. If using a custom CRS set to a number and the scale will be calculated by `hsPixelScale / (tileSize * 2**zoom)`
| hsAdvSoftIterations    | Number           | 10         | Number of iterations for soft shadows
| hsAdvAmbientIterations | Number           | 10         | Number of iterations for ambient lighting
| hsAdvSunRadiusMultiplier | Number           | 100        | Increase sun radius to change effect of soft shadows
| hsAdvFinalSoftMultiplier | Number           | 1.0      | Set the weight of soft shading when adding up final lighting.
| hsAdvFinalAmbientMultiplier | Number        | 0.25     | Set the weight of ambient lighting when adding up final lighting.
| hsAdvSmoothInput       |  Boolean         | false      | Smooth hillshading input data
| hsAdvSmoothInputKernel |  Number        | 3      | Convolution kernel size. E.g. a value of 3 will use a 3x3 matrix to average values around each
| hsAdvBaselayerUrl      | String         | ''       | Optionally merge the hillshading with tiles from a baselayer instead of coloring with the colormap
| contourPane             | HTMLElement     | undefined | Leaflet pane containing the contour canvas. Required if using contours.
| contourCanvas           | HTMLCanvasElement | undefined | Canvas to draw the contours on. Required if using contours.
| contourType             | String          | 'none'    | none, lines or illuminated
| contourSmoothInput      | Boolean         | false     | Smooth contour input data (recommended way to smooth)
| contourSmoothInputKernel| Number          | 7         | Convolution kernel size. E.g. a value of 7 will use a 7x7 matrix to average values around each texel.
| contourSmoothLines      | Boolean         | false     | Smooth contour lines (not input array, but generated contour lines)
| contourScaleFactor      | Number          | 1         | Scale values from layer before generating contours. E.g. if your are using illuminated lines and your values are depth, not height, use `-1`.
| contourInterval         | Number          | 25        | Interval to create contours
| contourIndexInterval    | Number          | 100       | Interval to create index contours with different line thickness. Have to be a multiple of `contourInterval`.
| contourLineColor        | String          | '#000000' | Contour line colour as hex value
| contourIlluminatedHighlightColor  | String      | 'rgba(177,174,164,.5)' | Highlight color for illuminated contour lines
| contourIlluminatedShadowColor     | String      | '#5b5143' | Shadow color for illuminated contour lines
| contourIlluminatedShadowSize      | Number      | 2         | Shadow thickness in px
| contourLineWeight                 | Number      | 0.5       | Contour line thickness
| contourLineIndexWeight            | Number      | 2.0       | Contour index line thickness
| contourIndexLabels                | Boolean     | false     | Add labels to contour lines
| contourLabelFont                  | String      | '12px Arial' | Contour label font
| contourLabelDistance              | Number      | 250       | Distance between contour labels
| contourHypso                      | Boolean     | false     | Enable hypsometric tint
| contourHypsoDomain                | Number[]    | [0, 1000, 2000] | Hypsometric tint domain to apply colours to
| contourHypsoColors                | String[]    | ["#486341", "#e5d9c9", "#dddddd"] | Hypsometric tint colors
| contourBathy                      | Boolean     | false     | Enable bathymetric tint
| contourBathyDomain                | Number[]    | [-2000, 0] | Bathymetric tint domain to apply colours to
| contourBathyColors                | String[]    | ["#315d9b", "#d5f2ff"] | Bathymetric tint colors
| contourBathyShadowColor           | String      | '#4e5c66' | Shadow color for bathymetric tint illuminated lines
| contourBathyHighlightColor        | String      | 'rgba(224, 242, 255, .5)'| Highlight color for bathymetric tint illuminated lines

See [Events and handlers](https://github.com/equinor/leaflet.tilelayer.gloperations/wiki/Events-and-handlers) for a list of callbacks that can be passed as `Options` properties.