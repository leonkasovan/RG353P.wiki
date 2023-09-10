Source:  
https://gitlab.com/recalbox/recalbox  

## Preparing docker image:
Build docker image (once): `docker build -t "recalbox-dev" .`  
Edit launcher without building docker image again and again:  
`nano /home/ark/recalbox-rpi4_64/scripts/linux/recaldocker.sh`  
Remove this line: `docker build -t "recalbox-dev" .`  

## Build recalbox image:  
```shell
export ARCH="rpi4_64"
export ARCH="rg353x"
export RECALBOX_VERSION="9.1-Pulstar"
export PACKAGE="recalbox-emulationstation2"

git clone https://gitlab.com/recalbox/recalbox.git recalbox-${ARCH}
cd recalbox-${ARCH}

./scripts/linux/recaldocker.sh bash
  make recalbox-rg353x_defconfig
  make menuconfig
  choose:
    System configuration: Enable root login with password (linux) **(fail)**
    Change local time: Asia/Jakarta **(fail)**
    Target packages > Shell and utilitie > file
    Target packages > System tools > psmisc
    Target packages > Development tools > binutils (binaries) **(fail)**
    Target packages > Text editors and viewers > mc
    Target packages > Interpreter languages and scripting > Lua libraries/modules : luafilesystem, lua-cjson
  make BR2_DL_DIR="/share/dl"
  exit
OR ./scripts/linux/recaldocker.sh
cp output/images/recalbox/recalbox-rg353x.img.xz /mnt/e/Anbernic/RG353P/recalbox-rg353x-dev.img.xz
cp output/images/recalbox/recalbox-rpi4_64.img.xz /mnt/e/Raspberry/recalbox/recalbox-rpi4_64.novan.img.xz
```

## Editing and rebuilt a package:  
```shell
nano projects/frontend/es-app/src/MainRunner.cpp
rm -r output/build/recalbox-emulationstation2-custom
./scripts/linux/recaldocker.sh bash
  make BR2_DL_DIR="/share/dl"
  exit
OR ./scripts/linux/recaldocker.sh
cp output/images/recalbox/recalbox-rg353x.img.xz /mnt/e/Anbernic/RG353P/recalbox-rg353x-dev.img.xz
cp output/images/recalbox/recalbox-rpi4_64.img.xz /mnt/e/Raspberry/recalbox-rpi4_64.novan.img.xz
```

## Editing and rebuilt emulationstation package (inside docker):  
`./scripts/linux/recaldocker.sh bash #enter docker`
```shell
TZ='Asia/Jakarta'; export TZ
touch projects/frontend/es-app/src/guis/menus/GuiMenuBase.cpp
# nano /home/ark/recalbox-rg353x/projects/frontend/es-app/src/usernotifications/NotificationManager.cpp (OR edit via VSCODE)
cd /home/ark/recalbox-rg353x/output/build/recalbox-emulationstation2-custom
rsync -vau --chmod=u=rwX,go=rX  --exclude .svn --exclude .git --exclude .hg --exclude .bzr --exclude CVS /home/ark/recalbox-rg353x/buildroot/../projects/frontend/ /home/ark/recalbox-rg353x/output/build/recalbox-emulationstation2-custom
make
```


## Clone, editing and build emulationstation package (from docker):  
`./scripts/linux/recaldocker.sh bash #enter docker`
in docker shell:  
```shell
cd /home/ark/recalbox-rg353x/output/build/recalbox-emulationstation2-custom
7z a recalbox-emulationstation.7z recalbox-emulationstation2-custom
```
in host shell:  
```shell
cd recalbox-rg353x
cp recalbox-emulationstation.7z /mnt/f/project
# extract recalbox-emulationstation.7z
```
```shell
cd recalbox-rg353x
CC=aarch64-linux-gnu-gcc CXX=aarch64-linux-gnu-g++ cmake .
make -j8
```

## Install emulationstation binary in device (after sftp)
```shell
es stop
mount -o remount,rw /
mv emulationstation /usr/bin/emulationstation
chmod a+x /usr/bin/emulationstation
es start
```

for monitoring log  
`tail -f -s 1 /recalbox/share/system/logs/frontend.log` 

check 
```
cat /recalbox/share/system/logs/es_event_script.log
ls -l /recalbox/share/roms/fbneo/media/images/
cat /recalbox/share/roms/fbneo/gamelist.xml | grep image
nano /recalbox/share/roms/fbneo/gamelist.xml
```

## Disable tar image
Edit file recalbox/copy-recalbox-archives.sh and comment these lines.  
`nano /home/ark/recalbox-rpi4_64/board/recalbox/copy-recalbox-archives.sh`
```bash
# generate recalbox.tar.xz (formerly boot.tar.xz)
# echo "Generating tar"
# generate_recalbox_tar_xz "${BINARIES_DIR}/boot-data/" "${RECALBOX_BINARIES_DIR}/recalbox-${RECALBOX_TARGET_LOWER}.tar
#       { echo "ERROR : unable to create recalbox.tar.xz" && exit 1 ; }
```

## TODO
1. Disable automatic OS update  
2. Turn off music in ES  
3. Disable splash  
4. Change Storage Device to 2nd-Slot sdcard  
5. Setting WIFI  
6. Speed up boot: disable few process at boot  

## Custom Firmware by myself  
1. Add scrape local (screenshot)  
2. Fix event for custom script
3. Add lua support for scripting in ES Event
4. Fix icon no_image
5. Enable / Disable splash screen
6. Add log viewer
7. Simplify menu