```shell
cd $W_SRC

# unpack
tar xfz $W_DL/lame.tgz
tar xfz $W_DL/fftw.tgz
unzip -q $W_DL/vorbis.zip
unzip -q $W_DL/ogg.zip
unzip -q $W_DL/speex.zip
unzip -q $W_DL/speexdsp.zip
unzip -q $W_DL/libshout.zip
unzip -q $W_DL/Icecast-m4.zip
unzip -q $W_DL/Icecast-common.zip
unzip -q $W_DL/libconfig.zip
unzip -q $W_DL/libusb.zip
unzip -q $W_DL/rtl-sdr.zip
unzip -q $W_DL/dlfcn-win32.zip
unzip -q $W_DL/RTLSDR-Airband.zip

# tar xfz $W_DL/gdbm.tgz
tar xfz $W_DL/libtool.tgz
unzip -q $W_DL/libsndfile.zip
tar xfv $W_DL/pulse.tgz

# rename to short names
mv lame-* lame
mv fftw-* fftw3
mv vorbis-* vorbis
mv ogg-* ogg
mv speex-* speex
mv speexdsp-* speexdsp
mv Icecast-libshout-* libshout
mv Icecast-common-* common
mv Icecast-m4-* m4
mv libconfig-* libconfig
mv libusb-* libusb
mv rtl-sdr-* rtl-sdr
mv dlfcn-win32-* dlfcn-win32
mv RTLSDR-Airband-* RTLSDR-Airband

# mv gdbm-* gdbm
mv libtool-* libtool
mv libsndfile-* libsndfile
mv pulseaudio-* pulse

# 'git submodule' ;)
rmdir libshout/m4
rmdir libshout/src/common/
mv m4/ libshout/
mv common/ libshout/src/
```
