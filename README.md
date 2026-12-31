# binaries-for-Android

This repository contains binaries I compiled for Android running on **arm64** CPUs (well, most of them)

The binaries in the directory **binaries** are all either static linked or dynamically linked for only the standard libraries from Android. They should therefore run on any Android OS
The binaries run on Android 13 and newer Android versions (most probably also on older versions)

Binaries in this repository as of **30.12.2026** are

| Binary | version | source code | comment |
| ---| ---| ---| --------------
| gdb18.1/*  | 18.1 | https://sourceware.org/gdb/ | see <a href="#gdb">below</a> for details | 
| static_gdb18.1/*  | 18.1 | https://sourceware.org/gdb/ | statically linked gdb binaries |
| 7zz_26.07_static  | 26.07 | https://www.7-zip.org | this is a statically linked binary |
| 7zz_26.07 | 26.07 | https://www.7-zip.org | |
| aapt2 | | |
| avc2inect | 1.3.4 | https://github.com/bnsmb/Tools-for-Android | a tool to convert avc:denied<br>messages to commands for<br>magiskpolicy or sepolicy-inject | 
| bash | 5.2.37|  https://www.gnu.org/software/bash/ | dynamically linked for the <br>Android OS libraries |
| bash-static | 5.2.37|  https://www.gnu.org/software/bash/ | this is a statically linked binary |
| bash-static-stripped  | 5.2.37|  https://www.gnu.org/software/bash/ | This is statically linked and stripped <br>binary |
| bat | 0.27.0 | https://github.com/sharkdp/bat | bat is a replacement for cat |
| bc | 1.08.1 | https://www.gnu.org/software/bc/ | |
| bmore | 1.5.0 | https://bvi.sourceforge.net/ |  |
| bmore.static | 1.5.0 | https://bvi.sourceforge.net/ | this is a statically linked binary | 
| bpftool_5.16.0 | 5.16.0 | | bpftool compiled with the source code<br>from /e/ 4.0 (= Android 16) and the kernel files for <br>the ASUS Zenfone 8 | 
| bpftool_static_5.16.0 | 5.16.0 | | bpftool compiled with the source code<br>from /e/ 4.0 (= Android 16) <br>and the kernel <br>files for the ASUS Zenfone 8 <br> this is a statically linked binary|
| btop-1.4.7-v1.0.1 | 1.4.7-v1.0.1 for Android | https://github.com/aristocratos/btop | btop can be used by any user now.<br> However, btop needs root <br>access or permissive <br>SElinux mode to read the<br> network statistics.<br> When started by a non-root user with SELinux enabled, <br>btop prints "[limited]" after the IP address. <br> see [here](http://bnsmb.de/Magisk_Modules.html#Documentation_for_the_Magisk_Module_with_btop) for the documentation|
| bvi | 1.5.0 | https://bvi.sourceforge.net/ | |
| bvi.static | 1.5.0 | https://bvi.sourceforge.net/ | this is a statically linked binary |
| cpio | 2.15 | https://www.gnu.org/software/cpio/ |  |
| curl | 8.24.0 |  https://github.com/curl/curl |  |
| darkhttpd | 1.17 | https://github.com/emikulic/darkhttpd | | 
| darkhttpd_static | 1.17 | https://github.com/emikulic/darkhttpd | this is a statically linked binary |
| dig | 9.11.37 | https://gitlab.isc.org/isc-projects/bind9 | dig is used for hostname resolution <br>via DNS (like nslookup)  |
| dog | 0.2.0 |  https://github.com/ogham/dog | dog is a replacement for dig or nslookup |
| dnsmasq | 2.92rc3 | https://thekelleys.org.uk/dnsmasq/doc.html | see http://bnsmb.de/Magisk_Modules.html#Documentation_for_the_Magisk_Module_with_dnsmasq or https://xdaforums.com/t/module-magisk-module-with-dnsmasq-for-the-android-os.4784807/ for the documentation |
| dmctl_binaries |  |  | dmctl binaries compiled for <br>Android 13, 14, 15, 16 and 17 |
| dua | 3.1.1 | https://github.com/Byron/dua-cli | dua is a replacement for du<br>This is a statically linked binary |
| dust | 1.2.9 | https://github.com/bootandy/dust | dust is a replacement for du | 
| eza | 0.23.5 | https://github.com/eza-community/eza | eza is a replacement for ls
| fd | 10.5.0 | https://github.com/sharkdp/fd | fd is a replacement for find |
| file | 5.48 | https://github.com/file/file | the binary uses a build-in<br> magic db; use the<br> parameter "-m" to use<br> another magic db |
| find | 4.9.0 | https://www.gnu.org/software/findutils/ | |  
| funzip | 3.94 | https://infozip.sourceforge.net/ | |
| fuser | 22.14 | https://github.com/acg/psmisc | | 
| gawk | 5.4.2 |  https://www.gnu.org/software/gawk/ | |
| gping | 1.21.0 | https://github.com/orf/gping | a graphical ping | |
| gunzip | 1.15 | https://www.gnu.org/software/gzip/ |  |
| gzip | 1.15 | https://www.gnu.org/software/gzip/ |  |
| htop_3.5.3 | 3.5.3 | https://github.com/htop-dev/htop | |
| htop_static_3.5.3 | 3.5.3 | https://github.com/htop-dev/htop | This is a statically linked binary|
| jq-1.7.1 | 1.7.1 | https://jqlang.org/ | | 
| klllall | 22.14 | https://github.com/acg/psmisc | | 
| load_policy   | | https://github.com/bnsmb/Tools-for-Android | a tool to reload the SELinux<br>policies in Android | 
| lpadd | | | |
| less | 710 | https://ftp.gnu.org/gnu/less/ | lesskey is not necessary<br> anymore with this version|
| lessecho | 1.15 | https://ftp.gnu.org/gnu/less/ | |
| losetup | util-linux 2.40 | https://github.com/util-linux/util-linux/ | this is a statically linked binary |
| lpdump | | | | 
| ltrace | 0.8.1 | https://ltrace.org/ | | 
| ltrace_static | 0.8.1 | https://ltrace.org | this is a statically linked binary |
| mkfs.ext3 | 1.47.2 | https://git.kernel.org/pub/scm/fs/ext2/e2fsprogs.git | | 
| mkfs.ext4 |1.47.2 | https://git.kernel.org/pub/scm/fs/ext2/e2fsprogs.git | | 
| mksh | @(#)MIRBSD KSH R59 2025/12/23 | https://github.com/MirBSD/mksh | | 
| mount | util-linux 2.40 | https://github.com/util-linux/util-linux/ | this is a statically linked binary |
| mount_dynamic_partitions | 1.1.0 | https://github.com/bnsmb/parse-android-dynparts-for-Android | http://bnsmb.de/My_HowTos_for_Android.html#How_to_mount_the_root_filesystem__and_other_dynamic_partitions_in_Android_in_readwrite_mode
| nano 9.4 | 9.4 | https://www.nano-editor.org/git.php | |
| nano_static_9.3 | 9.3 | https://www.nano-editor.org/git.php | this is a statically linked binary|
| patchelf | 0.19.1 | https://github.com/nixos/patchelf | this is a statically linked binary | 
| ncat  | 7.93 | https://nmap.org/ncat/ | | 
| ngrep-v1.49.0 | 1.49.0 | https://github.com/jpr5/ngrep| |
| nmon | 16t | https://nmon.sourceforge.io/pmwiki.php |  |
| openssl-3.5.8 | 3.5.8 |  https://github.com/openssl/openssl | OpenSSL 3.5 is an LTS version |
| openssl-4.0.0 | 4.0.0 | https://github.com/openssl/openssl | |
| openvpn-2.7.7 | 2.7.7 | https://openvpn.net/ | | 
| pagemon | 0.02.06 | https://github.com/ColinIanKing/pagemon | |
| patchelf | 0.19.1 | https://github.com/nixos/patchelf | this is a statically linked binary | 
| pgrep-3.3.17 | 3.3.17 | https://sourceforge.net/projects/procps-ng/files/Production/procps-ng-3.3.17.tar.xz | |
| pigz | 2.8 | https://zlib.net/pigz/ | |
| pik-v1.0.1-android | v1.0.1-android | https://github.com/bnsmb/Tools-for-Android/tree/main/pik | an interactive process killer<br> the original source code is here<br>https://github.com/jacek-kurlit/pik | 
| pmap-3.3.17 | 3.3.17 | https://sourceforge.net/projects/procps-ng/files/Production/procps-ng-3.3.17.tar.xz | | 
| procs | 0.14.12 | https://github.com/dalance/procs | procs is a replacement for ps |
| protoc-32.1.0 | 32.1.0 | https://github.com/protocolbuffers/protobuf | | 
| ps-3.3.17 | 3.3.17 | https://sourceforge.net/projects/procps-ng/files/Production/procps-ng-3.3.17.tar.xz | | 
| pstree | 22.14 | https://github.com/acg/psmisc | | 
| rgpr | 0.17.1 | https://github.com/acheronfail/repgrep | an interactive grep using ripgrep | | 
| ripgrep | 16.0.0 | https://github.com/BurntSushi/ripgrep | ripgrep is a recursively searching grep | 
| rsync-3.5.1| 3.5.1 | https://github.com/RsyncProject/rsync | |
| script | 2.48 | https://github.com/util-linux/util-linux/ | |
| sepolicy-inject |  | |
| socat-1.8.1.3 | 1.8.1.3 | http://www.dest-unreach.org/socat  | |
| sqlite3-3.53.4 | 3.53.4 | https://github.com/sqlite/sqlite/ |  |
| sqlite3-3.51.3.static | 3.51.3 | https://github.com/sqlite/sqlite/ | this is a statically linked binary |
| strace-7.3 | 7.3 | https://github.com/strace | | 
| stunnel-5.82 | 5.82 | https://www.stunnel.org/ | | 
| stunnel_static | 5.77 | https://www.stunnel.org/ | this is a statically linked binary |
| swapon | 2.42.1 | https://www.kernel.org/pub/linux/utils/util-linux/ | the binaries requires root access<br>or a SELinux rule<br>to allow access to /proc
| tcpdump | 4.99.7 | https://www.tcpdump.org/ | |
| tmux | 3.8b for Android | https://github.com/tmux/tmux  | see <a href="#tmux">below</a> for additional infos | 
| tmux_3.8a_static | 3.8a |  https://github.com/tmux/tmux  | this is a statically linked binary | 
| top-3.3.17 |  3.3.17 | https://sourceforge.net/projects/procps-ng/files/Production/procps-ng-3.3.17.tar.xz | |
| toybox_with_debug_infos | 0.8.11-android | | toybox binary compiled with debug infos |
| umount | util-linux 2.40 | https://github.com/util-linux/util-linux/ | this is a statically linked binary |
| unfsd | 0.11.0 | https://github.com/unfs3/unfs3 | a userland NFS v3 daemon; <br> see [here](http://bnsmb.de/Magisk_Modules.html#Documentation_for_the_Magisk_Module_with_unfsd3) or this [post](https://xdaforums.com/t/guide-how-to-share-directories-on-the-phone-running-android-via-nfs-as-non-root-user.4756743/) in XDA| 
| unrar_7.23| 7.23 | | | 
| unzip | 5.52 | https://infozip.sourceforge.net/ | |
| unzipsfx | 5.52 | https://infozip.sourceforge.net/ | |
| vim-9.2.1588.static | 9.2_1588 | https://github.com/vim/vim  | this is a statically linked binary|
| vim-9.2.1588 | 9.2_1588 | https://github.com/vim/vim  | |
| vim-9.2.1588_with_perl_and_python | 9.2_1588 |  https://github.com/vim/vim | this is a dynamically linked binary<br>with embedded **Perl** <br>and **Python3** interpreter <br>see the <a href="#vim-9.2.1588_with_perl_and_python">details</a> below|
| wget2 | 2.3.0 | https://gitlab.com/gnuwget/wget2 | hsts is disabled - use<br> --hsts<br>to enable it<br>check certificates is disabled - use<br> --check-certificate=1 <br>to enable it|
| xcp | 0.24.8 | https://github.com/tarka/xcp | a companion for the cp command | 
| xxd | 9.1 | https://github.com/vim/vim  | |
| xz-5.8.5 | 5.8.5 | https://github.com/tukaani-project/xz | |
| zip | 3.0 | https://infozip.sourceforge.net/Zip.html | |
| zramctl | zramctl from util-linux 2.42.1 (android-1) | https://github.com/bnsmb/Tools-for-Android/tree/main/zramctl | zramctl with code modifications <br>to work in Android |
| zstd-1.6.0 | 1.6.0 | https://github.com/Facebook/zstd | zstd was build with legacy support<br>also included is the binary pzstd|

Older versions of some of the tools are in the sub directory [./archive](https://github.com/bnsmb/binaries-for-Android/tree/main/binaries/archive). 

----

Binaries for Android on **arm64** CPUs are also available in these repositories:

https://github.com/bnsmb/Magisk-Module-with-compression-tools-for-Android

https://github.com/bnsmb/Magisk-Module-with-Debug-tools

https://github.com/bnsmb/Magisk-Module-with-network-tools

A toolchain with **clang**, **gcc** and all other necessary tools to compile C and C++ programs for Android on an Android phone are available in this repository:

https://github.com/bnsmb/Magisk-Module-with-clang19

----

## Details

----

### <a name="gdb">gdb</a>

The **gdb_18.1** binary in the directory **gdb18.1/** was compiled with these settings:
```
[shell@localhost ~]$ echo "show config" | /data/local/tmp/gdb_18.1
GNU gdb (GDB) 18.1
Copyright (C) 2026 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
Type "show copying" and "show warranty" for details.
This GDB was configured as "aarch64-linux-android".
Type "show configuration" for configuration details.
For bug reporting instructions, please see:
<https://www.gnu.org/software/gdb/bugs/>.

+------------------------------------------------------------------------------+
Find the GDB manual online at:
http://www.gnu.org/software/gdb/documentation/.
| For help, type "help".                                                       |
Type "apropos word" to search for commands related to "word".
+------------------------------------------------------------------------------+

(gdb) This GDB was configured as follows:
   configure --host=aarch64-linux-android --target=aarch64-linux-android
	     --with-auto-load-dir=$debugdir:$datadir/auto-load
	     --with-auto-load-safe-path=$debugdir:$datadir/auto-load
	     --with-expat
	     --with-gdb-datadir=/system/usr/share/gdb (relocatable)
	     --with-jit-reader-dir=/system/usr/lib/gdb (relocatable)
	     --without-libunwind-ia64
	     --with-lzma
	     --without-intel-pt
	     --with-xxhash
	     --without-python
	     --without-python-libdir
	     --without-debuginfod
	     --with-curses
	     --without-guile
	     --without-amd-dbgapi
	     --disable-source-highlight
	     --enable-threading
	     --enable-tui
	     --with-system-readline
	     --with-separate-debug-dir=/system/usr/lib/debug (relocatable)

("Relocatable" means the directory can be moved with the GDB installation
tree, and GDB will still find it.)

GNU Readline library version: 8.2	(system)
(gdb) [shell@localhost ~]$ 
```

There is also a **gdb** binary with **Python** support in the directory **./gdb18.1**:

**gdb_18.1_with_python**

To take advantage of the the full Python support in this **gdb** binary, download the tar file containing the Python module required for gdb, **./gdb18.1/gdb_python_module.tar** from this repository, copy the tar file to the phone, unpack the tar file in a writable directory, and run **gdb** as follows:

```
[shell@localhost /data/local/tmp]$ /data/local/tmp/gdb_18.1_with_python  --data-directory=$PWD -batch -ex 'python import sys; print("Python support works, Python " + sys.version)'
Python support works, Python 3.15.0 (main, Oct 14 2026, 07:31:22) [Clang 18.0.3 (https://android.googlesource.com/toolchain/llvm-project d8003a456
[shell@localhost /data/local/tmp]$ 
```
(the value for the parameter **--data-directory** is the directory with the **./python** directory from the tar archive)

or like this:

```
[shell@localhost /data/local/tmp]$ PYTHONPATH=/data/local/tmp/python   /data/local/tmp/gdb_18.1_with_python  -batch -ex 'python import sys; print("Python support works, Python " + sys.version)'
Python support works, Python 3.15.0 (main, Oct 14 2026, 07:31:22) [Clang 18.0.3 (https://android.googlesource.com/toolchain/llvm-project d8003a456
[shell@localhost /data/local/tmp]$ 
```
(**PYTHONPATH** is the **./python** directory from the tar archive)





----

### <a name="tmux">tmux</a>

To use the **<a href="https://github.com/tmux/tmux/wiki">tmux</a>** binary as user **shell**, the SELinux permissions 

```
"allow shell shell_data_file sock_file { create getattr setattr write unlink }"  
"allow shell devpts chr_file { read write open }" 
```
are required; without these permissions **root** access is necessary to run **tmux** in an adb session

I've modified the **tmux** binary in this repository so that it can be run both in an adb shell and in other terminal programs available for Android.
The **tmux** binary therefore also outputs a modified version string:

```
ASUS_I006D:/ $ /data/local/tmp/tmux -V
tmux 3.8b for Android
ASUS_I006D:/ $ 
```

**tmux** defines these default values for the environment variables used by **tmux**.


If the environment variable **TERMINFO** is unset or empty, **tmux** sets it to the first existing directory from this list:

1. `/data/local/tmp/usr/share/terminfo`
2. `/data/local/tmp/sysroot/etc/terminfo`
3. `/system/etc/terminfo`
4. `/system_ext/etc/terminfo`
5. `/product/etc/terminfo`

If no candidate exists, **tmux** prints an error to `stderr` and returns `1`. The error message lists all searched directories.


If the environment variable  **TERM** is unset or empty, **tmux** sets it to:

```
xterm-256color
```

An existing non-empty **TERM** is left untouched.


If the environment variable **TMUX_TMPDIR** is unset or empty, **tmux** tries to determine a usable directory in this order:

1. `TMPDIR` (if set, non-empty, exists, and a Unix-domain socket can be created in it)
2. `TMP` (same checks as `TMPDIR`)
3. First usable directory from this list:
   - `/tmp`
   - `/data/local/tmp/sysroot/var/tmp`
   - `/data/local/tmp`

A candidate is only accepted if a Unix-domain socket can actually be created and removed inside it (via `bind()` + `unlink()`). This matches what **tmux** requires at runtime. Directories where the current user cannot create a socket are skipped.

If no usable directory is found, tmux logs the failure (with `VERBOSE`) and returns `1`.

If the environment variable **HOME** is unset, empty, or set to **/**, **tmux** sets it to the first existing directory from this list:

