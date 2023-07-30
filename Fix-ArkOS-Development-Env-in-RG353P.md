After install ArkOS.  
Enable Remote. `ssh ark@192.168.1.15` (password: ark)  

Optional  
```bash
sudo apt install apt-file
apt-file update
apt-file search stdio.h
```

Fix:  
```bash
sudo apt install --reinstall libc6-dev 
sudo apt install --reinstall libstdc++-9-dev 
sudo apt install --reinstall linux-libc-dev

sudo apt install --reinstall libfreetype6-dev libfreeimage-dev libsdl2-dev libsdl2-mixer-dev libcurl4-openssl-dev libvlc-dev libasound2-dev rapidjson-dev
```

