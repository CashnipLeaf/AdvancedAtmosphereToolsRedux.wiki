This page gives an overview of every module included in Advanced Atmosphere Tools: Redux, not including any potential custom modules that others may add.

TODO: finish

## BinaryWindData   

Implements `IWindProvider`.

This module reads three data files (one for north/south, east/west, and vertical) in a binary format to determine wind speed in meters per second (m/s). All three files must have the same dimensions.

Config entry is as follows:
```
@Kopernicus
{
    @Body[(body name)]
    {
        @Atmosphere
        {
            BinaryWindData
            {
                pathX = //file path for north/south wind data
                pathY = //file path for vertical wind data
                pathZ = //file path for east/west wind data

                sizeLon = //size of the longitude dimension
                sizeLat = //size of the latitude dimension
                sizeAlt = //number of altitude layers
                timestamps = //number of timestamps
                timeStep = //time between each timestamp in seconds
                initialOffset = //optional, default = 0. size of the header if the file has one
                scaleFactor = //controls the spacing of layers. a higher value means layers will be spaced closer together near sea level and farther apart as you go up in altitude
                modelTop = //altitude to truncate the wind data
                invertAltitude = //optional, default: false. determines whether to read altitude layers from top to bottom instead of bottom to top
                longitudeOffset = //optional, default: 0. the mod assumes that position 0 on the longitude dimension is the prime meridian (0 degrees longitude). this value will offset where position 0 is on the longitude axis.

                verticalWindMultiplier = //optional, default: 1. wind speed multiplier for the vertical axis
                northSouthWindMultiplier = //optional, default: 1. wind speed multiplier for the north/south axis
                eastWestWindMultiplier = //optional, default: 1. wind speed multiplier for the east/west axis
            }
        }
    }
}
```

## BinaryTemperatureData   

Implements `IBaseTemperature`.

This module reads a single binary data file to determine the atmospheric temperature in Kelvin (K). The temperature data may be blended with certain aspects of stock temperature calculations if desired.

Config entry is as follows:
```
@Kopernicus
{
    @Body[(body name)]
    {
        @Atmosphere
        {
            BinaryTemperatureData
            {
                path = //file path for temperature data

                //these four values control the aforementioned blending with stock temperature calculations. these should be true/false (they are entirely optional)

                disableLatitudeBias = //whether to disable latitude temperature bias
                disableLatitudeSunMult = //whether to disable day/night temperature variations
                disableAxialSunBias = //whether to disable seasonal temperature variations
                disableEccentricityBias = //whether to disable eccentricity-based temperature variations

                sizeLon = //size of the longitude dimension
                sizeLat = //size of the latitude dimension
                sizeAlt = //number of altitude layers
                timestamps = //number of timestamps
                timeStep = //time between each timestamp in seconds
                initialOffset = //optional, default = 0. size of the header if the file has one
                scaleFactor = //controls the spacing of layers. a higher value means layers will be spaced closer together near sea level and farther apart as you go up in altitude
                modelTop = //altitude to truncate the wind data
                invertAltitude = //optional, default: false. determines whether to read altitude layers from top to bottom instead of bottom to top
                longitudeOffset = //optional, default: 0. the mod assumes that position 0 on the longitude dimension is the prime meridian (0 degrees longitude). this value will offset where position 0 is on the longitude axis.
            }
        }
    }
}
```

## BinaryPressureData   

Implements `IBasePressure`.

This module reads a single binary data file to determine the atmospheric pressure in Pascals (Pa).

Config entry is as follows:
```
@Kopernicus
{
    @Body[(body name)]
    {
        @Atmosphere
        {
            BinaryPressureData
            {
                path = //file path for pressure data

                sizeLon = //size of the longitude dimension
                sizeLat = //size of the latitude dimension
                sizeAlt = //number of altitude layers
                timestamps = //number of timestamps
                timeStep = //time between each timestamp in seconds
                initialOffset = //optional, default = 0. size of the header if the file has one
                scaleFactor = //controls the spacing of layers. a higher value means layers will be spaced closer together near sea level and farther apart as you go up in altitude
                modelTop = //altitude to truncate the wind data
                invertAltitude = //optional, default: false. determines whether to read altitude layers from top to bottom instead of bottom to top
                longitudeOffset = //optional, default: 0. the mod assumes that position 0 on the longitude dimension is the prime meridian (0 degrees longitude). this value will offset where position 0 is on the longitude axis.
            }
        }
    }
}
```