Setting:  
`/etc/inittab`
```
id:3:initdefault:

si0::sysinit:/bin/mount -t proc proc /proc
#si1::sysinit:/bin/mount -o remount,rw /
si2::sysinit:/bin/mkdir -p /dev/pts
si3::sysinit:/bin/mkdir -p /dev/shm
si4::sysinit:/bin/mount -a
si5::sysinit:/bin/hostname -F /etc/hostname
si6::sysinit:/etc/init.d/rcS

S0::respawn:/sbin/getty -n -L -l /usr/bin/anbernic-autologin console 115200 vt100 # GENERIC_SERIAL
#0:3:respawn:/sbin/getty -L 1500000 ttyUSB0
0:3:respawn:/sbin/getty -L 1500000 ttyS2
1:3:respawn:/sbin/getty -L 1500000 ttyLog
2:3:respawn:/sbin/getty 38400 tty2
3:3:respawn:/sbin/getty 38400 tty3
4:3:respawn:/sbin/getty 38400 tty4 -n -l /usr/bin/alsamixer
```
