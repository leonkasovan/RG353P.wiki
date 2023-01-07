### Setup pacman
1. Edit file with nano _/etc/pacman.conf_  
Change from
```cfg
[anbernic]
Server = https://store.anbernic.org/
```
to
```cfg
[batocera]
Server = https://store.batocera.org/
```

2. Sync remote pacman database  
`pacman -Fy`