Some notes on running SimMobility on the Green Massachusetts HPC. We suppose that SimMobility is in `$SMFOLDER` (including `dev/Basic`).

Tested on eofe7.mit.edu.

```
module load engaging/boost/1.56.0
module load engaging/lua/5.3.2
module load engaging/cmake/3.5.2
module load engaging/bzip2/2-1.0.6

mkdir -p ~/software
export SW=/home/itslab/software
cd $SW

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
wget https://ftp.postgresql.org/pub/source/v9.4.13/postgresql-9.4.13.tar.gz
tar xvf postgresql-9.4.13.tar.gz
 cd postgresql-9.4.13
./configure --prefix=$SW
make
make install

## GLPK
cd ~/software
wget http://ftp.gnu.org/gnu/glpk/glpk-4.61.tar.gz
tar xvf glpk-4.61.tar.gz
cd glpk-4.61
./configure --prefix=$SW
make
make install

## JSON_CPP
cd ~/software
git clone https://github.com/open-source-parsers/jsoncpp.git
cd jsoncpp/
# sed -i 's/nullprt/NULL/g' $HOME/software/jsoncpp-master/src/lib_json/json_value.cpp
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=$HOME/software  ..
make
make install
mkdir $HOME/software/include/jsoncpp
mv $HOME/software/include/json $HOME/software/include/jsoncpp

## XSD
(inspired by [codesynthesis](http://www.codesynthesis.com/projects/xsd/extras/build-unix.xhtml))
wget http://www.codesynthesis.com/download/build/0.3/build-0.3.10.tar.bz2
bzip2 -d build-0.3.10.tar.bz2
tar xf build-0.3.10.tar
cd build-0.3.10/
export MAKEFLAGS=-I$SW/include
make install install_prefix=$SW

cd $SW
wget http://www.codesynthesis.com/download/libcutl/1.10/libcutl-1.10.0.tar.gz
tar xvfz libcutl-1.10.0.tar.gz 
cd libcutl-1.10.0/
./configure --prefix=$SW
make # Answer the questions as suggested by [codesynthesis](http://www.codesynthesis.com/projects/xsd/extras/build-unix.xhtml) in Sec. Libcutl
make install

cd $SW

# Answer the questions as suggested in Sec. Libxsd-frontend except:
#   - Answer  "y" to "Would you like to configure dependency on the installed version of 'libcutl' as opposed to the development build?
#   - Answer "-I<your $SW folder>/include" to "Please enter any extra C++ preprocessor options."

PRRRRROOOOOOOOOOBLEM: Here it complains about undefined references. Wait: do we really need xsd?







wget http://www.codesynthesis.com/download/xsd/4.0/xsd-4.0.0+dep.tar.bz2
bzip2 -d xsd-4.0.0+dep.tar.bz2
tar xf xsd-4.0.0+dep.tar
cd xsd-4.0.0+dep
make CPPFLAGS=-I../xerces-c-3.1.4/src LDFLAGS=-L../xerces-c-3.1.4/src/.libs




wget http://www.codesynthesis.com/download/xsd/4.0/linux-gnu/x86_64/xsd-4.0.0-x86_64-linux-gnu.tar.bz2
tar xvf xsd-4.0.0-x86_64-linux-gnu.tar.bz2


## DOXYGEN
cd ~/software/
git clone https://github.com/doxygen/doxygen.git
cd doxygen/
mkdir Build
cd Build/
cmake -G "Unix Makefiles" -DCMAKE_INSTALL_PREFIX=$HOME/software  ..
make
make install

## LUA INCLUDE FILES
cd ~/software/
wget https://www.lua.org/ftp/lua-5.3.4.tar.gz
tar xvf lua-5.3.4.tar.gz
cd lua-5.3.4
make linux


## BOOST
cd $SW
wget https://sourceforge.net/projects/boost/files/boost/1.61.0/boost_1_61_0.tar.gz/download
mv download boost_1_61_0.tar.gz
tar xvf tar xvf boost_1_61_0.tar.gz
cd boost_1_61_0/
./bootstrap.sh
./b2





## BUILD SIMMOBILITY
cd $SMFOLDER
mkdir Debug
cd Debug
#sed -i 's/c++11/c++0x/g' ../CMakeLists.txt
#sed -i 's/gnu++11/c++0x/g' ../CMakeLists.txt
#sed -i 's/-static-libstdc++/ /g' ../CMakeLists.txt
export CC=/home/software/gcc/6.2.0/bin/gcc
export CXX=/home/software/gcc/6.2.0/bin/g++
cmake -DCMAKE_BUILD_TYPE=Debug -DBOOST_ROOT=$SW/boost_1_61_0 -DSOCI_LIBRARIES=$SW/soci-3.2.3/build/lib -DSOCI_INCLUDE_DIRS=$SW/include/soci -DSOCIPOSTGRESQL_LIBRARIES=$SW/lib64 -DSOCIPOSTGRESQL_INCLUDE_DIRS=$SW/include/soci/postgresql -DPostgreSQL_LIBRARIES=$SW/lib/postgresql -DPostgreSQL_INCLUDE_DIRS=$SW/include/postgresql -DGLPK_INCLUDE_DIR=$SW/include -DJSONCPP_INCLUDE_DIR=$SW/include/jsoncpp -DJSONCPP_LIBRARY=$SW/lib64 -DXERCESC_INCLUDE_DIR=$SW/include/xercesc -DXERCESC_LIBRARIES=$SW/lib -DDOXYGEN_EXECUTABLE=$SW/doxygen/Build/bin/doxygen -DLUA_INCLUDE_DIRS=$SW/lua-5.3.4/src -DLUA_LIBRARIES=$SW/lua-5.3.4/src ..

PRRRRROOOOOOOOOOBLEM: -- PostgreSQL was not found. 

make
```

Look at one of my latest stackoverflow post.

Refer to [Troubleshooting](Troubleshooting)


