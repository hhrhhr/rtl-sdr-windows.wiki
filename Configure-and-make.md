# Bootstrap libs

````
cd $W_SRC/ogg/ && ./autogen.sh
cd $W_SRC/vorbis/ && ./autogen.sh
cd $W_SRC/libshout/ && ./autogen.sh
cd $W_SRC/libconfig/ && autoreconf
cd $W_SRC/libusb/ && ./bootstrap.sh
cd $W_SRC/rtl-sdr && autoreconf -i
````

# Configure and make libs

````
cd $W_BUILD
mkdir lame ogg vorbis libshout libconfig fftw3 libusb rtl-sdr
PNUM=$(grep -c ^processor /proc/cpuinfo)

# out-of-source build
cd $W_BUILD/lame && $W_SRC/lame/configure --build=$CROSS --host=$CROSS \
--prefix=$W_PREFIX --disable-maintainer-mode --enable-nasm --disable-frontend \
--disable-gtktest --disable-analyzer-hooks --disable-static
make -j$PNUM && make install-strip

cd $W_BUILD/ogg && $W_SRC/ogg/configure --build=$CROSS --host=$CROSS --prefix=$W_PREFIX \
--disable-maintainer-mode --disable-static
make -j$PNUM && make install-strip

cd $W_BUILD/vorbis && $W_SRC/vorbis/configure --build=$CROSS --host=$CROSS \
--prefix=$W_PREFIX --disable-maintainer-mode --disable-static
make -j$PNUM && make install-strip

cd $W_BUILD/libshout && $W_SRC/libshout/configure --build=$CROSS --host=$CROSS \
--prefix=$W_PREFIX
make -j$PNUM && make install-strip

cd $W_BUILD/libconfig && $W_SRC/libconfig/configure --build=$CROSS --host=$CROSS \
--prefix=$w_PREFIX --disable-static --disable-examples
make -j$PNUM && make install-strip

cd $W_BUILD/libusb && $W_SRC/libusb/configure --build=$CROSS --host=$CROSS \
--prefix=$W_PREFIX --disable-log --disable-static
make -j$PNUM && make install-strip

cd $W_BUILD/rtl-sdr && $W_SRC/rtl-sdr/configure --build=$CROSS --host=$CROSS \
--prefix=$W_PREFIX --disable-static PKG_CONFIG_PATH=$W_PREFIX/lib/pkgconfig \
LIBS=-lws2_32
make -j$PNUM && make install-strip

# long time build...
cd $W_BUILD/fftw3 && $W_SRC/fftw3/configure --build=$CROSS --host=$CROSS \
--prefix=$W_PREFIX --disable-maintainer-mode --enable-shared --disable-static \
--enable-threads --with-combined-threads --disable-doc --enable-float \
--enable-sse2 --enable-avx2 --disable-fortran --with-our-malloc
make -j$PNUM && make install-strip

# in-source build
cd $W_SRC/dlfcn-win32
./configure --cross-prefix=$CROSS- --prefix=$W_PREFIX \
--enable-shared --disable-static
make && make install
````

# Configure and make RTLSDR-Airband

I'm not very strong in the Makefile-s, so it's just a step-by-step compilation. Configs and executables will be in the same directory. Targets _WITH_MIRISDR_, _WITH_SOAPYSDR_ not checked, PULSE is WiP.

````
# make
CCXX="$CROSS-g++ -O3 -I$W_PREFIX/include -DDEBUG=0"
COPT="-DWITH_RTLSDR -DNFM -DPULSE_ -DWITH_MIRISDR_ -DWITH_SOAPYSDR_"
$CCXX $COPT -DSYSCONFDIR=\".\" -march=native -c -o rtl_airband.o rtl_airband.cpp
$CCXX $COPT -c -o input-common.o input-common.cpp
$CCXX $COPT -c -o input-helpers.o input-helpers.cpp
$CCXX $COPT -c -o input-rtlsdr.o input-rtlsdr.cpp
$CCXX $COPT -c -o output.o output.cpp
$CCXX $COPT -c -o config.o config.cpp -DWITH_RTLSDR -DNFM
$CCXX $COPT -c -o util.o util.cpp
$CCXX $COPT -c -o mixer.o mixer.cpp
# $CCXX -c -o pulse.o pulse.cpp # TODO: add pulse
$CCXX -s rtl_airband.o input-common.o input-helpers.o input-rtlsdr.o output.o \
config.o util.o mixer.o -o rtl_airband.exe \
-pthread -L$W_PREFIX/lib -lconfig++ -lshout -lmp3lame -lrtlsdr -ldl -lfftw3f
# install
install rtl_airband.exe $W_PREFIX/bin
install config/basic_multichannel.conf $W_PREFIX/bin
````