1. `/data/local/tmp/sysroot/home/<username>` 
2. `/data/local/tmp`
3. `$TMUX_TMPDIR` (if set and non-empty)

If none of the candidates exist, **tmux** falls back to `/data/local/tmp`

Note: **TMUX_TMPDIR** is resolved before **HOME**

You can set the environment variable **VERBOSE** to any non-empty value before starting **tmux** to print the resolved environment variables to `stderr`:

```sh
ASUS_I006D:/ $ VERBOSE=0 /data/local/tmp/tmux -V                                                                                                                                                                
tmux: using TMUX_TMPDIR=/data/local/tmp (from TMPDIR)
tmux: using HOME=/data/local/tmp/sysroot/home/shell
HOME=/data/local/tmp/sysroot/home/shell
TERM=xterm-256color
TERMINFO=/system_ext/etc/terminfo
TMUX_TMPDIR=/data/local/tmp
tmux 3.8b for Android
ASUS_I006D:/ $ 
```

**VERBOSE** only controls diagnostic output. The **TERMINFO**-missing error is always printed, because it is a fatal condition.

----

### <a name="vim-9.2.1588_with_perl_and_python">vim-9.2.1588_with_perl_and_python</a> 

**vim-9.2.1588_with_perl_and_python** is a **<a href="https://www.vim.org/">vim</a>** binary with embedded **Perl** and **Python3** interpreter

