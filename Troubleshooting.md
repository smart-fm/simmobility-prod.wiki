## Compilation
### __GNUCCPREREQ
If you have the following error when you compile:
```
In file included from /usr/include/sched.h:42:0,
                 from /usr/include/pthread.h:23,
                 from /home/software/gcc/6.2.0/include/c++/6.2.0/x86_64-pc-linux-gnu/bits/gthr-default.h:35,
                 from /home/software/gcc/6.2.0/include/c++/6.2.0/x86_64-pc-linux-gnu/bits/gthr.h:148,
                 from /home/software/gcc/6.2.0/include/c++/6.2.0/ext/atomicity.h:35,
                 from /home/software/gcc/6.2.0/include/c++/6.2.0/bits/basic_string.h:39,
                 from /home/software/gcc/6.2.0/include/c++/6.2.0/string:52,
                 from /home/itslab/software/include/json/config.h:9,
                 from /home/itslab/software/include/json/forwards.h:10,
                 from /home/itslab/software/include/json/features.h:10,
                 from /home/software/gcc/6.2.0/include/c++/6.2.0/x86_64-pc-linux-gnu/bits/os_defines.h:39,
                 from /home/software/gcc/6.2.0/include/c++/6.2.0/x86_64-pc-linux-gnu/bits/c++config.h:495,
                 from /home/software/gcc/6.2.0/include/c++/6.2.0/cstddef:49,
                 from /cm/shared/engaging/boost/1.56.0/include/boost/config/select_stdlib_config.hpp:18,
                 from /cm/shared/engaging/boost/1.56.0/include/boost/config.hpp:44,
                 from /cm/shared/engaging/boost/1.56.0/include/boost/core/noncopyable.hpp:12,
                 from /cm/shared/engaging/boost/1.56.0/include/boost/noncopyable.hpp:15,
                 from /home/itslab/software/simmobility-master/dev/Basic/shared/behavioral/PredayLT_Logsum.hpp:7,
                 from /home/itslab/software/simmobility-master/dev/Basic/shared/behavioral/PredayLT_Logsum.cpp:5:
/usr/include/bits/sched.h:132:20: error: missing binary operator before token "("
 # if __GNUC_PREREQ (2, 91)
```

The problem has been detected in this [stackoverflow](https://stackoverflow.com/q/3042795/2110769) post. To solve it, you should make sure that, if the default include directory of your system is, for example, `/usr/include`, your json header files are not directly under the folder `/usr/include/json`. If it is the case, you can, for example, move those files into `/usr/include/jsoncpp/json` and cmake again.

### Base64
If the compiler complains that `Base64` is not defined, refer to [this issue](https://github.com/smart-fm/simmobility/issues/641)

### Missing buckets.hpp
You may have an error like:
```
/home/itslab/software/simmobility-master/dev/Basic/shared/behavioral/WithindayHelper.cpp:13:46: fatal error: boost/unordered/detail/buckets.hpp: No such file or directory
```

It may be due to a version of boost. Try to use boost 1.61 Have a look at [this issue](https://github.com/smart-fm/simmobility/issues/645).

### LUA
If `cmake` error points to `Lua`:
1. Download new version of Lua (you can put in downloads):
`wget https://www.lua.org/ftp/lua-5.3.4.tar.gz`
2. Unpack `.tar.gz` file:
`tar xvf lua-5.3.4.tar.gz`
3. `cd lua-5.3.4`
4. `make linux`
5. Test for errors:
`make test`
If there are errors, you must address them.
6. `sudo make local install`

### proj_api.h/proj4
If the following error appears:
`/simmobility/dev/Basic/shared/util/Utils.cpp:17:22: fatal error: proj_api.h: No such file or directory
compilation terminated.
CMakeFiles/SimMob_Shared.dir/build.make:2921: recipe for target 'CMakeFiles/SimMob_Shared.dir/shared/util/Utils.cpp.o' failed
make[2]: *** [CMakeFiles/SimMob_Shared.dir/shared/util/Utils.cpp.o] Error 1`
Do the following:
1. Download tar.gz from:
`http://proj4.org/download.html`
2. Unpack:
`tar xvf proj-4.9.3.tar.gz`
3. `cd proj-4.9.3`
4. `./configure`
5. `make`
6. `sudo make install`

### doxygen
Errors with doxygen can come in different forms. Either by telling you that the package is not found, or by getting stuck in the process looking for it (you will see `Found Threads: TRUE`, but the `cmake` process gets stuck).
To solve the doxygen problem, let us do the following:
1. Clone the doxygen git:
`git clone https://github.com/doxygen/doxygen.git`
2. `cd doxygen`
3. `mkdir build`
4. `cd build`
5. `cmake -G "Unix Makefiles" ..`
6. `make`
7. `sudo make install`
8. `cd ~` (or any other starting point)
9. `rm -rf doxygen`