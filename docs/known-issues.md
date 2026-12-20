# Known issues on fajita (mainline Linux)

These apply to postmarketOS and other mainline distros unless noted.

## Camera — ❌ poor / unusable
- Sensors probe fine: `imx519` (rear main), `imx376` (rear), `imx371` (front), plus the `lc898217xc` AF and `qcom_camss` ISP. libcamera detects the cameras.
- But libcamera has **no calibrated tuning file and no `CameraSensorHelper`** for these sensors — it falls back to `uncalibrated`, giving a near‑grayscale image with heavy fixed‑pattern demosaic noise.
- Injecting a color‑correction matrix only amplifies the demosaic noise into chroma speckle — it is **not** a fix.
- Real fix needs upstream libcamera work (sensor helpers + calibrated tuning) or an Android‑kernel (Halium/Droidian) camera HAL. `cdsp` being offline is **unrelated** to this.

## USB OTG / host mode — ❌ not wired
- The upstream device tree sets `&usb_1_dwc3 { dr_mode = "peripheral"; }` with the maintainer comment *"We don't have the capability to switch modes yet."* USB2 peripheral‑only.
- No `usb-role-switch`, no Type‑C role detection (no working `pmi8998` TCPM), and the mainline `qcom_pmi8998_charger` driver exposes **no OTG VBUS regulator**.
- So a plugged‑in keyboard does nothing. This is a **platform‑wide** gap — no sdm845 phone wires OTG in mainline.
- Getting host mode requires real work: a role‑detection source + an OTG VBUS regulator + DT wiring, or the quick hack of `dr_mode = "host"` in the dtb (host‑only; loses USB gadget/networking) plus a **powered** hub.

## Battery fuel gauge — ❌ by default, ✅ fixable
- Wrong DT `compatible` (`ti,bq27411`) for a chip that speaks the `bq27541` map → garbage readings and a stuck charging icon.
- **Fixed** by changing the compatible — see [battery-fuel-gauge-fix.md](battery-fuel-gauge-fix.md).

## "Full" icon after unplugging — cosmetic, ✅ fixable with a kernel patch
- After charging to 100% and unplugging, Phosh keeps the full-charged icon (with the bolt) until the battery drops to about 98%.
- The upstream `bq27xxx` driver reports `Full` from the gauge's full-charge flag before it checks whether current is flowing out. See [full-icon-after-unplug.md](full-icon-after-unplug.md).

## Reboot / shutdown hang — distro‑dependent
- On some distros (e.g. Mobian) `reboot`/`poweroff` hangs at the console ("system will reboot now"); recover by holding **Power ~10–15 s**.
- **postmarketOS reboots/shuts down cleanly** on this device.

## Sensors (accelerometer etc.) — ❌
- Live on the SLPI (Sensor Low Power Island), which mainline can't talk to yet. Needs a new framework upstream.

## USB gadget networking quirk (host side)
- After a reboot the host's USB‑network interface can lose its address on the phone's subnet, making SSH‑over‑USB unreachable. Fix on the host by re‑adding the address (`ip addr add <host-ip>/24 dev <iface>`) or replugging the cable. Using Wi‑Fi SSH avoids this entirely.