```
[shell@localhost ~]$ vim --version
VIM - Vi IMproved 9.2 (2026 Feb 14, compiled Dec 26 2026 17:49:30)
Included patches: 1-1588
Compiled by shell@localhost
Huge version without GUI.  Features included (+) or not (-):
+acl                +find_in_path       -mouseshape         -tag_old_static
+arabic             +float              +multi_byte         -tcl
+autochdir          +folding            +multi_lang         +termguicolors
+autocmd            -footer             -mzscheme           +terminal
-autoservername     +fork()             +netbeans_intg      +terminfo
-balloon_eval       -gettext            +num64              +termresponse
+balloon_eval_term  -hangul_input       +packages           +textobjects
-browse             +iconv              -pango              +textprop
++builtin_terms     -image              +path_extra         +timers
+byte_offset        -image_popup        +perl               +title
+channel            +insert_expand      +persistent_undo    -toolbar
+cindent            +ipv6               +popupwin           +user_commands
+clientserver       +job                +postscript         +vartabs
-clipboard          +jumplist           +printer            +vertsplit
+clipboard_provider +keymap             +profile            +vim9script
+cmdline_compl      +lambda             -python             +viminfo
+cmdline_hist       +langmap            +python3            +virtualedit
+cmdline_info       +libcall            +quickfix           +visual
+comments           +linebreak          +reltime            +visualextra
+conceal            +lispindent         +rightleft          +vreplace
+cryptv             +listcmds           -ruby               -wayland
+cscope             +localmap           +scrollbind         -wayland_clipboard
+cursorbind         -lua                +signs              +wildignore
+cursorshape        +menu               +smartindent        +wildmenu
+dialog_con         +mksession          +socketserver       +windows
+diff               +modify_fname       +sodium             +writebackup
+digraphs           +mouse              -sound              -X11
-dnd                +mouse_dec          +spell              +xattr
-ebcdic             -mouse_gpm          +startuptime        -xfontset
+emacs_tags         -mouse_jsbterm      +statusline         -xim
+eval               +mouse_netterm      -sun_workshop       -xpm
+ex_extra           +mouse_sgr          +syntax             -xsmp
+extra_search       -mouse_sysmouse     +tabpanel           -xterm_clipboard
-farsi              +mouse_urxvt        -tag_any_white      -xterm_save
+file_in_path       +mouse_xterm        +tag_binary         
   system vimrc file: "$VIM/vimrc"
     user vimrc file: "$HOME/.vimrc"
 2nd user vimrc file: "~/.vim/vimrc"
 3rd user vimrc file: "~/.config/vim/vimrc"
      user exrc file: "$HOME/.exrc"
       defaults file: "$VIMRUNTIME/defaults.vim"
  fall-back for $VIM: "/data/local/tmp/sysroot/usr/share/vim"
Compilation: /data/local/tmp/sysroot/usr/clang19/bin/clang -c -I. -Iproto -DHAVE_CONFIG_H -I/data/local/tmp/sysroot/usr/include -I/data/local/tmp/sysroot/usr/clang19/include -I/data/local/tmp/sysroot/usr/ndk/r27d/include -I/data/local/tmp/sysroot/usr/ndk/r27d/sysroot/usr/include/aarch64-linux-android -I/data/local/tmp/sysroot/usr/ndk/r27d/sysroot/usr/include -I/data/local/tmp/develop/sysroot/usr/include --sysroot=/data/local/tmp/sysroot/usr/ndk/r27d/sysroot --target=aarch64-linux-android31 -I/data/local/tmp/develop/sysroot/usr/include -I/data/local/tmp/sysroot/usr/include -I/data/local/tmp/sysroot/usr/clang19/include -I/data/local/tmp/sysroot/usr/ndk/r27d/include -I/data/local/tmp/sysroot/usr/ndk/r27d/sysroot/usr/include/aarch64-linux-android -I/data/local/tmp/sysroot/usr/ndk/r27d/sysroot/usr/include -I/data/local/tmp/develop/sysroot/usr/include --sysroot=/data/local/tmp/sysroot/usr/ndk/r27d/sysroot --target=aarch64-linux-android31 -Wno-implicit-function-declaration -Wno-int-conversion -D_REENTRANT -U_FORTIFY_SOURCE -D_FORTIFY_SOURCE=1 
Linking: /data/local/tmp/sysroot/usr/clang19/bin/clang -Wl,-E -L/data/local/tmp/sysroot/usr/lib -L/data/local/tmp/sysroot/usr/ndk/r27d/sysroot/usr/lib/aarch64-linux-android/31 -L/data/local/tmp/sysroot/usr/ndk/r27d/sysroot/usr/lib/aarch64-linux-android -L/data/local/tmp/develop/sysroot/usr/lib -B/data/local/tmp/sysroot/usr/ndk/r27d/sysroot/usr/lib/aarch64-linux-android/31/ --sysroot=/data/local/tmp/sysroot/usr/ndk/r27d/sysroot -lc -Wl,--as-needed -o vim -lm -lncurses -L/data/local/tmp/develop/sysroot/usr/lib -lsodium -liconv -Wl,-E -fPIC -L/data/local/tmp/sysroot/usr/lib -L/data/local/tmp/sysroot/usr/ndk/r27d/sysroot/usr/lib/aarch64-linux-android/31 -L/data/local/tmp/sysroot/usr/ndk/r27d/sysroot/usr/lib/aarch64-linux-android -L/data/local/tmp/develop/sysroot/usr/lib -B/data/local/tmp/sysroot/usr/ndk/r27d/sysroot/usr/lib/aarch64-linux-android/31/ --sysroot=/data/local/tmp/sysroot/usr/ndk/r27d/sysroot -L/data/local/tmp/develop/perl_sysroot/lib -fstack-protector-strong -L/data/local/tmp/sysroot/usr/lib/perl5/5.44.0/aarch64-linux-android/CORE -lperl -ldl -lm -lcrypt -lc -lz -ldl -lm -lcrypt -lc -lz -L/data/local/tmp/sysroot/usr/lib/python3.15/config-3.15-aarch64-linux-android -lpython3.15 -ldl -llog -lm 
[shell@localhost ~]$
```

