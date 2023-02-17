## In Raspberry Pi
1. `git clone --recursive https://github.com/batocera-linux/batocera-emulationstation.git`
2. `cd batocera-emulationstation`
3. `nano CMakeList.txt` 
```
option(CEC "CEC" OFF)
option(DISABLE_KODI "Set to ON to disable kodi in menu" ON)
#find_package(udev)
```
4. `nano CMake/Packages/FindOpenGLES2.cmake`
```
set(OPENGLES2_INCLUDE_DIR "/usr/include")
```
5. `nano es-core/src/Window.cpp`
```
Line 12: #define HAVE_INTL
```
6. `nano es-app/src/services/HttpServerThread.cpp`
```
Line xxx: #define HAVE_INTL
```
7. `cmake -DGLES2=ON -DBATOCERA=1 -DSCREENSCRAPER_DEV_LOGIN="devid=leonkasovan&devpassword=rikadanR1" -DSCREENSCRAPER_SOFTNAME="MyBuildEmulationStation" .`
8. `make`
9. sftp root@192.168.1.x; put emulationstation

## In Device RG353P
1. `ssh root@192.168.1.x`
2. `killall emulationstation`
3. `ln -s anbernic.conf batocera.conf`
4. `cd /usr/bin`
5. `ln -s anbernic-info batocera-info`
6. `ln -s anbernic-config batocera-config`
7. `ln -s anbernic-store batocera-store`
8. `ln -s anbernic-es-swissknife batocera-es-swissknife`   
x. run custom `./emulationstation`
