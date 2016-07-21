### Service Controller In SimMobility

Service Controller is a sub component of Train Controller which will be exposed to the modeler by which modelers can modify the normal operation of the Train Controller and the trains.We provide a Lua interface to override the default behaviour of the Train Controller or define the logic for specific operation for all the train.Here we have various Apis exposed to perform specific operation in train system.If certain property of a train has to be changed for example to reset the safe distance there will be an Api called  **resetSafeDistance**(parameters).

### Identification Of Trains In System
The trains are identified by their trainId and trainLine since the trainIds are unique in a train line at a given point of time.Every Api whose function is to get or set any property of train its default parameters would be the trainId and the trainLine  