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
```

