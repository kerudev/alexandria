# manjaro/pacman

When I use `pacman` or `yay`, I find myself not knowing what flags to use most
of the time. There are two kinds of flags in `pacman`: operations and options.

The first ones are defined by a cap (`-S`, `-Q`, ...), while the second ones
can be lowercase or full words (`-r`, `--needed`, ...).

<!-- index-start -->
## Index

- [Operations](#operations)
  - [query](#query)
  - [files](#files)
  - [sync](#sync)
  - [update](#update)
  - [remove](#remove)
- [Options](#options)
  - [Global](#global)
  - [Query (-Q)](#query--q)
  - [Sync (-S)](#sync--s)
  - [Upgrade (-S, -U)](#upgrade--s--u)
  - [Remove (-R)](#remove--r)
- [Commands](#commands)
- [References](#references)
<!-- index-end -->

## Operations

### query

`pacman -Q/--query [options] [package(s)]` queries the package database. Prints
the installed packages, their files, metadata (dependencies, conflicts, install
date, size, ...). If no package is provided, all are listed.

### files

`pacman -F/--files [options] [file(s)]` queries the files database. Prints the
packages owning certain files, or files owning certain packages.

### sync

`pacman -S/--sync [options] [package(s)]` synchronizes packages, which are
installed from remote repositories (typically AUR). It installs packages (and
dependencies) and package groups. It also allows you to provide the version of
the package, which must follow one of these schemas:

- Alphanumeric: 1.0a < 1.0beta < 1.0p < 1.0pre < 1.0rc < 1.0 < 1.0.a < 1.0.1
- Numeric: 1 < 1.0 < 1.1 < 1.1.1 < 1.2 < 2.0 < 3.0.0

### update

`pacman -U/--upgrade [options] <URL/path>` upgrades or adds packages to the
system and install required dependencies.

### remove

`pacman -R/--remove [options] <package(s)>` removes packages from the system

## Options

### Global

- `<operation> --noconfirm`: bypass all “Are you sure?” messages.

### Query (-Q)

- `-d/--deps`: displays packages installed as dependencies.

- `-e/--explicit`: displays implicitly installed packages.

- `-i/--info`: displays info of an installed package.

```sh
$ pacman -Qi bash

Name            : bash
Version         : 5.3.20-1
Description     : The GNU Bourne Again shell
Architecture    : x86_64
URL             : https://www.gnu.org/software/bash/bash.html
Licenses        : GPL-3.0-or-later
Groups          : None
Provides        : sh
Depends On      : readline  libreadline.so=8-64  glibc  ncurses
Optional Deps   : bash-completion: for tab completion
Required By     : 7zip  acpid  alsa-utils  apparmor  apt  at-spi2-core  atop  audit  autoconf  automake  avahi  bamf  base  bind  bison  blender  btrfsmaintenance  bzip2  ca-certificates-utils  cairo  cpupower
                  cronie  cups-filters  db  db5.3  dconf  deja-dup  device-mapper  diffutils  djvulibre  dkms  dtc  e2fsprogs  elfutils  fakeroot  fftw  firefox  flatpak  flex  fontconfig  foomatic-db-engine
                  fwupd  gamemode  gawk  gdb  gdbm  gdm  gettext  ghostscript  glib2  gnome-extensions-app  gnome-settings-daemon  gnome-shell  gnuchess  gnupg  gparted  gpm  grub  gtk-update-icon-cache  gtk4
                  gzip  hdf5  hunspell  icu  ijs  intel-oneapi-common  intel-oneapi-openmp  intel-oneapi-tbb  iptables  java-runtime-common  js140  keyutils  krb5  libassuan  libcups  libdca  libftdi
                  libgpg-error  libgphoto2  libksba  libmakepkg-dropins  libmbim  libnet  liboggz  libpcap  libpng  libpulse  libqmi  libteam  libtool  libusb-compat  libvirt  libxml2  libxslt  lm_sensors
                  lrzip  lsb-release  lvm2  man-db  mbedtls3  mingw-w64-gcc  miniupnpc  mjpegtools  mkinitcpio  modemmanager  neofetch  netpbm  networkmanager  nfs-utils  npth  nspr  nss  os-prober  ostree
                  pacman  pahole  papirus-folders  pass  pcre  plymouth  r  rdma-core  rust  sane  source-highlight  spirv-tools  srt  steam  system-config-printer  systemd  taglib  texinfo  unzip  vlc  vlc-cli
                  vlc-gui-qt  vpnc  webapp-manager  which  wireless-regdb  wxwidgets-gtk3  xapp  xdg-utils  xfsprogs  xmlsec  xorg-server  xz
Optional For    : alsa-oss  mdadm  ncurses  openssh  pcre2  tzdata  usbutils  vim-runtime
Conflicts With  : bashrc-manjaro
Replaces        : bashrc-manjaro
Installed Size  : 9.59 MiB
Packager        : Mark Wagie <mark@manjaro.org>
Build Date      : dom 20 sep 2026 15:43:11
Install Date    : vie 30 oct 2026 09:08:59
Install Reason  : Installed as a dependency for another package
Install Script  : Yes
Validated By    : Signature
```

- `-o/--owns <file>`: displays the package that owns a file.

```sh
$ pacman -Qo bash
/usr/bin/bash is owned by bash 5.3.20-1
```

- `-q/--quiet`: only shows package names.

- `-t/--unrequired`: prints packages neither required nor optionally required
  by installed packages (orphans).

  Use `-tt` to include packages which are optionally required package.

### Sync (-S)

- `-c/--clean`: removes packages that are no longer installed from cache and
  unused sync databases.

  Use `-cc` to remove all files from the cache.

- `-s/--search [regex]`: searches a match on package names or descriptions.

- `-u/--sysupgrade`: upgrades out-of-date packages. A list of packages to
  upgrade is presented.

  Use `-uu` to enable downgrades (useful when switching from a testing
  repository to a stable one).

- `-y/--refresh`: downloads a copy of the master package databases (`repo.db`)
  from the server(s) defined in `pacman.conf(5)`.

  Use `-yy` to force a refresh of all package databases.

### Upgrade (-S, -U)

- `--needed <name>`: doesn't reinstall up-to-date targets.

### Remove (-R)

- `-c/--cascade`: remove all target packages and packages that depend on them.

- `-n/--nosave`: ignore file backups (when a file is removed, the database is
  checked to see if it should be renamed with a `.pacsave` extension).

- `-s/--recursive`: remove each target and their dependencies, provided that:
  - (A) They are not required by other packages.
  - (B) They were not explicitly installed by the user.

  Use `-ss` to omit condition (B).

## Commands

- `-Qdtq`: queries orphan, unneeded packages.

- `-Syu`: update packages.

- `-Syu [name]`: install a package, and update package list.

- `-Rns [name]`: uninstalls unneeded packages and their dependencies.

- `-Rsc [name]`: uninstalls packages and avoids leaving orphans.

- `pacman -Rns $(pacman -Qdtq)`: uninstalls orphan packages.

## References

- Official docs: https://wiki.archlinux.org/title/Pacman
- CheatSheet (Gist): https://gist.github.com/HFTrader/4fb15d461d86634fd1cba5d251ca7925
- CheatSheet (DevHints): https://devhints.io/pacman
