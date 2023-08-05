After install ArkOS.  
Enable Remote. `ssh ark@192.168.1.15` (password: ark)  

Optional  
```bash
sudo apt update
sudo apt install apt-file
sudo apt-file update
apt-file search stdio.h
```

Fix:  
```bash
wget https://github.com/christianhaitian/arkos/raw/main/Headers/install_headers.sh
chmod 777 install_headers.sh
./install_headers.sh

sudo apt install --reinstall libfreetype6-dev libfreeimage-dev libsdl2-dev libsdl2-mixer-dev libcurl4-openssl-dev libvlc-dev libasound2-dev rapidjson-dev

NO NEEDED! sudo apt install --reinstall libc6-dev 
NO NEEDED! sudo apt install --reinstall libstdc++-9-dev 
NO NEEDED! sudo apt install --reinstall linux-libc-dev 
```

