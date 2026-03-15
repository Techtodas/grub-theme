# GRUB Theme – My First Theme

A custom GRUB bootloader theme.

## Preview

![Preview](preview.png)

## Installation

### 1. Download the repository

Clone the repository using Git:

```bash
git clone https://github.com/Techtodas/grub-theme.git
```

Or download the ZIP from GitHub and extract it.

---

### 2. Copy the theme to the GRUB themes directory

Open a terminal and run:

```bash
sudo mkdir -p /boot/grub/themes
sudo cp -r grub-theme/my_first_theme /boot/grub/themes/
```

After this step the theme should be located at:

```
/boot/grub/themes/my_first_theme/
```

---

### 3. Tell GRUB to use the theme

Edit the GRUB configuration file:

```bash
sudo nano /etc/default/grub
```

Find the line:

```
#GRUB_THEME=
```

Change it to:

```
GRUB_THEME="/boot/grub/themes/my_first_theme/theme.txt"
```

Save and exit.

---

### 4. Update GRUB

Run:

```bash
sudo update-grub
```

---

### 5. Reboot

Restart your system to see the new GRUB theme:

```bash
sudo reboot
```

---

## Uninstall

To remove the theme:

```bash
sudo rm -r /boot/grub/themes/my_first_theme
```

Then remove the theme line in `/etc/default/grub` and run:

```bash
sudo update-grub
```

---

## Notes

* This theme was tested on Ubuntu.
* Folder structure must remain unchanged for GRUB to load the theme correctly.
