```shell
# for libconfig
sudo apt install texinfo
# ...
```
Run from top level of repository. Check for ````$BUILD```` and ````$CROSS````.
```shell
# vars
export BUILD=x86_64-linux-gnu
export CROSS=i686-w64-mingw32
export W=$PWD
export W_DL=$W/dl
export W_SRC=$W/src
export W_PREFIX=$W/out
export W_PULSE=$W/pulse
export W_PATCH=$W/patch
export W_BUILD=$W/build

mkdir -p $W_DL $W_SRC $W_BUILD $W_PREFIX/bin $W_PULSE/bin

# find version of cross-compiler
eval GCC_VER=$($CROSS-gcc -dumpversion | cut -f1,2 -d. | cut -f1 -d-)

# copy needed DLL-s
cd $W_PREFIX/bin/
cp /usr/$CROSS/lib/libwinpthread-1.dll .
cp /usr/lib/gcc/$CROSS/$GCC_VER-win32/libgcc_s_sjlj-1.dll .
cp /usr/lib/gcc/$CROSS/$GCC_VER-win32/libstdc++-6.dll .
$CROSS-strip ./*.dll

# dup it for Pulseaudio install
cp ./*.dll $W_PULSE/bin
```