The **vim** binary is dynamically linked but only for the standard Android OS libraries (the **Perl** interpreter and the **Python3** interpreter are statically linked into the **vim** executable):

```
[clang19 toolchain] [shell@localhost /]$ ls -lh /data/local/tmp/bin/vim
-rwxr-xr-x 1 shell shell 16M 2026-12-27 08:25 /data/local/tmp/bin/vim
[clang19 toolchain] [shell@localhost /]$ 

[clang19 toolchain] [shell@localhost /]$ file /data/local/tmp/bin/vim
/data/local/tmp/bin/vim: ELF shared object, 64-bit LSB arm64, dynamic (/system/bin/linker64), for Android 31, built by NDK r27d (13750724), stripped
[clang19 toolchain] [shell@localhost /]$ 

[clang19 toolchain] [shell@localhost /]$ myldd /data/local/tmp/bin/vim

# Executing ldd "/data/local/tmp/bin/vim" 
    linux-vdso.so.1 => [vdso] (0x79b9659000)
    libc.so => /apex/com.android.runtime/lib64/bionic/libc.so (0x79b5cd8000)
    libm.so => /apex/com.android.runtime/lib64/bionic/libm.so (0x79b5e03000)
    libdl.so => /apex/com.android.runtime/lib64/bionic/libdl.so (0x79b5c71000)
    liblog.so => /system/lib64/liblog.so (0x79b5c90000)
    libc++.so => /system/lib64/libc++.so (0x79b4a6f000)
[clang19 toolchain] [shell@localhost /]$
```


