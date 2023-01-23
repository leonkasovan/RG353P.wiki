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