# postmarketOS on the OnePlus 6T (fajita)

Notes, findings, and fixes from running mainline Linux (**postmarketOS**, with a Mobian comparison) on the **OnePlus 6T** — codename **`fajita`**, SoC Qualcomm **SDM845**.

The headline result: **postmarketOS is currently the best mainline Linux experience on this phone**, and this repo documents a **working fix for the broken battery fuel gauge** (wrong device-tree `compatible`) that affects fajita on mainline.

> ⚠️ Everything here involves an unlocked bootloader and flashing. You do this at your own risk. Your IMEI/EFS and calibration partitions are *not* touched by these steps, but always keep backups. This is community documentation, not an official guide.

---

## Status on postmarketOS (v25.12, Phosh, kernel 6.16)

| Feature | Status | Notes |
|---|---|---|
| Boot / display / GPU (freedreno) | ✅ | Phosh runs well |
| Wi‑Fi | ✅ | |
| **Loudspeaker** | ✅ | works on pmOS (was broken on Mobian) |
| Earpiece / call audio path | ✅ | |
| **Reboot / shutdown** | ✅ | clean (hangs on some other distros) |
| **Battery fuel gauge** | ✅ *with fix* | see [battery fix](docs/battery-fuel-gauge-fix.md) — broken by default |
| USB (peripheral / networking / `adb`) | ✅ | |
| **USB OTG / host mode** | ❌ | not wired upstream (`dr_mode = "peripheral"`) — same on all mainline distros |
| **Camera** | ❌ | libcamera has no tuning/sensor-helper for imx519/imx376/imx371 — poor image on all mainline distros |
| Sensors (accel etc.) | ❌ | live on the SLPI, not exposed to Linux |

The two hard `❌` items (camera, OTG) are **upstream mainline gaps** — they are the same on postmarketOS *and* Mobian, and only an Android‑kernel approach (Halium/Droidian) addresses them today.

---

## Documentation

- **[Installing postmarketOS on fajita](docs/install-postmarketos.md)** — flashing via fastboot, first boot, SSH.
- **[Battery fuel‑gauge fix (bq27411 → bq27541)](docs/battery-fuel-gauge-fix.md)** — the fix for garbage battery %/voltage and the stuck charging icon. ⭐
- **[“Full” icon after unplugging](docs/full-icon-after-unplug.md)** — `bq27xxx` driver patch and an on-phone kernel package build.
- **[Mobian vs postmarketOS on fajita](docs/mobian-vs-postmarketos.md)** — head‑to‑head comparison.
- **[Known issues](docs/known-issues.md)** — camera, OTG, sensors, and what is/isn't fixable.

---

## TL;DR

- Flash the official **postmarketOS** fajita image (Phosh, v25.12 or newer) — see the install doc.
- Apply the **battery fuel‑gauge fix** — it's a one‑line device‑tree `compatible` change (`ti,bq27411` → `ti,bq27541`) that makes the gauge report real values.
- Accept that **camera and USB‑OTG** don't work on mainline; if you need them, look at Halium/Droidian instead.

## Credits

Findings gathered while daily‑driving the device. The battery‑gauge fix follows the approach documented by the postmarketOS community. Corrections and PRs welcome.
