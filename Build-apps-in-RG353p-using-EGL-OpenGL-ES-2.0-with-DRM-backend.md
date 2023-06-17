Ref: https://gist.github.com/Miouyouyou/89e9fe56a2c59bce7d4a18a858f389ef

1. Dev Library needed:  
`sudo apt install libegl-dev:arm64 libdrm-dev:arm64 libgbm-dev:arm64`  

2. Dynamic Library needed:  
> libdrm.so.1
> libEGL.so.1 -> libmali.so.1
> libgbm.so.1 -> libmali.so.1

3. gcc -o drmgl Linux_DRM_OpenGLES.c `pkg-config --cflags --libs libdrm` -lgbm -lEGL -lGLESv2

4. cd /usr/lib && ln -s libmali.so.1 libgbm.so.1