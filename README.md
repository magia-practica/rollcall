# Roll Call

See, name and wake the devices on your network. For Mac, Windows and Linux.

**[See what it does](https://magia-practica.github.io/rollcall/)** · **[Download](https://github.com/magia-practica/rollcall/releases)**

- **macOS** (11 or newer, Apple silicon and Intel): with [Homebrew](https://brew.sh), `brew trust magia-practica/rollcall` and then `brew install --cask magia-practica/rollcall/roll-call`. Or open the disk image and drag `Roll Call` to Applications. When it asks to find devices on your local network, choose **Allow**: without that, macOS hides makers and devices can't be woken.
- **Windows** (64-bit): run `Roll-Call-Windows.msi`, which adds Roll Call to the Start menu. If SmartScreen appears, choose **More info**, then **Run anyway**. Or unzip `Roll-Call-Windows.zip` and open `Roll Call.exe`, with nothing to install.
- **Linux** (64-bit, Ubuntu 22.04 or similar and newer): on Ubuntu or Debian, `sudo apt install ./Roll-Call-Linux.deb`. On any Linux, `flatpak install --user Roll-Call-Linux.flatpak`. Or unpack `Roll-Call-Linux.tar.gz` and run `./roll-call`, which uses the `ip` and `ping` commands.

This repository holds the downloads and the website (in `docs`). Found a problem? [Tell us about it](https://github.com/magia-practica/rollcall/issues).

## Credits

Maker names come from the public IEEE registry. Fonts: Figtree and IBM Plex Mono, both under the SIL Open Font License. Icons: Phosphor (MIT).
