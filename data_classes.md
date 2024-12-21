## SystemInfo
|Attribute   |Type|Description  |
|------------|----|------------------------ |
|version     |str |API internal information|
|app_version |str |API internal information |
|data_format |str |API internal information |
|data_build  |str |API internal information |
|valid_from  |date|Start validity date      |
|valid_to    |date|End validity date        |

## Location
|Attribute        |Type               |Description  |
|-----------------|-------------------|-------------|
|name             |str                |Name of location e.g. `Nürnberg, Nordostbahnhof`|
|loc_type         |[LocationType](#locationtype)|Type of location e.g. `STOP` or `POI`|
|id               |str                |Location unique id|
|coord            |list[int]          |Location coordinates|
|transports       |list[[TransportType](#transporttype)]|Transport type(s) this location pass|
|parent           |[Location](#location) \| None|Parent location|
|stops            |list[[Location](#location)]|Location with type `STOP` assigned to this location|
|properties       |dict               |API internal information|

## Departure
|Attribute      |Type|Description              |
|---------------|----|------------------------|
|location       |[Location](#location) |Location of departure|
|line_name      |str |Line name e.g. `U3`|
|route          |str |The complete route name from origin to destination stops e.g. `Nordwestring - Hauptbahnhof - Plärrer - Großreuth bei Schweinau`|
|origin         |[Location](#location)|Origin location|
|destination    |[Location](#location)|Destination location|
|transport      |[TransportType](#transporttype)|Transport type e.g. `Bus` or `Subway`|
|planned_time   |datetime|Planned departure time|
|estimated_time |datetime \| None|Estimated departure time(will be provided by endpoits supporting real time mode)|
|infos          |list[dict] \| None|List of ICS messages|

## Line
|Attribute   |Type|Description              |
|------------|----|------------------------ |
|id          |str |Line id                  |
|name        |str |Line name                |
|description |str |Route name               |
|product     |[TransportType](#transporttype) |Type of transportation. Bus, Subway etc.|
|destination |[Location](#location)|Line destination location|
|origin      |[Location](#location) \| None|Line start location|
|properties  |dict|Additional properties    |
