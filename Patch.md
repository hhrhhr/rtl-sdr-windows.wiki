# Description

Patches for _libshout_ and _rtl-sdr_ adds ````-no-undefined```` flag for the linker to clear the error:

    can't build *-w64-mingw32 shared library unless -no-undefined is specified

Patch for _liblame_ fix error:

    Cannot export lame_init_old: symbol not defined

Patch for RTLSDR-Airband fix many things.

Patch for speexdsp add library link to fftw3.

# Patches

```shell
patch -u -d $W_SRC/lame/ include/libmp3lame.sym $W_PATCH/1-lame.patch
patch -u -d $W_SRC/libshout/ src/Makefile.am $W_PATCH/2-shout.patch
patch -u -d $W_SRC/rtl-sdr src/Makefile.am $W_PATCH/3-rtl-sdr.patch
patch -u -d $W_SRC/RTLSDR-Airband -p1 < $W_PATCH/4-rtlsdr_airband.patch
patch -u -d $W_SRC/speexdsp/ libspeexdsp/Makefile.am $W_PATCH/5-speexdsp.patch
```
