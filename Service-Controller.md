### Service Controller In SimMobility

Service Controller is a sub component of Train Controller which will be exposed to the modeler by which modelers can modify the normal operation of the Train Controller and the trains.We provide a Lua interface to override the default behaviour of the Train Controller or define the logic for specific operation for all the train.Here we have various Apis exposed to perform specific operation in train system.If certain property of a train has to be changed for example to reset the safe distance there will be an Api called  **resetSafeDistance**(parameters).

### Identification Of Trains In System
The trains are identified by their trainId and trainLine since the trainIds are unique in a train line at a given point of time.Every Api whose function is to get or set any property of a specific train, its default parameters would be the trainId and the trainLine.

### Here are the Apis implemented

1.**reset_SafeHeadway_Sec**(double sec,int trainId,std::string lineId)-This resets the safe headway seconds of a given train in a given train line.Headway is the time required for the train to reach the train ahead 

2.**reset_SafeOperation_Distance**(double distance,int trainId,std::string lineId)-This resets the safe of a given train from the train ahead in a given train line.

3.**force_Release_Passenegers**(int trainID,std::string lineId,bool action)-This sets or unsets the force release passengers flag(signal) for a train.When the flag is set to true the train force alights the passengers at the next platform.By default the flag is set to false and after force alighting the passengers the flag is set to false automatically.The modeller can also explicitly set the flag to false.

4.**restrict_Passengers**(string platformName,int trainId,string lineId,int type)-This restricts certain type of movement of passengers for a given train at a given line at a particular platform.The restriction can be of boarding or alighting or both.

5.**reset_HoldingTime_AtStation**(string platformName,double duration,int trainId,string lineId)- This resets the default dwell holding time of a train at station ,it ignores the dwell time if the holding duration is greater than the dwell time calculated.

6.**terminate_TrainService**(string lineId)-This Api is not specific to a particular train.This terminates the service of all the trains running at a particular time.The trains running at the given line are moved forward to the next platform ,where passengers are force alighted and the train is sent back to depot.Invoking this Api also prevents the dispatch of future trains in the system ,the ones already dispatched and queued for running are also sent back to depot.

7.**get_DwellTime**(int trainId,string lineId,string stationId)-This Api returns the waiting time remaining of a train at a given line at a given station.If the train is not at that station then this Api return -1.

8.**get_Opposite_LineId**(string lineId)-This Api is specific to train controller.This Api gets the opposite line of a particular train line.eg if the train line is NE_1 then it returns NE_2 and vice versa.If train line is Ew_1 then it returns EW_2 and vice versa 

9.**get_distancetoNextPlatform**(string lineId,int trainId)-This gets the distance of a train to next platform.If the combination of trainId and lineId inputed is invalid then it returns -1.

10.**get_nextPlatform**(int trainId,string lineId)-This Api returns the next platform of a given train.The term next platform means the nearest platform at which the train is approaching or the platform where the train is currently waiting.

11.**get_ActiveTrainsSize**(string lineId)-This Api gets the number of active trains running at a particular line or waiting at platforms at that line.

12.**get_ActiveTrainByIndex**(int index,string lineId)-This Api gets the trainId of a given train by the index of the train in the list.This is basically used to get all active trains' ids in a particular line.To use this Api first get the size of active trains for a given line and then iterate till the size of the list of active trains and invoke this Api to get the trainIds from the list by the index.

13.**perform_Disruption**(string startStation,string endStation,string time)-This performs disruption at a particular time.The parameters **startstation** and **endstation** indicate the first and last platforms of disrupted region.The call to this simulates the disruption scenario automatically where the trains move to closest next platform,force alights the passengers and wait there.If the trains are stuck between platforms(that is the train ahead is already at the next platform) then it ignores and safe distance and safe headway and gets very close to the train ahead, likewise the subsequent trains behind it get close the same way,force alights the passengers and waits there.If the train is at the train at the platform before the first platform of disrupted region then it force alights all the passengers and takes the Uturn to opposite platform on the opposite line.   

  