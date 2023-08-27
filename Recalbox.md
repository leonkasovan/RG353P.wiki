Source:  
https://gitlab.com/recalbox/recalbox  

```shell
export ARCH="rg353x"
git clone https://gitlab.com/recalbox/recalbox.git recalbox-${ARCH}
cd recalbox-${ARCH}
./scripts/linux/recaldocker.sh make "recalbox-${ARCH}_defconfig" && make menuconfig
./scripts/linux/recaldocker.sh

```

Editing and rebuilt a package:  
```
nano nano projects/frontend/es-app/src/MainRunner.cpp
rm -r output/build/recalbox-emulationstation2-custom
./scripts/linux/recaldocker.sh
```