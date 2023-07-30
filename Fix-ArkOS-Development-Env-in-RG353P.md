After install ArkOS.  
Enable Remote.  

Optional  
```bash
sudo apt install apt-file
apt-file update
apt-file search stdio.h
```

Fix:  
```bash
sudo apt install --reinstall libc6-dev
```

