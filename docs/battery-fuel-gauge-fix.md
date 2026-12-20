# Battery fuel‑gauge fix (bq27411 → bq27541)

**Symptom:** the battery percentage is nonsense, the charging icon is stuck (e.g. shows "charging"/"full" even when unplugged), and `upower`/Phosh can't be trusted. Charging itself works fine — only the *reporting* is broken.

## Root cause

The OnePlus 6T's fuel gauge sits on I²C at address `0x55`. The mainline device tree declares it as:

```dts
bq27441-battery@55 {
    compatible = "ti,bq27411";
    reg = <0x55>;
    ...
};
```

`bq27411`/`bq27441` use one register map in the `bq27xxx` driver; the **actual chip on fajita speaks the `bq27541` family register map**. With the wrong `compatible`, the driver reads the wrong registers and returns garbage.

Garbage readings look like this:

```
status       = Full     (stuck, never changes)
capacity     = 1740      %   (should be 0–100)
voltage_now  = 65403000  µV  (65 V — should be ~3.9 V)
temp         = -2731     (0.1°C) → -273.1 °C (absolute‑zero sentinel = no data)
current_now  = 3030000   µA  (frozen)
```

For comparison, the **charger** (`pmi8998-charger`) works perfectly and *does* flip `online 1→0` and `Charging→Discharging` on unplug — so the bug is purely the fuel gauge.

## The fix

Change the device‑tree `compatible` to `ti,bq27541` and rebuild the boot image. On postmarketOS the boot image is assembled from the dtb by `boot-deploy` (invoked by `mkinitfs`), so no full kernel rebuild is needed.

> Needs root. postmarketOS uses `doas`. Back up first; if the phone won't boot afterward, reflash the stock boot image (see bottom).

```sh
# 1. Install the device-tree compiler
doas apk add dtc

# 2. Back up the dtb(s) and the current boot image
doas cp -n /boot/dtbs/qcom/sdm845-oneplus-fajita.dtb /boot/dtbs/qcom/sdm845-oneplus-fajita.dtb.bak
doas cp -n /boot/sdm845-oneplus-fajita.dtb           /boot/sdm845-oneplus-fajita.dtb.bak
doas cp -n /boot/boot.img                            /boot/boot.img.bak

# 3. Patch the compatible: ti,bq27411 -> ti,bq27541  (both dtb copies)
for DTB in /boot/dtbs/qcom/sdm845-oneplus-fajita.dtb /boot/sdm845-oneplus-fajita.dtb; do
    dtc -I dtb -O dts "$DTB" -o /tmp/fj.dts 2>/dev/null
    sed -i 's/ti,bq27411/ti,bq27541/' /tmp/fj.dts
    dtc -I dts -O dtb /tmp/fj.dts -o /tmp/fj.dtb 2>/dev/null
    doas cp /tmp/fj.dtb "$DTB"
done

# 4. Rebuild + flash the boot image, then reboot
doas mkinitfs
doas reboot
```

## Verify

After reboot the driver binds with the correct map and creates `bq27541-0`:

```sh
G=/sys/class/power_supply/bq27541-0
cat $G/status $G/capacity $G/voltage_now $G/temp $G/current_now
```

Sane output looks like:

```
status       = Charging / Discharging   (tracks the cable)
capacity     = 87        %
voltage_now  = 4207000   µV  (4.21 V)
temp         = 280       (0.1°C) → 28.0 °C
current_now  = 328000    µA  (0.33 A)
```

## ⚠️ Persistence

This edits `/boot/dtbs/...`, which the **kernel package overwrites on `apk upgrade`** (of `linux-postmarketos-qcom-sdm845`), reverting the fix.

### Automatic re-apply: apk commit hook

[`hooks/zz-fajita-battery-dt-fix`](../hooks/zz-fajita-battery-dt-fix) runs after every apk transaction. If the battery node says `ti,bq27411`, it patches it to `ti,bq27541` with `fdtput` and runs `mkinitfs`, which rebuilds and flashes the boot image. If the node is already correct, or has some other value, it does nothing.

```sh
doas apk add dtc    # provides fdtget/fdtput; keep it installed
doas install -m 755 zz-fajita-battery-dt-fix /etc/apk/commit_hooks.d/
```

Test it without waiting for a kernel upgrade. Reinstalling the kernel package restores the unpatched dtb, and the hook should patch it again:

```sh
doas apk fix linux-postmarketos-qcom-sdm845
grep fajita-battery-dt-fix /var/log/apk.log
fdtget /boot/dtbs/qcom/sdm845-oneplus-fajita.dtb \
    /soc@0/geniqup@ac0000/i2c@a88000/bq27441-battery@55 compatible   # ti,bq27541
```

During a kernel upgrade the kernel's own trigger flashes boot_a first, unpatched; the hook then flashes it again, patched. Reboot only after apk has finished.

The permanent fix is still to get the DT `compatible` changed upstream (`ti,bq27541`), so it works for everyone.

## Notes

- The **same device‑tree issue exists on Mobian** and any other mainline distro on fajita — the same `compatible` change fixes it there too (the boot‑image rebuild step differs per distro).
- Recovery if it won't boot: put the phone in fastboot and `fastboot flash boot <stock-postmarketos-boot.img>` (or restore `/boot/boot.img.bak` from a working system and re‑run `mkinitfs`).
