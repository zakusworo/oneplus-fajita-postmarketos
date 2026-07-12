# Mobian vs postmarketOS on fajita

Both are **mainline** Linux distros for the OnePlus 6T. They share the same upstream kernel line, the same ALSA UCM, and the same libcamera — so **hardware‑enablement bugs are largely shared**. The distro choice mostly changes packaging, defaults, and how well device‑specific integration is done.

This was tested by installing each on the same device and comparing.

| Area | Mobian | postmarketOS |
|---|---|---|
| Base | Debian / glibc / apt | Alpine / systemd / musl / apk |
| Boot, GPU, Wi‑Fi, Phosh | ✅ | ✅ |
| **Loudspeaker** | ❌ earpiece‑only (WirePlumber never builds the speaker profile) | ✅ **works** |
| **Reboot / shutdown** | ❌ hangs at "system will reboot now" (force power‑hold to reset) | ✅ clean |
| **Battery fuel gauge** | ❌ garbage readings | ❌ by default → ✅ **with the DT fix** |
| USB peripheral / networking | ✅ (`10.66.0.1`) | ✅ (`172.16.42.1`) |
| **USB OTG / host** | ❌ `dr_mode = "peripheral"` upstream | ❌ same |
| **Camera** | ❌ untuned libcamera (imx519/376/371) | ❌ identical |
| Sensors | ❌ on SLPI | ❌ same |

## Takeaways

- **Camera and OTG are the same on both** — they're upstream mainline gaps, not distro problems. No mainline distro fixes them; only an Android‑kernel route (Halium/Droidian) does.
- **postmarketOS is the better daily driver for fajita**: its device integration gets the **loudspeaker** working and it **reboots cleanly**, both of which were broken on Mobian.
- The **battery fuel‑gauge fix** (`ti,bq27411` → `ti,bq27541`) applies to *both* distros — see [battery-fuel-gauge-fix.md](battery-fuel-gauge-fix.md).

## Note on kernels

Bumping the mainline kernel version (tested 6.12 → 6.18 on Mobian, and 6.16 on pmOS) did **not** fix the speaker, OTG, or the battery gauge — these are driver/DT‑level issues, not simple version regressions.
