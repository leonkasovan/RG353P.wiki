Setting:  
`/etc/inittab`
```
S0::respawn:/sbin/getty -n -L -l /usr/bin/anbernic-autologin console 115200 vt100 # GENERIC_SERIAL
#0:3:respawn:/sbin/getty -L 1500000 ttyUSB0
0:3:respawn:/sbin/getty -L 1500000 ttyS2
1:3:respawn:/sbin/getty -L 1500000 ttyLog
2:3:respawn:/sbin/getty 38400 tty2
3:3:respawn:/sbin/getty 38400 tty3
4:3:respawn:/sbin/getty 38400 tty4 -n -l /usr/bin/alsamixer
```
