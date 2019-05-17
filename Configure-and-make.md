# Bootstrap libs

```shell
cd $W_SRC/ogg/ && ./autogen.sh
cd $W_SRC/vorbis/ && ./autogen.sh
cd $W_SRC/speex/ && ./autogen.sh
cd $W_SRC/speexdsp && ./autogen.sh
cd $W_SRC/libshout/ && ./autogen.sh
cd $W_SRC/libconfig/ && autoreconf
cd $W_SRC/libusb/ && ./bootstrap.sh
cd $W_SRC/rtl-sdr && autoreconf -i

# cd $W_SRC/gdbm/ && autoreconf -i
cd $W_SRC/libsndfile/ && ./autogen.sh
# cd $W_SRC/pulse && NOCONFIGURE=1 ./bootstrap.sh

cd $W_BUILD
mkdir lame ogg vorbis speex speexdsp libshout libconfig fftw3 libusb rtl-sdr pulse libtool libsndfile
PNUM=$(grep -c ^processor /proc/cpuinfo)
```

# Configure and make libs

```shell
# out-of-source build
cd $W_BUILD/fftw3 && $W_SRC/fftw3/configure --build=$BUILD --host=$CROSS \
--prefix=$W_PREFIX --disable-maintainer-mode --enable-shared --disable-static \
--enable-threads --with-combined-threads --disable-doc --enable-float \
--enable-sse --enable-sse2 --enable-avx --enable-avx2 --disable-fortran \
--with-our-malloc
make -j$PNUM && make install-strip

cd $W_BUILD/lame && $W_SRC/lame/configure --build=$BUILD --host=$CROSS \
--prefix=$W_PREFIX --disable-maintainer-mode --enable-nasm --disable-rpath \
--disable-frontend --disable-gtktest --disable-analyzer-hooks --disable-static
make -j$PNUM && make install-strip

cd $W_BUILD/ogg && $W_SRC/ogg/configure --build=$BUILD --host=$CROSS --prefix=$W_PREFIX \
--disable-maintainer-mode --disable-static
make -j$PNUM && make install-strip

cd $W_BUILD/vorbis && $W_SRC/vorbis/configure --build=$BUILD --host=$CROSS \
--prefix=$W_PREFIX --disable-maintainer-mode --disable-static \
CFLAGS=-I$W_PREFIX/include LDFLAGS=-L$W_PREFIX/lib
make -j$PNUM && make install-strip

cd $W_BUILD/speexdsp && $W_SRC/speexdsp/configure --build=$BUILD --host=$CROSS \
--prefix=$W_PREFIX --disable-maintainer-mode --disable-static --enable-sse \
--disable-examples --with-fft=smallft PKG_CONFIG_PATH=$W_PREFIX/lib/pkgconfig \
CFLAGS=-msse2
make -j$PNUM && make install-strip

cd $W_BUILD/speex && $W_SRC/speex/configure --build=$BUILD --host=$CROSS \
--prefix=$W_PREFIX --disable-maintainer-mode --disable-static --enable-sse \
--disable-binaries --with-fft=smallft --enable-vorbis-psy \
PKG_CONFIG_PATH=$W_PREFIX/lib/pkgconfig CFLAGS=-msse2
make -j$PNUM && make install-strip

cd $W_BUILD/libshout && $W_SRC/libshout/configure --build=$BUILD --host=$CROSS \
--prefix=$W_PREFIX --disable-static --disable-theora \
PKG_CONFIG_PATH=$W_PREFIX/lib/pkgconfig LIBS="-L$W_PREFIX/lib -logg"
make -j$PNUM && make install-strip

cd $W_BUILD/libconfig && $W_SRC/libconfig/configure --build=$BUILD --host=$CROSS \
--prefix=$W_PREFIX --disable-static --disable-examples
make -j$PNUM && make install-strip

cd $W_BUILD/libusb && $W_SRC/libusb/configure --build=$BUILD --host=$CROSS \
--prefix=$W_PREFIX --disable-log --disable-static
make -j$PNUM && make install-strip

cd $W_BUILD/rtl-sdr && $W_SRC/rtl-sdr/configure --build=$BUILD --host=$CROSS \
--prefix=$W_PREFIX --disable-static LIBUSB_CFLAGS=-I$W_PREFIX/include/libusb-1.0 \
LIBUSB_LIBS="-L$W_PREFIX/lib -lusb-1.0" LIBS=-lws2_32
make -j$PNUM && make install-strip

# in-source build
cd $W_SRC/dlfcn-win32
./configure --cross-prefix=$CROSS- --prefix=$W_PREFIX \
--enable-shared --disable-static
make && make install
```

# Configure and make Pulseaudio

