SimMobility take public transportation as input, currently the two kinds of public transit can be simulated in the SimMobility, Buses and Trains. User can activate the buses or trains simulation from input data. 
##Bus Controller
###How to enable the bus controller.
When user enable the bus controller, the SimMobility will simulate the buses’ movement on the road network, bus controller as a central control, can dispatch buses as scheduled time along different bus lines, so that buses will move along predefined routes and passengers will board on or alight from buses when they are stopping at buses’ stops based on the decision of public route-choice of each individual person. Activate bus controller use following element in the configuration file of `simrun_MidTerm.xml` or `simrun_ShortTerm.xml` : 

```xml
<busController enabled="true" />
```

If ‘enabled’ value is ‘true’, the bus controller will get active and keep dispatching the buses in the SimMobility, otherwise if ‘enabled’ value is ‘false’, no any buses are simulated on the road network. 

When to run the buses simulation, the bus routes need to be provided to the supply. Three tables respectively define bus routes, bus stops and bus dispatching frequency. The  structure of bus stops table as following, this table will define the list of bus stops at which the bus need stop to take passengers:

|column|data type|explanation|
|:-----|:--------|:-----------|
|route_id|string|Identify bus line|
|stop_code|string|Identify bus stop|
|sequence_no|integer|The index in the list|

The structure of bus routes table as following, this table will define the list of bus routes along which bus will travel:

|column|data type|explanation|
|:-----|:--------|:-----------|
|route_id|string|Identify bus line|
|section_id|integer|Identify road segment on the map|
|sequence_no|integer|The index in the list|

The structure of bus dispatching table as following, this table will define the frequency about bus dispatching on that time bus will start journey at the starting stop:

|column|data type|explanation|
|:-----|:--------|:-----------|
|frequency_id|string|Identify bus line|
|route_id|string|Identify bus line|
|start_time|string|Define starting time, format like: HH:MM:SS|
|end_time|string|Define ending time, format like: HH:MM:SS|
|headway_sec|integer|Define how long time to dispatch next bus. The unit is scecond|

The predefined bus routes are supplied to the simulation through pt_bus_dispatch_freq, pt_bus_routes, pt_bus_stops elements under proc_maps in the `simrun_MidTerm.xml` or `simrun_ShortTerm.xml`  file, the example as following:

```xml
<mapping name="pt_bus_dispatch_freq" procedure="get_pt_bus_frequency()"/>
<mapping name="pt_bus_routes" procedure="get_pt_bus_routes()"/>
<mapping name="pt_bus_stops" procedure="get_pt_bus_stops()"/>
```
Here, you can find the corresponding stored procedures that are used to access the above three tables in the database. 

##Train Controller
###How to enable the train controller.
When user enable the train controller, the SimMobility will simulate trains’ movement on the network, User can define different train lines which will move along the predefined tracks and stop at the platforms. Activate bus controller use following element in the configuration file of `simrun_MidTerm.xml` : 

```xml
<TrainController enabled="true" />. 
```

If ‘enabled’ value is ‘true’, the train controller will get active and keep dispatching the trains in the SimMobility, otherwise if ‘enabled’ value is ‘false’, no any train is simulated on the rail network. 

When to run train simulation, the rail network need to be provided to the supply, there are three tables to define rail network including platforms, blocks and block poly-lines. The structure of platform table will define the geographical location on the map, on which the waiting people will do the boarding and alighting when train arrive:

|column|data type|explanation|
|:-----|:--------|:-----------|
|shape_id|integer|the object id in the graph|
|x|double|x coordinate|
|y|double|y coordinate|
|z|double|z coordinate|
|platform_name|string| the name of platform|
|station_name|string|the station name, one station may include multiple platforms|
|type|string|the type of platform, indicate whether this platform is terminal or not|

The below table will define the blocks for train movement, the structure of the block table as following:

|column|data type|explanation|
|:-----|:--------|:-----------|
|block_id|integer|the object id in the graph|
|default_speed_limit|double|the default speed limit, the trains speed must be less than this value|
|accelerate_rate|double|define the maximum acceleration|
|decelerate_rate|double|define the minimum deceleration|
|length|double|this block's length|

The below table will define the poly-lines for train movement, the structure of the block poly-line table as following:

|column|data type|explanation|
|:-----|:--------|:-----------|
|polyline_id|integer|the object id in the graph|
|x|double|x coordinate|
|y|double|y coordinate|
|z|double|z coordinate|
|sequence_no|integer|the index for this point in the list of poly-line|

The predefined rail network are supplied to the simulation through pt_platform, pt_block, pt_block_polyline elements under proc_maps in the `simrun_MidTerm.xml` file, the example as following:

```xml
<mapping name="pt_platform" procedure="get_pt_platforms()"/>
<mapping name="pt_block" procedure="get_pt_blocks()"/>
<mapping name="pt_block_polyline" procedure="get_pt_block_polylines()"/>
```

Here, you can find the corresponding stored procedures that are used to access the above three tables in the database for the rail network. 

When to run the trains simulation, the train routes need to be provided to the supply. Three tables respectively define train routes, train stops and train dispatching frequency. The  structure of train platforms table as following, this table will define the list of train platforms at which the train need stop to take passengers:

|column|data type|explanation|
|:-----|:--------|:-----------|
|line_id|string|Identify train line|
|platform_no|string|Identify train platform|
|sequence_no|integer|The index of this item in the whole list|

The structure of train routes table as following, this table will define the list of rail blocks along which train will move forward long the predefined list of blocks one by one:

|column|data type|explanation|
|:-----|:--------|:-----------|
|line_id|string|Identify train line|
|block_id|integer|Identify block on the rail network|
|sequence_no|integer|The index of this item in the whole list|

The structure of train dispatching table as following, this table will define the frequency about train dispatching. Following this predefined frequency each train will start journey at the starting platform:

|column|data type|explanation|
|:-----|:--------|:-----------|
|frequency_id|string|Identify frequency id|
|line_id|string|Identify train line|
|start_time|string|Define starting time, format like: HH:MM:SS|
|end_time|string|Define ending time, format like: HH:MM:SS|
|headway_sec|integer|Define how long time to dispatch next train. The unit is scecond|

The predefined train routes are supplied to the simulation through pt_mrt_route, pt_mrt_platform, pt_mrt_dispatch_freq elements under proc_maps in the `simrun_MidTerm.xml` file, the example as following:

```xml
<mapping name="pt_mrt_dispatch_freq" procedure="get_pt_mrt_dispatch_freq()"/>
<mapping name="pt_mrt_route" procedure="get_pt_mrt_route()"/>
<mapping name="pt_mrt_platform" procedure="get_pt_mrt_platform()"/>
```

Here, you can find the corresponding stored procedures that are used to access the train routes table, train platform tables, and train dispatching frequency. 