**Tests**

**Perl:**

The embedded Perl interpreter is **Perl 5.44**:

```
[shell@localhost ~]$ vim -es -u NONE -c 'redir => g:o' -c 'silent perl VIM::Msg("EMBEDDED_PERL_OK " . $^V . " vim=" . VIM::Eval("v:version"))' -c 'redir END' -c 'call writefile(split(g:o,"\n"), "/dev/stdout")' -c 'qa!'
EMBEDDED_PERL_OK v5.44.0 vim=902
[shell@localhost ~]$
```

The default include path for the embedded Perl is:
```
[shell@localhost ~]$ vim -es -u NONE -c 'redir => g:o' -c 'silent perl print "EMBEDDED=" . (defined(&VIM::Msg) ? "YES" : "NO") . "\n"; print "PERL_VERSION=$^V\n"; print "INC:\n" . join("\n", @INC)' -c 'redir END' -c 'call writefile(split(g:o,"\n"), "/dev/stdout")' -c 'qa!'
EMBEDDED=YES
PERL_VERSION=v5.44.0
INC:
/data/local/tmp/sysroot/usr/lib/perl5/site_perl/5.44.0/aarch64-linux-android/
/data/local/tmp/sysroot/usr/lib/perl5/5.44.0/aarch64-linux-android
/data/local/tmp/sysroot/usr/lib/perl5/5.44.0/aarch64-linux-android
/data/local/tmp/sysroot/usr/lib/perl5/5.44.0
/data/local/tmp/sysroot/usr/lib/perl5/site_perl/5.44.0/aarch64-linux-android
/data/local/tmp/sysroot/usr/lib/perl5/site_perl/5.44.0
../lib/perl5/5.44.0/aarch64-linux-android
../lib/perl5/5.44.0
[shell@localhost ~]$
```

