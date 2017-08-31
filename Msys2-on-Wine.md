### Currently Broken

*As of wine <= 2.15 & current MSYS2 (20161025 base package or newer), this won't work.*

See this issue: https://github.com/Alexpux/MSYS2-packages/issues/682

Older MSYS2 (pre-Cygwin 2.6) may work.

##### Steps to use Msys2, pacman and makepkg in Wine

#### Compile and Install Wine

1. **IMPORTANT** Install latest [Wine Staging](https://wine-staging.com/). Wine Staging provides pre-built packages for a couple of distributions every two weeks.

#### Install Msys2

1. Backup or remove your old wineprefix:

    `$ mv ~/.wine ~/.wine.bak`

    Refer to http://wiki.winehq.org/FAQ#wineprefix for more backgrounds about wineprefix.

1. Download Msys2 installer

    `$ wget http://repo.msys2.org/distrib/msys2-i686-latest.exe`

1. Install Msys2

    `$ wine msys2-i686-latest.exe`

    (Ignore error "mintty: could not load icon from '/msys2.ico': File not found" if it happens)

1. Initialize Msys2 shell

    * In Unix shell:
    * `$ cd ~/.wine/drive_c/msys32/`
    * # Workaround [bug 40483](https://bugs.winehq.org/show_bug.cgi?id=40483) and [bug 40482](https://bugs.winehq.org/show_bug.cgi?id=40482)
    * `$ MSYSTEM=MSYS wine usr/bin/mintty.exe --exec /usr/bin/bash -l`

         * If you see a screen that says "This is first start of Msys2. You MUST restart shell to apply necessary actions.", then everything seems fine so far. Now you can leave Msys2, just type `exit` in Msys2 Shell in Wine console:
         * `$ exit`

#### Run pacman

1. Restart Msys2 shell
    * `$ MSYSTEM=MSYS wine usr/bin/mintty.exe --exec /usr/bin/bash -l`

1. (optional) Edit `/etc/pacman.d/mirrorlist.*` to switch to a faster repo. For example, Chinese users might prefer [USTC Mirror](http://mirrors.ustc.edu.cn/msys2/) rather than the default repo. You can extract [msys-ustc-mirror.zip](https://github.com/WineAsCI/msys2-tools/blob/master/msys-ustc-mirror.zip?raw=true) in `~/.wine/drive_c/msys32/etc/pacman.d` to overwrite the mirrorlist.

1. Update the package database, then you can install packages from Msys2 repo

   * In Msys2 shell:
      * `$ pacman -Sy`
      * and for example `$ pacman -S vim`

1. Update system core packages with:

      * `$ update-core`

1. Close Msys2, run it again with `wine start msys2_shell.bat` and update the rest with:

      * `$ pacman -Su`

1. After update, if `wine start msys2_shell.bat` works abnormally, run `wine usr/bin/mintty.exe --exec /usr/bin/bash -l` instead to work around bug [40482](https://bugs.winehq.org/show_bug.cgi?id=40482) and [40483](https://bugs.winehq.org/show_bug.cgi?id=40483).


    Refer to https://msys2.github.io/ for generic Msys2 help.

    Refer to https://wiki.archlinux.org/index.php/pacman for generic pacman help.

#### Use makepkg to build packages inside Msys2

1. Install toolchain using pacman

    For example, `$ pacman -S --needed base-devel msys2-devel`

1. Start building

    Just checkout the repo with PKGBUILD for the package to build and run `makepkg` (or `makepkg --skippgpcheck` if needed).

    Here is an example for building the `file` package in https://github.com/Alexpux/MSYS2-packages/tree/master/file

    Firstly, use git to checkout https://github.com/Alexpux/MSYS2-packages

    Then, in MSYS2, `cd` to the directory of `file` package:

    `$ cd /path/to/MSYS2-packages/file`

    Then, try `makepkg -f -s --skippgpcheck --noconfirm` 

    The `file` package should compile and pack correctly on latest Wine Staging.

    Refer to http://sourceforge.net/p/msys2/wiki/Contributing%20to%20MSYS2/ for MSYS2 makepkg and makepkg-mingw help.

    Refer to https://wiki.archlinux.org/index.php/Makepkg for generic makepkg help.

#### Use Msys2 in Tea CI:

We created https://www.tea-ci.org for Windows open source application developers.

Examples:

http://tea-ci.org/Alexpux/MSYS2-packages

http://tea-ci.org/Alexpux/MINGW-packages

Documentation: https://docs.tea-ci.org/usage/overview/

| Project | Build Status |
|---------|---------|
| LibrePilot |[![Build Status](https://tea-ci.org/api/badges/librepilot/LibrePilot/status.svg?branch=next)](https://tea-ci.org/librepilot/LibrePilot) |
| winpty | [![Build Status](https://tea-ci.org/api/badges/rprichard/winpty/status.svg)](https://tea-ci.org/rprichard/winpty) |
| Merkaartor | [![Build Status](https://tea-ci.org/api/badges/openstreetmap/merkaartor/status.svg)](https://tea-ci.org/openstreetmap/merkaartor) |
| MAME | [![Build Status](https://tea-ci.org/api/badges/mamedev/mame/status.svg)](https://tea-ci.org/mamedev/mame) |
| MyPaint | [![Build Status](https://tea-ci.org/api/badges/mypaint/mypaint/status.svg)](https://tea-ci.org/mypaint/mypaint) |
| libbsdf | [![Build Status](https://tea-ci.org/api/badges/mkae/libbsdf/status.svg)](https://tea-ci.org/mkae/libbsdf) |
| BSDFProcessor | [![Build Status](https://tea-ci.org/api/badges/mkae/BSDFProcessor/status.svg)](https://tea-ci.org/mkae/BSDFProcessor) |
| Lucciefr | [![Build Status](https://tea-ci.org/api/badges/castle-anthrax/Lucciefr/status.svg)](https://tea-ci.org/castle-anthrax/Lucciefr) |

Feel free to share Tea CI to more open source developers. Please add your project to this wiki page as a collection. Join https://gitter.im/TeaCI/drone for discussion about Tea CI.

#### **OUTDATED** Use Msys2 in Travis CI:

OUTDATED: Please help us port build configurations from Travis CI to Tea CI

Travis CI is a continuous integration platform, supports Linux and OS X. Travis CI provides free service to open source projects.

Here is a demo for how to build the elinks package in Msys2 on top of Wine in Travis CI:
https://travis-ci.org/fracting/elinks
In the above demo, we collect all known workarounds together in a set of script, which makes normal users' life easier. Refer to https://github.com/fracting/elinks/blob/master/.travis.yml for more details.
The command line interface of our script set is not stable yet, we will document more details once we have a stable interface.


##### **Build Status**

| Project | Msys2 | MinGW32 | MinGW64 |
|---------|--------|--------|--------|
| elinks | [![Build Status][1]][2] |||
| irssi | [![Build Status][5]][6] |||
| jhbuild | [![Build Status][7]][8] |||
| tmux | [![Build Status][9]][10] |||
| cython || [![Build Status][11]][12] ||
| rust || [![Build Status][13]][14] ||
| depot_tools | [![Build Status][15]][16] |||
| make | [![Build Status][17]][18] |||
| libffi | [![Build Status][19]][20] |||
| libtre | [![Build Status][21]][22] |||
| nanorc | [![Build Status][23]][24] |||
| conemu | [![Build Status][25]][26] |||
| pax | [![Build Status][27]][28] |||
| repman | [![Build Status][29]][30] |||
| ssh-pageant | [![Build Status][31]][32] |||
| vimpager | [![Build Status][33]][34] |||
| mingw-w64-headers | [![Build Status][35]][36] |[![Build Status][43]][44] ||
| ansicon || [![Build Status][37]][38] ||
| xz | [![Build Status][39]][40] |[![Build Status][41]][42] ||
| ctpl || [![Build Status][45]][46] ||
| dcadec || [![Build Status][47]][48] ||
| dlfcn || [![Build Status][49]][50] ||
| libmongoose || [![Build Status][51]][52] ||
| libmodbus || [![Build Status][53]][54] ||
| libtre | [![Build Status][67]][68] | [![Build Status][55]][56] ||
| libusb-compat || [![Build Status][57]][58] ||
| luajit || [![Build Status][59]][60] ||
| nanovg || [![Build Status][61]][62] ||
| ntldd || [![Build Status][63]][64] ||
| octopi || [![Build Status][65]][66] ||
| rtmpdump || [![Build Status][69]][70] ||

[1]: https://travis-ci.org/fracting/elinks.svg
[2]: https://travis-ci.org/fracting/elinks
[3]: https://travis-ci.org/fracting/winpty.svg
[4]: https://travis-ci.org/fracting/winpty
[5]: https://travis-ci.org/fracting/irssi.svg?branch=master
[6]: https://travis-ci.org/fracting/irssi
[7]: https://travis-ci.org/fracting/jhbuild.svg?branch=master
[8]: https://travis-ci.org/fracting/jhbuild
[9]: https://travis-ci.org/Jactry/tmux.svg?branch=master
[10]:https://travis-ci.org/Jactry/tmux
[11]:https://travis-ci.org/Jactry/cython.svg?branch=master
[12]:https://travis-ci.org/Jactry/cython
[13]:https://travis-ci.org/Jactry/rust.svg?branch=master
[14]:https://travis-ci.org/Jactry/rust
[15]:https://travis-ci.org/fracting/depot_tools.svg
[16]:https://travis-ci.org/fracting/depot_tools
[17]:https://travis-ci.org/fracting/make.svg?branch=master
[18]:https://travis-ci.org/fracting/make
[19]:https://travis-ci.org/fracting/libffi.svg?branch=master
[20]:https://travis-ci.org/fracting/libffi
[21]:https://travis-ci.org/fracting/tre.svg
[22]:https://travis-ci.org/fracting/tre
[23]:https://travis-ci.org/fracting/nanorc.svg?branch=master
[24]:https://travis-ci.org/fracting/nanorc
[25]:https://travis-ci.org/fracting/ConEmu.svg?branch=master
[26]:https://travis-ci.org/fracting/ConEmu
[27]:https://travis-ci.org/fracting/pax.svg?branch=master
[28]:https://travis-ci.org/fracting/pax
[29]:https://travis-ci.org/fracting/repman.svg?branch=master
[30]:https://travis-ci.org/fracting/repman
[31]:https://travis-ci.org/fracting/ssh-pageant.svg?branch=master
[32]:https://travis-ci.org/fracting/ssh-pageant
[33]:https://travis-ci.org/fracting/vimpager.svg?branch=master
[34]:https://travis-ci.org/fracting/vimpager
[35]:https://travis-ci.org/fracting/mingw-w64-cross-headers.svg
[36]:https://travis-ci.org/fracting/mingw-w64-cross-headers
[37]:https://travis-ci.org/Jactry/ansicon.svg?branch=master
[38]:https://travis-ci.org/Jactry/ansicon
[39]:https://travis-ci.org/fracting/xz.svg?branch=master
[40]:https://travis-ci.org/fracting/xz
[41]:https://travis-ci.org/fracting/xz.svg?branch=mingw32-travis
[42]:https://travis-ci.org/fracting/xz
[43]:https://travis-ci.org/fracting/mingw-w64.svg?branch=master
[44]:https://travis-ci.org/fracting/mingw-w64
[45]:https://travis-ci.org/Jactry/ctpl.svg?branch=master
[46]:https://travis-ci.org/Jactry/ctpl
[47]:https://travis-ci.org/Jactry/dcadec.svg?branch=master
[48]:https://travis-ci.org/Jactry/dcadec
[49]:https://travis-ci.org/Jactry/dlfcn.svg?branch=master
[50]:https://travis-ci.org/Jactry/dlfcn
[51]:https://travis-ci.org/Jactry/libmongoose.svg?branch=master
[52]:https://travis-ci.org/Jactry/libmongoose
[53]:https://travis-ci.org/Jactry/libmodbus.svg?branch=master
[54]:https://travis-ci.org/Jactry/libmodbus
[55]:https://travis-ci.org/Jactry/libtre.svg?branch=master
[56]:https://travis-ci.org/Jactry/libtre
[57]:https://travis-ci.org/Jactry/libusb-compat.svg?branch=master
[58]:https://travis-ci.org/Jactry/libusb-compat
[59]:https://travis-ci.org/Jactry/luajit.svg?branch=master
[60]:https://travis-ci.org/Jactry/luajit
[61]:https://travis-ci.org/Jactry/nanovg.svg?branch=master
[62]:https://travis-ci.org/Jactry/nanovg
[63]:https://travis-ci.org/Jactry/ntldd.svg?branch=master
[64]:https://travis-ci.org/Jactry/ntldd
[65]:https://travis-ci.org/Jactry/octopi.svg?branch=master
[66]:https://travis-ci.org/Jactry/octopi
[67]:https://travis-ci.org/Jactry/libtre.svg?branch=msys2
[68]:https://travis-ci.org/Jactry/libtre
[69]:https://travis-ci.org/Jactry/rtmpdump.svg?branch=master
[70]:https://travis-ci.org/Jactry/rtmpdump

#### What works and what doesn't:

   * `mintty.exe`, `vim.exe`, `emacs.exe`, `gcc.exe`, `clang.exe`, `make.exe`, `strace.exe`, `gdb.exe`, `autoreconf`, `file.exe`, `git.exe`, `xz.exe`, `bsdtar.exe` and many other tools works.

   * `winpty.exe` does not work. There is a workaround: WINPTY_SHOW_CONSOLE=1

   * performance is not perfect, see [performance bugs](https://bugs.wine-staging.com/buglist.cgi?quicksearch=msys2%20performance&list_id=2721)

   * Cygwin works as well if filesystem is mounted as noacl or [mktemp() issue](https://bugs.wine-staging.com/show_bug.cgi?id=653) is worked around on Wine.

   * Search wine-staging bugzilla for [known bugs](https://bugs.wine-staging.com/buglist.cgi?quicksearch=msys2&list_id=2308). If you find bugs which aren't in the search result, please report one and CC `fracting AT gmail DOT com`.

#### Notes for Valgrind users:

It is very useful to use Valgrind + Wine to discovery memory bug of Win32 software. See also http://wiki.winehq.org/Wine_and_Valgrind

Known bugs and limitations for Wine + Valgrind:


   * Msys2/Cygwin hangs unless `--smc-check=all` is used, see [bug 550](https://bugs.wine-staging.com/show_bug.cgi?id=550)

   * [Other Wine bugs affecting Valgrind users](https://bugs.wine-staging.com/buglist.cgi?quicksearch=valgrind&list_id=4209)

   * Valgrind doesn't understand symbols from Win32 .dbg files yet.

#### To do:

* Compile and run test suites of all Msys2 packages on top of Wine. See also http://wiki.winehq.org/UnitTestSuites

* Use [c-reduce](https://embed.cs.utah.edu/creduce/using/) to convert failure test suite into simplified minimal test case for Wine, integrate c-reduce with CI platform.

* Upstream our CI build scripts to open source projects.

* Set up a build bot on Appveyor CI (for Windows, as comparison build). Improve Travis CI build, or investigate customer Drone CI build environment to support Msys2. Run regression tests for every commit to catch bugs in first minute.

* Implement Wine based build slaver, upstream to Jenkins, buildbot, Drone CI, GitLab CI, etc.

* Hack Wine + MSYS2 / Wine + Cygwin to provide a [Reproducible Build](https://wiki.debian.org/ReproducibleBuilds) environment.

* Integrate Wine with Docker, with Mozilla Record Replay pre-installed, Valgrind pre-installed, Dr. Memory pre-installed, etc. Provide an out of box debugging / testing environment for Windows developers through Docker Machine.

* Improve performance.

* Full stack on Wine!