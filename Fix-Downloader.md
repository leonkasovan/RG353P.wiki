### Fix Content Downloader
edit `nano /etc/pacman.conf`   
from   
```
[anbernic]
Server = https://store.anbernic.org/
```
to   
```
[batocera]
Server = https://store.batocera.org/
```

edit `nano /usr/bin/anbernic-store`   
from   
```
"list")
        if test ! -e /userdata/system/pacman/db/sync/anbernic.db
```
to   
```
"list")
        if test ! -e /userdata/system/pacman/db/sync/batocera.db
```

### Fix Theme Downloader
Edit `nano /usr/bin/anbernic-es-theme`  
```
CONFIGDIR="/userdata/themes"
THEMESLIST="https://updates.anbernic.org/themes.txt"
LOCALTHEMESLIST="/userdata/system/themes.txt"
```
to   
```
CONFIGDIR="/userdata/themes"
THEMESLIST="https://updates.batocera.org/themes.txt"
LOCALTHEMESLIST="/userdata/system/themes.txt"
```
Edit `nano anbernic.conf`
Add this line:
```
global.updates.url=https://updates.batocera.org
global.themes.url=https://updates.batocera.org/themes.json
```