**Python3:**

The embedded Python interpreter is **Python 3.15**:

```
[shell@localhost ~]$ vim -es -u NONE -c 'redir => g:o' -c 'silent python3 import vim, sys; print("EMBEDDED_PY3_OK py=" + sys.version.split()[0] + " vim=" + vim.eval("v:version"))' -c 'redir END' -c 'call writefile(split(g:o,"\n"), "/dev/stdout")' -c 'qa!'
EMBEDDED_PY3_OK py=3.15.0 vim=902
[shell@localhost ~]$
```

I've adapted the code for **vim** to set default values for the environment variables used by **vim**:

If the environment variable **TERMINFO** is not set, **vim** sets **TERMINFO** to the first existing directory from this list:

    /data/local/tmp/usr/share/terminfo
    /data/local/tmp/sysroot/etc/terminfo
    /system/etc/terminfo
    /system_ext/etc/terminfo
    /product/etc/terminfo


**vim** sets the environment variable **TERM** to **xterm-256color** if it is not defined.

If the environment variable **HOME** is not set or is set to “**/**”, **vim** set the variable **HOME** to the directory **/data/local/tmp/sysroot/home/\<username\>**; if this directory does not exist, **/data/local/tmp** is used.

If the environment variable **VIMRUNTIME** is not set, **vim** sets **VIMRUNTIME** to the first existing directory from this list:

    ./vim
    $HOME/vim
    /data/local/tmp/sysroot/usr/share/vim/vim92
    /data/local/tmp/sysroot/usr/share/vim
    /system/usr/share/vim
    /system_ext/usr/share/vim
    /product/usr/share/vim

