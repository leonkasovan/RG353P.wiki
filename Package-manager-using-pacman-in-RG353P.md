### Setup pacman
0. Edit file with nano _/etc/pacman.conf_  
Change `Architecture = rg353` to `Architecture = aarch64`  
Add `SigLevel = Never`  
Remove this lines
```
[anbernic]
Server            = https://store.anbernic.org/
```

1. Edit file with nano _/userdata/system/pacman/pacman.conf_  
```cfg
[batocera]
Server = https://store.batocera.org/

[community]
Server = http://mirror.archlinuxarm.org/aarch64/community/

[core]
Server = http://mirror.archlinuxarm.org/aarch64/core/

[extra]
Server = http://mirror.archlinuxarm.org/aarch64/extra/
```

2. Sync pacman database  
Synchronize and refresh the package databases: `pacman -Sy`  
Synchronize content files database: `pacman -Fy`  


3. `pacman-key --init`
***

### Search package
Search package contains name psmisc: `pacman -Ss psmisc`
```
core/psmisc 23.6-1 [installed]
    Miscellaneous procfs tools
core/psmisc-debug 23.6-1
    Detached debugging symbols for psmisc
```
Search file contains name pstree: `pacman -F pstree`
```
core/psmisc 23.6-1 [installed]
    usr/bin/pstree
```
***
### Download and install package
Download package and its depends: `pacman -S psmisc`  
Download package without its depends: `pacman -Sdd psmisc`  
Download package without its depends and overwrite existing file: `pacman -Sdd --overwrite psmisc`  
