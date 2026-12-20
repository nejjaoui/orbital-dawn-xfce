# Orbital Dawn for XFCE

![Orbital Dawn XFCE desktop](refined.png)

A warm, lightweight retro-futuristic XFCE desktop with an original wallpaper, custom GTK and window theme, orange folder icons, a compact dock, and matching terminal colors.

[Download Orbital Dawn (ZIP)](Orbital-Dawn-XFCE.zip?raw=1)

## Requirements

Designed and tested on Debian 13 with XFCE, including XRDP sessions. Other distributions and XFCE versions may work but have not been tested.

Install the dependencies from Debian repositories:

```sh
sudo apt update
sudo apt install xfce4 greybird-gtk-theme papirus-icon-theme fonts-inter fonts-jetbrains-mono xfce4-places-plugin xfce4-terminal mousepad librsvg2-common xdg-user-dirs x11-xserver-utils python3
```

## Install

Download and extract the ZIP to your home directory. From a terminal inside your XFCE desktop session, run:

```sh
cd ~/Orbital-Dawn
./install.sh
```

Run the installer as your regular user, not root. Keep the extracted directory in place; the installed theme and wallpaper link to its files. The installer backs up your existing desktop settings.

## Restore your previous desktop

```sh
cd ~/Orbital-Dawn
./uninstall.sh
```

The rollback restores the saved XFCE settings and retains installed system packages. Keep your personal backup private; share the original ZIP instead.

## Credits

The theme is a custom derivative of Greybird; folder icons inherit from Papirus. Fonts come from Debian packages. The 1672×941 wallpaper is original generated artwork. See the included README for details and license references.
