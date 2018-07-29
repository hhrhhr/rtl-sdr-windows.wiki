````
# vars
export CROSS=i686-w64-mingw32
export W=~/work
export W_PREFIX=$W/out
export W_PATCH=$W/patch
export W_SRC=$W/src
export W_DL=$W/dl
export W_BUILD=$W/build

mkdir -p $W_BUILD $W_PATCH $W_SRC $W_DL $W_PREFIX/bin

# find version of cross-compiler
eval GCC_MAJOR='$(echo __GNUC__ | $CROSS-gcc -E -x c - | tail -n 1)'
eval GCC_MINOR='$(echo __GNUC_MINOR__ | $CROSS-gcc -E -x c - | tail -n 1)'

# copy needed DLL-s
cp /usr/$CROSS/lib/libwinpthread-1.dll $W_PREFIX/bin/
cp /usr/lib/gcc/$CROSS/$GCC_MAJOR.$GCC_MINOR-win32/libgcc_s_sjlj-1.dll $W_PREFIX/bin/
cp /usr/lib/gcc/$CROSS/$GCC_MAJOR.$GCC_MINOR-win32/libstdc++-6.dll $W_PREFIX/bin/
$CROSS-strip $W_PREFIX/bin/*.dll
````
