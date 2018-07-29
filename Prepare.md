Run from top level of repository.

````
# vars
export CROSS=i686-w64-mingw32
export W=$PWD
export W_DL=$W/dl
export W_SRC=$W/src
export W_PREFIX=$W/out
export W_PATCH=$W/patch
export W_BUILD=$W/build

mkdir -p $W_DL $W_SRC $W_BUILD $W_PREFIX/bin

# find version of cross-compiler
eval GCC_MAJOR='$(echo __GNUC__ | $CROSS-gcc -E -x c - | tail -n 1)'
eval GCC_MINOR='$(echo __GNUC_MINOR__ | $CROSS-gcc -E -x c - | tail -n 1)'

# copy needed DLL-s
cd $W_PREFIX/bin/
cp /usr/$CROSS/lib/libwinpthread-1.dll .
cp /usr/lib/gcc/$CROSS/$GCC_MAJOR.$GCC_MINOR-win32/libgcc_s_sjlj-1.dll .
cp /usr/lib/gcc/$CROSS/$GCC_MAJOR.$GCC_MINOR-win32/libstdc++-6.dll .
$CROSS-strip ./*.dll
````