Set the environment variable **VERBOSE** to any value before starting **vim** to print the value of these environment variables, example:
```
[shell@localhost ~]$ VERBOSE=0 vim --version >/dev/null
HOME=/data/local/tmp/sysroot/home/shell
TERM=xterm-256color
TERMINFO=/data/local/tmp/sysroot/usr/share/terminfo
VIMRUNTIME=/data/local/tmp/sysroot/usr/share/vim/vim92
[shell@localhost ~]$ 
```

----

## Notes

The files **openssh_9.9p2_v1.0.0.tar.gz**, **openssh_9.9p1_v1.1.0.tar.gz**, and **openssh_10.0p2_v1.2.0.tar.gz** in the directory **tar_files** contain **OpenSSH binaries and files** for the Android operating system, which can be installed in the directory **/data/local/tmp**  so that the user **shell** can start an **sshd** on the phone.


see 

[http://bnsmb.de/My_HowTos_for_Android.html#How_to_connect_to_Android_via_ssh_as_user_shell_without_root_access](http://bnsmb.de/My_HowTos_for_Android.html#How_to_connect_to_Android_via_ssh_as_user_shell_without_root_access)

or


[https://xdaforums.com/t/guide-how-to-connect-to-android-via-ssh-as-user-shell-without-root-access.4707534/](https://xdaforums.com/t/guide-how-to-connect-to-android-via-ssh-as-user-shell-without-root-access.4707534/)

for details

-------

The tar files **terminfo.tar** and **terminfo_without_hardlinks.tar** contain **terminfo databases**. Terminfo databases are required by programs that have been compiled with **ncurses** or a similar library (such as **gdb**).
Not all Android versions contain a terminfo database. To use one of these terminfo databases, extract the tar file in the directdory **/data/local/tmp** on the phone and set the environment variables **TERMINFO** and **TERM**, e.g.

```
export TERMINFO=/data/local/tmp/terminfo
export TERM=vt100
```

----

**Update 24.02.2026**

see this post 

[https://xdaforums.com/t/exe-static-linux-binaries-for-arm-android-cryptsetup-encfs-f2fs-tools-testdisk-photorec.3709380/](https://xdaforums.com/t/exe-static-linux-binaries-for-arm-android-cryptsetup-encfs-f2fs-tools-testdisk-photorec.3709380/)

for a list of other available Unix binaries for Android

----



