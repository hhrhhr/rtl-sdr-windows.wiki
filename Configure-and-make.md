# Bootstrap libs

````
cd $W_SRC/ogg/ && ./autogen.sh
cd $W_SRC/vorbis/ && ./autogen.sh
cd $W_SRC/libshout/ && ./autogen.sh
cd $W_SRC/libconfig/ && autoreconf
cd $W_SRC/libusb/ && ./bootstrap.sh
cd $W_SRC/rtl-sdr && autoreconf -i

cd $W_SRC/libsndfile/ && ./autogen.sh
# cd $W_SRC/pulse && NOCONFIGURE=1 ./bootstrap.sh

cd $W_BUILD
mkdir lame ogg vorbis libshout libconfig fftw3 libusb rtl-sdr pulse libtool libsndfile
PNUM=$(grep -c ^processor /proc/cpuinfo)
````

# Configure and make libs

````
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
# dirty hack
cp $W_PATCH/syslog.h $W_PREFIX/include
# make
CCXX="$CROSS-g++ -O3 -I$W_PREFIX/include -DDEBUG=0"
COPT="-DWITH_RTLSDR -DNFM -DPULSE_ -DWITH_MIRISDR_ -DWITH_SOAPYSDR_"
$CCXX $COPT -DSYSCONFDIR=\".\" -march=native -c -o rtl_airband.o rtl_airband.cpp
$CCXX $COPT -c -o input-common.o input-common.cpp
$CCXX $COPT -c -o input-helpers.o input-helpers.cpp
$CCXX $COPT -c -o input-rtlsdr.o input-rtlsdr.cpp
$CCXX $COPT -c -o output.o output.cpp
$CCXX $COPT -c -o config.o config.cpp
$CCXX $COPT -c -o util.o util.cpp
$CCXX $COPT -c -o mixer.o mixer.cpp
# $CCXX -c -o pulse.o pulse.cpp # TODO: add pulse
$CCXX -s rtl_airband.o input-common.o input-helpers.o input-rtlsdr.o output.o \
config.o util.o mixer.o -o rtl_airband.exe \
-pthread -L$W_PREFIX/lib -lconfig++ -lshout -lmp3lame -lrtlsdr -ldl -lfftw3f
# install
install rtl_airband.exe $W_PREFIX/bin
install config/basic_multichannel.conf $W_PREFIX/bin
rm $W_PREFIX/include/syslog.h
````

# Configure and make Pulseaudio
````
# out-of-source build

cd $W_BUILD/libtool && $W_SRC/libtool/configure --build=$CROSS --host=$CROSS \
--prefix=$W_PREFIX --disable-static
make && make install-strip

# build without ogg, vorbis and FLAC support
cd $W_BUILD/libsndfile && $W_SRC/libsndfile/configure --build=$BUILD --host=$CROSS 
--prefix=$W_PREFIX --disable-static --enable-shared --disable-full-suite
make && make install-strip

# configure for installation in /_mingw_ directory
cd $W_BUILD/pulse && $W_SRC/pulse/configure --build=$BUILD --host=$CROSS --prefix=/_mingw_ \
--enable-waveout --disable-nls --disable-rpath --disable-memfd --disable-x11 --disable-tests \
--disable-oss-output --disable-oss-wrapper --disable-coreaudio-output --disable-alsa \
--disable-esound --disable-solaris --disable-glib2 --disable-gtk3 --disable-gsettings \
--disable-gconf --disable-schemas-compile --disable-avahi --disable-jack --disable-asyncns \
--disable-tcpwrap --disable-lirc --disable-dbus --disable-bluez4 --disable-bluez5 \
--disable-bluez5-ofono-headset --disable-bluez5-native-headset --disable-udev \
--disable-hal-compat --disable-ipv6 --disable-openssl --disable-systemd-daemon \
--disable-systemd-login --disable-systemd-journal --disable-manpages \
--disable-default-build-tests --disable-legacy-database-entry-format --enable-force-preopen \
--without-fftw --without-speex --without-soxr \
CFLAGS="-I$W_PREFIX/include -D__USE_MINGW_ANSI_STDIO" LDFLAGS=-L$W_PREFIX/lib \
PKG_CONFIG_PATH=$W_PREFIX/lib/pkgconfig

# try to change hardcoded paths
cp config.status config.status.bak
sed -i 's/\/_mingw_/\./' config.status
sed -i 's/lib\/pulse-12.2/bin/' config.status
sed -i 's/var\/lib\/pulse/var/' config.status
sed -i 's/var\/run\/pulse/var/' config.status
sed -i 's/etc\/pulse/etc/' config.status
./config.status

sed -i 's/-rpath $(modlibexecdir)//' src/Makefile
sed -i 's/-rpath $(libdir)//' src/Makefile
sed -i 's/-rpath $(commonlibdir)//' src/Makefile
sed -i 's/-rpath $(pkglibdir)//' src/Makefile

# manual comment these strings in src/Makefile
## am_module_waveout_la_rpath = -rpath \
##	$(modlibexecdir)

make -j$PNUM && make install-strip

...TBC...
````
