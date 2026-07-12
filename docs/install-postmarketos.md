# Installing postmarketOS on the OnePlus 6T (fajita)

This mirrors a standard fastboot install of the **official** postmarketOS images. It replaces whatever Linux/rootfs is currently in `userdata`.

## Prerequisites

- **Unlocked bootloader** (`fastboot flashing unlock` — this wipes the device; do it first if not already unlocked).
- Host tools: `fastboot`, `xz`, `curl`.
- The official pmOS fajita images from <https://images.postmarketos.org/> — pick **Phosh**, a stable channel (e.g. `v25.12`) or `edge`. Each build provides two files:
  - `...-oneplus-fajita-boot.img.xz`  (kernel / boot image)
  - `...-oneplus-fajita.img.xz`        (rootfs)
  - plus `.sha256` / `.sha512` checksums.

## Important: partition layout (no dual‑boot)

On fajita, `boot` / `system` / `vendor` are per‑slot (A/B), but **`userdata` is a single shared partition** that holds the Linux rootfs. Consequences:

- The A/B slot only selects the **kernel**; both Linux distros would share `userdata`. **There is no independent Mobian‑on‑A + pmOS‑on‑B dual boot.**
- You can keep **stock Android on slot B** as a fallback: it stays intact, but is only bootable via `fastboot --set-active=b` + `fastboot erase userdata` (which wipes your Linux rootfs).

## Download + verify + decompress

```sh
# (example filenames — use the current build)
curl -LO https://images.postmarketos.org/.../<build>-oneplus-fajita-boot.img.xz
curl -LO https://images.postmarketos.org/.../<build>-oneplus-fajita.img.xz
curl -LO https://images.postmarketos.org/.../<build>-oneplus-fajita-boot.img.xz.sha256
curl -LO https://images.postmarketos.org/.../<build>-oneplus-fajita.img.xz.sha256

sha256sum -c *.img.xz.sha256      # must say OK
unxz -k *.img.xz                  # -> boot.img (~24 MB) + rootfs.img (~2 GB)
```

## Flash (to the active slot)

Put the phone in **fastboot mode**: power off, then hold **Power + Volume Up + Volume Down**.

```sh
fastboot devices                              # confirm the device shows up
fastboot getvar current-slot                  # e.g. "a"

fastboot flash boot   <build>-oneplus-fajita-boot.img
fastboot erase dtbo                            # avoids Android dtbo-injection issues
fastboot erase userdata
fastboot -S 256M flash userdata <build>-oneplus-fajita.img
fastboot reboot
```

`-S 256M` splits the large rootfs into sparse chunks (more reliable over USB2). Don't run competing `fastboot`/`adb` commands while a flash is in progress.

## First boot & SSH

- First boot resizes the rootfs and can sit on the splash for a few minutes — be patient.
- Default login on official images: user **`user`**, password **`147147`** (change it).
- postmarketOS uses **systemd** and **`doas`** (not sudo). Enable SSH:

```sh
sudo systemctl enable --now sshd
```

- **USB networking:** the phone comes up at **`172.16.42.1`**; give your host an address on that subnet (`172.16.42.2/24`) if it doesn't get one automatically, then `ssh user@172.16.42.1`.
- Or connect Wi‑Fi from the Phosh Settings and SSH over that.

## Recommended next step

Apply the **[battery fuel‑gauge fix](battery-fuel-gauge-fix.md)** — without it the battery readings/icon are broken.
