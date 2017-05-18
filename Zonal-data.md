Preday model uses the following socio-demographic data for generating activity schedules.  
1. Traffic Analysis Zones (TAZ)  
2. AM, PM and off-peak (OP) skim matrices  
3. departure and arrival time dependent TAZ-TAZ travel times for public transit and private vehicles interpreted from the skim matrices  

We currently use the above mentioned data for Singapore from year 2012. 

### Tables
Our socio-demographic data are (mostly) kept in the simmobility database in the demand schema. The table structures are described below. 
#### TAZs
|column|description|
|:----|:----|
|zone_id |taz id|
|zone_code |zone code assigned by LTA|
|area |area of the TAZ in |
|population |population in the TAZ|
|shop |number of shops within the TAZ|
|central |whether this TAZ in a central zone|
|parking_rate|parking rate in the TAZ|
|resident_workers |number of Singapore working individuals residing in the TAZ|
|employment |number of employed people in the TAZ|
|total_enrollment |number of students enrolled in schools within the TAZ|
|resident_students |number of Singapore students residing in the TAZ|
|cbd|whether this TAZ is in the central business district|
<br>
#### Skim matrices
|column|description|
|:----|:----|
|origin_zone |origin taz code|
|destination_zone|destination taz code|
|distance |distance between the zones in km|
|car_cost_erp |Electronic Road Pricing cost between the zones in Singapore Dollars (SGD)|
|car_ivt |in vehicle car travel time in hours between the zones|
|pub_ivt |in vehicle public trasit travel time in hours between the zones|
|pub_walkt |Public Transit (PT) access/egress walk time in hours between the zones|
|pub_wtt |public transit waiting time in hour between the zone|
|pub_cost |public transit cost between the zones in SGD|
|avg_transfer |average number of PT transfers between the zones|
|pub_out |public transit out of vehicle travel time in hours |
<br>
#### zone-zone travel time data
There are two collections in MongoDB holding TAZ-TAZ departure and arrival based travel times for every TAZ pair for each of the forty eight 30 minute intervals in the day. The tcost_car collection holds private vehicle travel times and tcost_bus holds public transit travel times. These collections will be migrated to the simmobility database soon. 
