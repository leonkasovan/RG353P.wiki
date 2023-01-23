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