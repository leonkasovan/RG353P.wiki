```bash
git clone --recursive https://github.com/mmatyas/supermariowar.git
cd supermariowar/
mkdir build
cd build/

CC=aarch64-linux-gnu-gcc CXX=aarch64-linux-gnu-g++ \
CFLAGS='-march=armv8-a' CXXFLAGS='-march=armv8-a' \
PKG_CONFIG_DIR="" \
PKG_CONFIG_LIBDIR="/usr/lib/aarch64-linux-gnu/pkgconfig" \
cmake -DDISABLE_DEFAULT_CFLAGS=1 ..

make
```