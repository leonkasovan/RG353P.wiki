### Setup pacman
1. Edit file with nano _/userdata/system/pacman/pacman.conf_  
```cfg
[batocera]
Server            = https://store.batocera.org/

[community]
Server = http://mirror.archlinuxarm.org/aarch64/community/

[core]
Server = http://mirror.archlinuxarm.org/aarch64/core/

[extra]
Server = http://mirror.archlinuxarm.org/aarch64/extra/
```

2. Sync remote pacman database  
Sync packages database: `pacman -Sy`  
Sync content files database: `pacman -Fy`  


3. `pacman-key --init`
***

### Search package
Search package contains name psmisc: `pacman -Ss psmisc`  
Search file contains name pstree: `pacman -F pstree`  

