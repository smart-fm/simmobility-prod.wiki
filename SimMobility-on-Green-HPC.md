Some notes on running SimMobility on the Green Massachusetts HPC. We suppose that SimMobility is in `$SMFOLDER` (including `dev/Basic`).

```
module load engaging/boost/1.56.0
mkdir -p ~/software
cd ~/software

## SOCI INSTALLATION
wget https://downloads.sourceforge.net/project/soci/soci/soci-3.2.3/soci-3.2.3.tar.gz?r=https%3A%2F%2Fsourceforge.net%2Fprojects%2Fsoci%2Ffiles%2Fsoci%2Fsoci-3.2.3%2F&ts=1491507273&use_mirror=superb-dca2
mv soci-3.2.3.tar.gz\?r\=https\:%2F%2Fsourceforge.net%2Fprojects%2Fsoci%2Ffiles%2Fsoci%2Fsoci-3.2.3%2F soci.tar.gz
tar xvf soci.tar.gz
cd soci-3.2.3
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=$HOME/software  ..
make
make install


## POSTGRESQL
cd ~/software
wget https://ftp.postgresql.org/pub/source/v9.6.2/postgresql-9.6.2.tar.gz
tar xvf postgresql-9.6.2.tar.gz
cd postgresql-9.6.2
./configure --prefix=$HOME/software
make
make install

## GLPK
cd ~/software
wget http://ftp.gnu.org/gnu/glpk/glpk-4.61.tar.gz
tar xvf glpk-4.61.tar.gz
cd glpk-4.61
./configure --prefix=$HOME/software
make
make install

## JSON_CPP
cd ~/software
wget https://github.com/open-source-parsers/jsoncpp/archive/master.zip
unzip master.zip
cd jsoncpp-master
sed -i 's/nullprt/NULL/g' $HOME/software/jsoncpp-master/src/lib_json/json_value.cpp
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=$HOME/software  ..
make
make install


## BUILD SIMMOBILITY
cd $SMFOLDER
mkdir Debug
cd Debug
 cmake -DCMAKE_BUILD_TYPE=Debug -DBOOST_ROOT=/cm/shared/engaging/boost/1.56.0 -DBOOST_INCLUDEDIR=/cm/shared/engaging/boost/1.56.0/include -DBOOST_LIBRARYDIR=/cm/shared/engaging/boost/1.56.0/lib -DSOCI_LIBRARIES=/home/itslab/software/soci-3.2.3/build/lib -DSOCI_INCLUDE_DIRS=/home/itslab/software/soci-3.2.3/core -DSOCIPOSTGRESQL_INCLUDE_DIRS=/home/itslab/software/include/soci -DSOCIPOSTGRESQL_LIBRARIES=/home/itslab/software/lib64 -DGLPK_INCLUDE_DIR=/home/itslab/software/include -DJSONCPP_INCLUDE_DIR=/home/itslab/software/include/json -DJSONCPP_LIBRARY=/home/itslab/software/lib64 ..
```