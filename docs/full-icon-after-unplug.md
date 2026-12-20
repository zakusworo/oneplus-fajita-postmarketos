# "Full" icon stays after unplugging (bq27xxx driver patch)

**Symptom:** charge to 100% and unplug. Phosh keeps showing the full-charged icon, the one with the bolt, so it looks as if the phone is still charging. The icon changes to the normal battery icon only when the charge reaches about 98%. Charging and the percentage are correct; only the status is wrong.

This needs the [battery fuel-gauge fix](battery-fuel-gauge-fix.md) first. Without it the gauge readings are garbage anyway.

## Root cause

`upower` history shows it clearly. The cable was pulled at some point after 03:04:

```
03:04  100%  fully-charged
07:05   99%  fully-charged    <- unplugged, still "full"
07:23   98%  discharging
```

The gauge sets its full-charge (FC) flag at 100% and clears it only below its FC clear threshold, about 98% on this battery. In `drivers/power/supply/bq27xxx_battery.c`, `bq27xxx_battery_current_and_status()` checks that flag **before** the sign of the current:

```c
if (bq27xxx_battery_is_full(di, flags))
        val_status->intval = POWER_SUPPLY_STATUS_FULL;
else if (curr > 0)
        val_status->intval = POWER_SUPPLY_STATUS_CHARGING;
else if (curr < 0)
        val_status->intval = POWER_SUPPLY_STATUS_DISCHARGING;
```

So sysfs `status` stays `Full` while the battery discharges, and upower reports `fully-charged`. This is upstream driver behaviour, not specific to one postmarketOS release.

## The fix

[`patches/bq27xxx-discharging-before-full.patch`](../patches/bq27xxx-discharging-before-full.patch) checks `curr < 0` first. A discharging battery is reported as `Discharging`; a charging or idle battery with FC set is still `Full`.

### Why a whole kernel build

`bq27xxx_battery` is a module, but the postmarketOS kernel is built with `CONFIG_LOCK_DOWN_KERNEL_FORCE_INTEGRITY=y`. Lockdown refuses unsigned modules (`Lockdown: insmod: unsigned module loading is restricted`), and the signing key is generated at build time and not shipped. So the only route is to rebuild the kernel package, which signs all of its modules with a new key.

### Build the kernel package on the phone

Tested with `linux-postmarketos-qcom-sdm845` 7.1_rc1-r4 on postmarketOS/Nura v26.12. On another release, take that release's aport and check that the patch still applies.

```sh
doas apk add -t .kbuild-deps abuild clang lld llvm make bison flex elfutils-dev \
    openssl-dev perl python3 linux-headers zstd findutils pahole patch \
    postmarketos-installkernel
SUDO=doas abuild-keygen -a -n

# The aport from pmaports (use your release branch)
B=https://gitlab.postmarketos.org/postmarketOS/pmaports/-/raw/v26.12/device/community/linux-postmarketos-qcom-sdm845
mkdir -p ~/kbuild/aport && cd ~/kbuild/aport
for f in APKBUILD config-postmarketos-qcom-sdm845.aarch64 \
         enable-dynamic-ftrace.patch libbpf-Fix-UAF-in-strset__add_str.patch; do
    wget -q "$B/$f"
done
cp /path/to/bq27xxx-discharging-before-full.patch .
```

Edit `APKBUILD`:

- `pkgver=7.1_rc1` becomes `pkgver=7.1_rc1_p1`, and `pkgrel=4` becomes `pkgrel=0`. The `_p1` suffix sorts above every `7.1_rc1-rN` and below `7.1_rc2` or `7.1`, so the next official kernel replaces this package.
- Add `bq27xxx-discharging-before-full.patch` to `source=`.
- Delete the old `sha512sums=` block.

Then:

```sh
abuild checksum
abuild -d          # about 2 hours on the phone, more with the clocks capped
```

> ⚠️ **Heat.** At `-j8` the big cores stayed at 2.65 GHz: the passive trip points are 90/95 °C, so the CPU reached 94 °C and the battery 41 °C. Cap the clocks for the whole build, for example `echo 1209600 > /sys/devices/system/cpu/cpufreq/policy4/scaling_max_freq` and `echo 1324800 > /sys/devices/system/cpu/cpufreq/policy0/scaling_max_freq` as root, and watch `/sys/class/power_supply/bq27541-0/temp`. Run the build from `systemd-run` so it survives the SSH session ending.

### Install

Back up boot_a first, so you can `fastboot flash boot_a` it if the new kernel does not boot:

```sh
doas dd if=/dev/disk/by-partlabel/boot_a of=boot_a-backup.img bs=4M
doas cp ~/.config/abuild/*.rsa.pub /etc/apk/keys/
doas apk add ~/.local/share/abuild/kbuild/aarch64/linux-postmarketos-qcom-sdm845-7.1_rc1_p1-r0.apk
doas reboot
doas apk del .kbuild-deps
```

`apk add` runs `mkinitfs`, which flashes boot_a. The [fuel-gauge hook](../hooks/zz-fajita-battery-dt-fix) runs in the same transaction and re-patches the dtb.

## Verify

```sh
uname -v                                   # ...-bq27fix if you kept the build tag
cat /sys/class/power_supply/bq27541-0/status
upower -i /org/freedesktop/UPower/devices/battery_bq27541_0 | grep -E 'state|icon'
```

At 100% on a 500 mA PC port the charger stops and the battery drains slightly. Before the patch: `Full` and `battery-full-charged-symbolic`. After: `Discharging` (-138 mA) and `battery-full-symbolic`.

## Persistence

The next official kernel package replaces this one and the bolt comes back. Rebuild against the new aport, or get the patch merged upstream.