```shell
# out-of-source build

# GDBM <not checked!!!>
# cd $W_BUILD/gdbm && $W_SRC/gdbm/configure --build=$BUILD --host=$CROSS --prefix=$W_PREFIX \
# --disable-memory-mapped-io --disable-libgdbm-compat --enable-shared --disable-static \
# --disable-nls --disable-rpath
# make -j$PNUM && make install-strip

# libtool <checked>
cd $W_BUILD/libtool && $W_SRC/libtool/configure --build=$BUILD --host=$CROSS \
--prefix=$W_PREFIX --disable-static
make && make install-strip

# libsndfile <checked>
## build without ogg, vorbis and FLAC support
cd $W_BUILD/libsndfile && $W_SRC/libsndfile/configure --build=$BUILD --host=$CROSS \
--prefix=$W_PREFIX --disable-static --disable-sqlite --disable-alsa --disable-full-suite
make && make install-strip

# pulseaudio <checked>
# --with-database=gdbm
cd $W_BUILD/pulse && $W_SRC/pulse/configure --build=$BUILD --host=$CROSS --prefix=$W_PULSE \
--enable-waveout --enable-adrian-aec --disable-nls --disable-rpath \
--disable-static --disable-memfd --disable-x11 --disable-tests --disable-oss-output \
--disable-oss-wrapper --disable-coreaudio-output --disable-alsa --disable-esound \
--disable-solaris --disable-glib2 --disable-gtk3 --disable-gsettings --disable-gconf \
--disable-schemas-compile --disable-avahi --disable-jack --disable-asyncns \
--disable-tcpwrap --disable-lirc --disable-dbus --disable-bluez4 \
--disable-bluez5 --disable-bluez5-ofono-headset --disable-bluez5-native-headset \
--disable-udev --disable-hal-compat --disable-ipv6 --disable-openssl \
--disable-systemd-daemon --disable-systemd-login --disable-systemd-journal \
--disable-manpages --disable-default-build-tests --disable-legacy-database-entry-format \
--disable-force-preopen --with-database=simple --without-fftw --without-speex --without-soxr \
CFLAGS="-I$W_PREFIX/include -D__USE_MINGW_ANSI_STDIO=1 -fdebug-prefix-map=$W_SRC=." \
LDFLAGS=-L$W_PREFIX/lib PKG_CONFIG_PATH=$W_PREFIX/lib/pkgconfig
make -j$PNUM && make install-strip

cd $W_PULSE/bin
mv ../lib/bin/*.dll .
mv ../lib/pulse-12.2/bin/*.dll .
# mkdir module && mv ../lib/pulse-12.2/modules/*.dll module/
cp $W_PREFIX/bin/libltdl-7.dll .
cp $W_PREFIX/bin/libspeexdsp-1.dll .
cp $W_PREFIX/bin/libsndfile-1.dll .

cd $W_PREFIX/bin
cp $W_PULSE/bin/libpulse-0.dll .
cp $W_PULSE/bin/libpulsecommon-12.2.dll .

# check "pulseaudio.exe --help"         -> OK
# check "pulseaudio.exe --dump-conf"    -> OK
```

# Configure and make RTLSDR-Airband

I'm not very strong in the Makefile-s, so it's just a step-by-step compilation. Targets _WITH_MIRISDR_, _WITH_SOAPYSDR_ is not tested.

```shell
# dirty hack
cp $W_PATCH/syslog.h $W_PREFIX/include

# make
# without -DNFM -DWITH_MIRISDR -DWITH_SOAPYSDR
cd $W_SRC/RTLSDR-Airband
CCXX="$CROSS-g++ -O3 -I$W_PREFIX/include -I$W_PULSE/include -DDEBUG=0"
COPT="-DWITH_RTLSDR -DPULSE"
CCLIBS="-pthread -L$W_PREFIX/lib -lconfig++ -lshout -lmp3lame -lrtlsdr -ldl -lfftw3f \
-L$W_PULSE/lib -lpulse"

$CCXX $COPT -DSYSCONFDIR=\".\" -march=native -c -o rtl_airband.o rtl_airband.cpp
$CCXX $COPT -c -o input-common.o input-common.cpp
$CCXX $COPT -c -o input-helpers.o input-helpers.cpp
$CCXX $COPT -c -o input-rtlsdr.o input-rtlsdr.cpp
$CCXX $COPT -c -o output.o output.cpp
$CCXX $COPT -c -o config.o config.cpp
$CCXX $COPT -c -o util.o util.cpp
$CCXX $COPT -c -o mixer.o mixer.cpp
$CCXX $COPT -c -o pulse.o pulse.cpp
$CCXX -s rtl_airband.o input-common.o input-helpers.o input-rtlsdr.o output.o \
config.o util.o mixer.o pulse.o -o rtl_airband.exe $CCLIBS

# install
install rtl_airband.exe $W_PREFIX/bin
install config/basic_multichannel.conf $W_PREFIX/bin
rm $W_PREFIX/include/syslog.h
```
