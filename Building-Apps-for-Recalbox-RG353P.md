1. Dialog
```shell
wget https://invisible-island.net/datafiles/release/dialog.tar.gz
tar -xzvf dialog.tar.gz
cd dialog-1.3-20240307
./configure --host=aarch64-buildroot-linux-gnu --build=x86_64-pc-linux-gnu --enable-widec --with-ncursesw --prefix=/home/ark/fakesysroot
make -j8 install
```
The result is in `/home/ark/fakesysroot`

