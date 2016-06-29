## Pathset generation steps  
Travel demand data, namely the day activity schedule for mid-term and the trip chain data for short-term, typically contains information about the origin and destination nodes, departure times and travel mode. In SimMobility mid-term withinday and short-term, an agent who wants to travel from node A to node B still needs to select a route to navigate the network from A to B. In order to facilitate this selection of routes, we need to generate apriori the route alternatives between all origin-destination pairs before running the withinday or short-term. This process of generating a set of paths between an origin-destination (OD) pair is what we refer to as _pathset generation_.   

Further, there is a distinction between paths generated for public transit modes like public bus, metro trains etc., and private modes like car, motorcycle etc. For private modes, a path is simply a sequence of links along the road network leading from the origin node to the destination node. However for public transit modes, a path defines the sequence of legs involving an access trip to a PT stop, a journey by a specific PT line from that stop to another specific destination PT stop, zero or more transfers and more PT trips, and finally an egress trip from the last PT stop to the destination node. A PT path does not specify any links or road segments in the road network. It only specifies the sequence of edges in the PT graph built solely for the purpose of PT route choice. For more details about PT routechoice, refer [here](https://github.com/smart-fm/simmobility/wiki/Public-Route-Choice-modeling).

Below are the steps involved in the generation of pathsets for ODs in the demand data involving both public and private modes.  
### 1. Create OD tables (if required)
When we run simmobility mid-term in pathset generation mode, we need to store the input ODs for pathset generation in a table in the simmobility database. There are separate tables created to store the ODs for public transit pathset generation and private traffic pathset generation. Below are the sql scripts to create the OD tables in case the OD tables do not already exist in the database.  
```sql
create table routechoice.pvt_od 
(
  origin integer not null,
  destination integer not null,
  constraint pvt_od_pk primary key (origin, destination) 
);
alter table routechoice.pvt_od owner to postgres; 

create table routechoice.pt_od 
(
  origin integer not null,
  destination integer not null,
  constraint pt_od_pk primary key (origin, destination) 
);
alter table routechoice.pt_od owner to postgres; 
```  
### 2. Fetch ODs  
The following queries extract distinct OD pairs from the day activity schedule (DAS) for which paths are to be generated and copies those OD pairs into the corresponding OD tables. 
**PT**  
We take all ODs for which there are trips with a public transit mode (bus travel or train).
```sql 
truncate routechoice.pt_od;
insert into routechoice.pt_od 
(
  select distinct prev_stop_location, stop_location 
    from demand.<das_table_name> 
   where stop_mode in ('BusTravel', 'MRT') 
);
```
**private**  
We take all ODs for which there are trips without a public transit mode. Note that we will get ODs even for modes like walk, car sharing etc., for which we don't need pathsets. There is no harm in generating paths for some additional ODs which may be useful later when re-routing is fully implemented. If you want ODs just for those trips which involve a private vehicle (car, motorcycle, taxi etc.), you must enumerate the modes you want in the where clause accordingly. 
```sql 
truncate routechoice.pt_od;
insert into routechoice.pt_od 
(
  select distinct prev_stop_location, stop_location 
    from demand.<das_table_name> 
   where stop_mode not in ('BusTravel', 'MRT') 
);
```   
This document only explains how to extract ODs from the day activity schedule data. The procedure is similar to extract ODs from the trip-chain data for short-term.  
### 3. Filter out ODs for which paths exist in the pathset tables
We need to generate pathsets whenever there is a new day activity schedule (DAS) generated from preday. Note that many ODs in the new DAS may have also been part of any old DAS for which pathset were previously generated. After extracting the ODs for pathset generation, we need to eliminate from the list of ODs any OD pair for which paths exist in the respective pathset tables. This step is important because it eliminates redundant ODs and thus saving time, and also helps in the easy accumulation of pathsets into the same table.  
**PT**
```sql
delete from routechoice.pt_od where exists 
(
  select 1 from routechoice.<pt_pathset_table> 
   where pathset_origin_node = origin
     and pathset_dest_node = destination
);
```
**private**
```sql
delete from routechoice.pvt_od where exists 
(
  select 1 from routechoice.<pvt_pathset_table> 
   where pathset_origin_node = origin
     and pathset_dest_node = destination
);
```
**Tip:** After eliminating the redundant ODs, we can cut the data in these OD tables into multiple mutually exclusive and exhaustive subsets based on the availability of computational resources, and generate the paths for those subsets in parallel by following the steps below.  
### 4. Configure and run SimMobility for pathset generation
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- Copyright Singapore-MIT Alliance for Research and Technology -->
<pathset enabled="true">
    <thread_pool size="60"/>
    <private_pathset enabled="true" mode="generation"> <!--"normal" and "generation" are supported modes -->
        <od_source table="routechoice.pvt_od"/>
        <bulk_generation_output_file name="pvt-pathset.csv" />
        <tables historical_traveltime="supply.link_travel_time" default_traveltime="supply.link_default_travel_time"/>
        <functions pathset_without_banned_area="get_path_set_woba"/>
        <recursive_pathset_generation value="false"/>
        <reroute enabled="false" />
        <utility_parameters>
            <highwayBias value="0.5"/>
        </utility_parameters>
        <path_generators max_segment_speed="26.39"> <!--in cm/s--> <!-- 2639cm/s = 95km/hr -->
            <k_shortest_path level="5" />
            <link_elimination types="default,highway" />    <!-- unused for now. only default and highway are used in the code-->
            <random_perturbation modes="time" iterations="100" uniform_range="1,100" /> <!-- for 'modes' attribute, only "time" is supported for now -->
        </path_generators>
    </private_pathset>

    <public_pathset enabled="true" mode="normal"> <!-- "normal" and "generation" modes are supported -->
        <od_source table="routechoice.pt_od"/>
        <bulk_generation_output_file name="pt-pathset.csv" />
        <pathset_generation_algorithms>
            <k_shortest_path level="10" />
            <simulation_approach iterations="100"/>
        </pathset_generation_algorithms>
    </public_pathset>
</pathset>
```
Above is the structure of pathset configuration xml input file.  
1. `<thread_pool size="59"/>` controls the number of threads to spawn for pathset generation. The task of pathset generation is highly parallelizable. The data in the OD table is divided equally among each thread which in turn iterates the list and generates a set of paths for each OD.  
2. The value of _mode_ in `<private_pathset enabled="true" mode="generation">` controls whether SimMobility runs in private pathset _generation_ mode or _normal_ mode. The value of _mode_ in `<public_pathset enabled="true" mode="generation">` controls whether SimMobility runs in public transit pathset _generation_ mode or _normal_ mode. **NOTE:** Ideally we must not set both private_pathset and public_pathset elements to generation mode for the same run for the reason that either pathset generation is a long running process by itself. We do not want to allow for chaining of private and public transit pathsets one after the other and hence slow down the process of pathset generation. If both modes are set to generation only private pathsets are generated (just because its mode value is checked first) and then the program exits.  
3. The name of the input table to read ODs for pathset generation is specified in the `<od_source/>` element.  
4. The name of the output file to write the generated pathsets is specified in the `<bulk_generation_output_file/>` element. This file is created in the same directory where SimMobility is executed from.  
For more information about the other configurations in the file please see here **(must point to wiki page for pathset config)**.  
After editing the config file as required, we can run SimMobility as usual. During execution, the code looks for the mode values and generates pathsets for the ODs provided and outputs the same into the specified file. After the process completes, we need to import the generated pathsets into the corresponding pathset table.
**PT**
```sql
copy routechoice.<pathset_table> from '/path/to/generated/pathset/file' csv;
```
