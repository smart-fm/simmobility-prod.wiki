There are different socio demographics that are used for preday model. These are listed in the form of MongoDB collections in the following format.  
   
```
<mongo_collections db_name="preday">
            <mongo_collection name="population" collection="population"/>
            <mongo_collection name="tcost_bus" collection="tcost_bus"/>
            <mongo_collection name="tcost_car" collection="tcost_car"/>
            <mongo_collection name="AMCosts" collection="AMCosts"/>
            <mongo_collection name="OPCosts" collection="OPCosts"/>
            <mongo_collection name="PMCosts" collection="PMCosts"/>
            <mongo_collection name="Zone" collection="Zones"/>
            <mongo_collection name="zone_node" collection="node_taz_mapping"/>
            <mongo_collection name="zone_08_12" collection="map_12_to_08_zones"/>
            .
            .
        </mongo_collections>
```      
    
_tcost_bus_ and _tcost_car_ correspond to the time dependent TAZ to TAZ travel times. _AMCosts_, _OPCosts_, _PMCosts_ are skim matrices and _Zone_, _zone_node_, _zone_08_12_ are zonal level information that are required by the pre-day model.   
    