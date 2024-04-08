1. Dialog
```shell
wget https://invisible-island.net/datafiles/release/dialog.tar.gz
wget https://github.com/leonkasovan/RG353P/releases/download/v1.0/curses_header.7z
7zr x curses_header.7z -o$SYSROOT/usr/include
tar -xzvf dialog.tar.gz
cd dialog-1.3-20240307
source ~/start_recalbox_toolchain.sh
./configure --host=aarch64-buildroot-linux-gnu --build=x86_64-pc-linux-gnu --enable-widec --with-ncursesw --prefix=$SYSROOT
make -j8 install
```
The result is in `$SYSROOT`


***
