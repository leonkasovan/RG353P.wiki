# Welcome to the RG353P

## Anbernic 353P Device specification:
CPU: RK3566 Quad-core 1.8ghz CPU Cortex-A55  
GPU: Mali-G52 (Support OpenGL ES 1.1/2.0/3.2,OpenCL 2.0,Vulkan 1.1)  
Screen: 3.5" IPS touchscreen display (640 x 480)  
Instruction set architecture: ARMv8-A  

### Compiler and Build setting:
`CPUFLAGS += -march=armv8-a -mtune=cortex-a55`

Set device for the first time:  

Press `START` -> `MAIN MENU` -> `NETWORK SETTINGS`  
`ENABLE WIFI` : change to `ON`  
`WIFI SSID` : change to `Dhani Home`  
`WIFI KEY` : change to `Genteng2202`  

Open ssh IP ADDRESS (192.168.1.X) and execute this command:  
`wget https://raw.githubusercontent.com/leonkasovan/RG353P/main/rg353p_setup.sh -O - | /bin/bash`

When ssh rejected, fix use this command in PC:  
`del "C:\Users\Personal Komputer\.ssh\known_hosts"`

Initial Disk Mount  
```
# df
Filesystem           1K-blocks      Used Available Use% Mounted on
none                    997812         0    997812   0% /dev
/dev/mmcblk1p1         3139576   2409368    730208  77% /boot
tmpfs                   262144        12    262132   0% /overlay
/dev/loop0             2368512   2368512         0 100% /overlay/base
overlay                 262144        12    262132   0% /
tmpfs                  1008516         0   1008516   0% /dev/shm
tmpfs                  1008516         4   1008512   0% /tmp
tmpfs                  1008516      4064   1004452   0% /var
tmpfs                  1008516       220   1008296   0% /run
tmpfs                  1008516         0   1008516   0% /media
/dev/mmcblk1p2         6143552    975328   5151840  16% /userdata
/dev/mmcblk1p1         3139576   2409368    730208  77% /media/ANBERNIC
/dev/mmcblk1p2         6143552    975328   5151840  16% /media/SHARE
/dev/mmcblk1p3        52294112        32  52294080   0% /media/GAMES
/dev/mmcblk2p1        15547392    289992  15257400   2% /media/NO_LABEL
/dev/mmcblk2p1        15547392    289992  15257400   2% /userdata/roms
```

