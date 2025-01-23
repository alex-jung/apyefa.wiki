Find localities by their coordinates.

### Arguments
|Arguments|Type                |Required|Description|
|---------|--------------------|--------|-----------|
|coord_x  |float               |required|X-coordinate|
|coord_y  |float               |required|Y-coordinate|
|format   |[CoordFormat](#coordformat)|optional|Coordinates format used for request. Default to WGS84.|
|limit    |int                 |optional|Max size of returned list. Default value is `10`|

### Return value
|Type|Description|
|----|-----------|
|list[[Location](#location)]|List of locations found py provided name sorted by match quality|