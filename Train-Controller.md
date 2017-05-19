##Train Controller
###How to enable the train controller.
When the user enables the train controller, the SimMobility will simulate trains’ movement on the network. The user can define different train lines, which will move along the predefined tracks and stop at the platforms. The user activates the train controller using the following element in the configuration file of `simrun_MidTerm.xml` : 

```xml
<TrainController enabled="true" />. 
```

If ‘enabled’ value is ‘true’, the train controller will get active and keep dispatching the trains in the SimMobility, otherwise if ‘enabled’ value is ‘false’, no train is simulated on the rail network. 

###Rail Network
In order to run the train simulation, the rail network needs to be provided to the supply. There are three tables to define the rail network, namely platforms, blocks and block poly-lines. The structure of the platform table will define the geographical location on the map, on which the waiting people will do the boarding and alighting when trains arrive:

|column|data type|explanation|
|:-----|:--------|:-----------|
|shape_id|integer|the object id in the graph|
|x|double|x coordinate|
|y|double|y coordinate|
|z|double|z coordinate|
|platform_name|string| the name of platform|
|station_name|string|the station name, one station may include multiple platforms|
|type|string|the type of platform, indicate whether this platform is terminal or not|

The below table will define the blocks for train movement. The structure of the block table is as follows:

|column|data type|explanation|
|:-----|:--------|:-----------|
|block_id|integer|the object id in the graph|
|default_speed_limit|double|the default speed limit, the train speed must be less than this value|
|accelerate_rate|double|define the maximum acceleration|
|decelerate_rate|double|define the maximum deceleration|
|length|double|this block's length|

The below table will define the poly-lines for train movement. The structure of the block poly-line table is as follows:

|column|data type|explanation|
|:-----|:--------|:-----------|
|polyline_id|integer|the object id in the graph|
|x|double|x coordinate|
|y|double|y coordinate|
|z|double|z coordinate|
|sequence_no|integer|the index for this point in the list of poly-line|

The predefined rail network is supplied to the simulation through pt_platform, pt_block, pt_block_polyline elements under proc_maps in the `simrun_MidTerm.xml` file, as in the following example:

```xml
<mapping name="pt_platform" procedure="get_pt_platforms()"/>
<mapping name="pt_block" procedure="get_pt_blocks()"/>
<mapping name="pt_block_polyline" procedure="get_pt_block_polylines()"/>
```

There, you can find the corresponding stored procedures that are used to access the above three tables in the database for the the rail network. 

###Train routes
When running the trains simulation, the train routes need to be provided to the supply. Three tables respectively define train routes, train stops and train dispatching frequency. The  structure of train platforms table as following, this table will define the list of train platforms at which the train need stop to take passengers:

|column|data type|explanation|
|:-----|:--------|:-----------|
|line_id|string|Identify train line|
|platform_no|string|Identify train platform|
|sequence_no|integer|The index of this item in the whole list|

The structure of train routes table as following, this table will define the list of rail blocks along which train will move forward:

|column|data type|explanation|
|:-----|:--------|:-----------|
|line_id|string|Identify train line|
|block_id|integer|Identify block on the rail network|
|sequence_no|integer|The index of this item in the whole list|

The structure of train dispatching table as following, this table will define the frequency about train dispatching. Following this predefined frequency, each train will start the journey at the starting platform:

|column|data type|explanation|
|:-----|:--------|:-----------|
|frequency_id|string|Identify frequency id|
|line_id|string|Identify train line|
|start_time|string|Define starting time, format like: HH:MM:SS|
|end_time|string|Define ending time, format like: HH:MM:SS|
|headway_sec|integer|Define how long time to dispatch next train. The unit is scecond|

The predefined train routes are supplied to the simulation through pt_mrt_route, pt_mrt_platform, pt_mrt_dispatch_freq elements under proc_maps in the `simrun_MidTerm.xml` file, as in the following example:

```xml
<mapping name="pt_mrt_dispatch_freq" procedure="get_pt_mrt_dispatch_freq()"/>
<mapping name="pt_mrt_route" procedure="get_pt_mrt_route()"/>
<mapping name="pt_mrt_platform" procedure="get_pt_mrt_platform()"/>
```

There, you can find the corresponding stored procedures that are used to access the train routes table, train platform tables, and train dispatching frequency. 

The below setting of "output_filename" inside the "trainController", can control to generate movement output or not. If you set a file name for this output in the value property, a log file will be produced named as pt_mrt_movement.csv. if you set empty string for the output file name, nothing will be produced about train movement.
 
```xml
<TrainController enabled="true" >
    <output_filename value="pt_mrt_movement.csv"/>
</TrainController>.
```
In the output file "pt_mrt_movement.csv" about train movement, several columns are included to represent different meanings, the details are descripted as following:

The below table will define the blocks for train movement. The structure of the block table is as follows:

|column|data type|explanation|
|:-----|:--------|:-----------|
|line_id|string|mrt line|
|train_id|string|the current train id|
|trip_id|string|the current trip id|
|current_speed|double|the train movement's speed at the moment|
|next_platform|string|next approaching platform|
|distance_to_platform|double|the distance to next platform|
|total_distance|double|the total distance away from the starting point|
|x_position|double|current x coordinate|
|y_position|double|current y coordinate|
|acceleration|double|the current acceleration|
|passenger_number|integer|the passengers' number inside the current train|
|dwell_time|double|the dwell time if the train is stopping at current platform|
