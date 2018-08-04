```shell
dl_list=(\
"lame.tgz"           "https://sourceforge.net/projects/lame/files/lame/3.100/lame-3.100.tar.gz" \
"fftw.tgz"           "http://www.fftw.org/fftw-3.3.8.tar.gz" \
"gdbm.tgz"           "ftp://ftp.gnu.org/gnu/gdbm/gdbm-1.17.tar.gz"\
"vorbis.zip"         "https://github.com/xiph/vorbis/archive/ea8b03fce93444cb3cf0131909e15b4f8856e863.zip" \
"ogg.zip"            "https://github.com/xiph/ogg/archive/bc82844df068429d209e909da47b1f730b53b689.zip" \
"speex.zip"          "https://github.com/xiph/speex/archive/0c0212158818362127d6c6f42f5aa53d33a61fbf.zip" \
"speexdsp.zip"       "https://github.com/xiph/speexdsp/archive/8ce055a3d2d794a1b013ce4dd23538f798a6c9f2.zip" \
"libshout.zip"       "https://github.com/xiph/Icecast-libshout/archive/062373684bdeedf72d5432b0d247f459cb7fc285.zip" \
"Icecast-m4.zip"     "https://github.com/xiph/Icecast-m4/archive/2fc2005725541137820d6f8ce09c34bbcae69340.zip" \
"Icecast-common.zip" "https://github.com/xiph/Icecast-common/archive/dd0cfacb611e4036f6d02d2cba96b49d790017e0.zip" \
"libconfig.zip"      "https://github.com/hyperrealm/libconfig/archive/04a3674f8fa3f009444c8173259a3ea57ef6c35d.zip" \
"libusb.zip"         "https://github.com/libusb/libusb/archive/c14ab5fc4d22749aab9e3534d56012718a0b0f67.zip" \
"rtl-sdr.zip"        "https://github.com/osmocom/rtl-sdr/archive/9047eef701f50d8bc4748233a31d65a0519ed86c.zip" \
"dlfcn-win32.zip"    "https://github.com/dlfcn-win32/dlfcn-win32/archive/f1acf5d2fe8af6095e0f3a3061af9c23712651fd.zip" \
"RTLSDR-Airband.zip" "https://github.com/szpajder/RTLSDR-Airband/archive/1596e472d0d08953640f050cae798c2e83361d41.zip" \
\
"libtool.tgz"        "http://ftpmirror.gnu.org/libtool/libtool-2.4.6.tar.gz" \
"libsndfile.zip"     "https://github.com/erikd/libsndfile/archive/7ea3f9d8746000cc82c016d0b5d48452bb80e9fe.zip" \
"pulse.tgz"          "https://freedesktop.org/software/pulseaudio/releases/pulseaudio-12.2.tar.gz" \
)

idx=0
while [ "x${dl_list[idx]}" != "x" ]
do
    wget -O $W_DL/${dl_list[$idx]} ${dl_list[$idx+1]}
    idx=$(($idx+2))
done
```
