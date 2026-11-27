# how-to/install/flutter

This file will teach you how to manually install Flutter.

Q. Why would you install Flutter manually?

A. You can also do it via a VSCode extension, but I'm not a fan of that method:

1. I like to be in control of what I install.
2. In case your extensions are on sync with other devices where you've logged
   into VSCode, that would cause every device to install Flutter.
3. You maybe don't even use VSCode!

<!-- index-start -->
## Index

- [Prerequisites](#prerequisites)
- [Steps](#steps)
- [Verification](#verification)
<!-- index-end -->

## Prerequisites

- curl
- git
- unzip
- xz-utils
- zip
- libglu1-mesa

On a `Debian` based distro:

```sh
sudo apt-get update -y && sudo apt-get upgrade -y
sudo apt-get install -y curl git unzip xz-utils zip libglu1-mesa
```

On an `Arch` based distro:

```sh
sudo pacman -Syu --noconfirm
sudo pacman -S --needed --noconfirm curl git unzip xz zip glu
```

## Steps

Official installation guide: https://docs.flutter.dev/install/manual

Flutter's installation is not an ordinary one, as it just download's the GitHub
repo's code on a `tar` file that you untar. It's worth mentioning that it also
includes its own `dart` version to avoid incompatibilities.

1. Install the `tar` file (change version if needed):

```sh
wget -P ~/Downloads https://storage.googleapis.com/flutter_infra_release/releases/stable/linux/flutter_linux_3.47.5-stable.tar.xz
```

2. Create Flutter's directory:

```sh
mkdir ~/develop
```

3. Untar the file:

```sh
tar -xf ~/Downloads/flutter_linux_3.47.3-stable.tar.xz -C ~/develop
```

4. Remove the trash that comes with it for hygiene `;)`:

```sh
cd ~/develop/flutter
rm -rf .agents
rm -rf .claude
rm -rf .gemini
rm -rf agent-artifacts
```

5. Add `flutter` and `dart` to your environment:

```sh
echo 'export PATH="~/develop/flutter/bin:$PATH"' >> ~/.bashrc
```

## Verification

1. Reload shell and validate:

```sh
flutter --version
dart --version
```

2. Disable analytics, also for hygiene `;)`:

```sh
flutter --disable-analytics
```

3. Run the `doctor` to know if everything is ready. It tells you if you need to
do some extra set up for running on Chrome, Android, Linux or other platforms:

```sh
flutter doctor
```
