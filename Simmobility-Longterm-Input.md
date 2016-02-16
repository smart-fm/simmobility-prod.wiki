#### Introduction

Simrun Long Term requires the following data:

* the synthetic population stored in a postgres database with a schema named "sim_mob_lt"
* configurations parameters stored in simrun_LT.xml

#### Sample command line usage

user:~$./SimMobility_Long ../data/simrun_LT.xml

####sim_mob_lt postgres database

To connect to the sim_mob_lt database, a local copy can be downloaded and installed on the localhost of the machine running simmobLT. For more info contact [Chetan](chetan.rogbeer@smart.mit.edu).

Alternatively, the database can be accessed publicly with a ip address specified in simrun_LT.xml


#### simrun_LT.xml configuration file


            <database id="fm_local_lt" dbtype="postgres">
                <host value="localhost"/>
                <port value="5432"/>
                <dbname value="sim_mob_lt"/>
            </database>

