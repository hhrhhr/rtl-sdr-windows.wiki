The launch is almost the same as the *nix version, except for the absence of syslog (use ````-e```` for stderr output).

To work the display of "waterfall" (command option ````-f````) you need a third-party terminal emulator with support for ANSI commands (e.g. [ConEmu](https://conemu.github.io/)), or disable the interface with the ````-F```` switch. Another way is Windows 10 build 16257 or later with enabled virtual terminal processing ([reg-patch here](https://github.com/hhrhhr/rtl-sdr-windows/blob/master/patch/enable_win10_ansi_terminal.reg)).

For test streaming and listening to it, can be used [Icecast](http://icecast.org/download/) and [Clementine](https://www.clementine-player.org/downloads), both for Windows.
