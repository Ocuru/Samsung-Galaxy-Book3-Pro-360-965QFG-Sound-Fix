# Fix Speakers on Samsung Galaxy Book3 Pro 360 (965QFG) — Ubuntu Guide

# A kernel patch adding `0x144dc1cb` to the quirk table was applied to the Kernal on 11/02/26


## The Problem

On a fresh Ubuntu install, the Samsung Galaxy Book3 Pro 360 (NP965QFG) loads audio drivers correctly but the **speakers produce no sound**. Headphones and Bluetooth audio work fine.

This happens because the laptop's audio subsystem ID (`0x144dc1cb`) is missing from the kernel's quirk table. Without the correct quirk, the kernel never sends the codec initialisation commands needed to power on the speaker amplifiers.

## Affected Hardware

| Detail    | Value                                  |
|-----------|----------------------------------------|
| Laptop    | Samsung Galaxy Book3 Pro 360 (965QFG)  |
| Model No. | NP965QFG-KA1UK (and likely other SKUs) |
| Codec     | Realtek ALC298                         |
| Platform  | Intel Raptor Lake                      |
| Driver    | SOF (`sof-audio-pci-intel-tgl`)        |

## Fix (2 minutes)

### Step 1 — Create the modprobe config

```bash
sudo tee /etc/modprobe.d/sof-samsung.conf > /dev/null << 'EOF'
# Samsung Galaxy Book3 Pro 360 (965QFG) speaker fix
# Forces the Samsung ALC298 amp-v2 quirk for 4 speaker amplifiers
options snd_sof_intel_hda_generic hda_model=alc298-samsung-amp-v2-4-amps
EOF
```

> **Note on kernel version:** The `hda_model` parameter belongs to the `snd_sof_intel_hda_generic` module as of kernel 6.10+ (commit `6fe61f31eab1`). If you're on an older kernel (< 6.10), use `snd_sof_intel_hda_common` instead.

### Step 2 — Rebuild initramfs

```bash
sudo update-initramfs -u
```

### Step 3 — Cold shutdown

A **cold shutdown** is required (not a warm reboot) so the audio codec hardware fully resets.

```bash
sudo shutdown -h now
```

Wait a few seconds after the laptop powers off, then press the power button to start it back up.

### Step 4 — Verify

After booting, confirm the fix is working:

```bash
# Check the quirk was applied (look for "samsung-amp" in the output)
dmesg | grep -i 'samsung\|fixup'

# Check the soundcard is detected
aplay -l

# Check PipeWire routing
wpctl status
```

Play some audio — speakers should now work.

## Troubleshooting

### Speakers still silent after cold reboot

Try the 2-amp variant instead. Edit `/etc/modprobe.d/sof-samsung.conf`:

```bash
sudo sed -i 's/4-amps/2-amps/' /etc/modprobe.d/sof-samsung.conf
sudo update-initramfs -u
sudo shutdown -h now
```

### No soundcard detected at all

If `aplay -l` shows no cards, check that GRUB isn't forcing the wrong driver:

```bash
cat /proc/cmdline | grep dsp_driver
```

If you see `snd-intel-dspcfg.dsp_driver=1`, remove it from `/etc/default/grub` (the `GRUB_CMDLINE_LINUX_DEFAULT` line), then:

```bash
sudo update-grub
sudo reboot
```

Raptor Lake requires the SOF driver (driver 3), not legacy HDA (driver 1). A default Ubuntu GRUB config does not set this, so this only applies if it was changed manually.

## Why This Happens

The Realtek ALC298 in this laptop needs the `ALC298_FIXUP_SAMSUNG_AMP_V2` kernel quirk to function. This quirk writes specific codec coefficient registers that power on the speaker amplifiers during driver init.

The closely related Samsung Galaxy Book2 Pro 360 (960QFG, subsystem `0x144dc1ca`) *is* in the kernel quirk table — but the Book3 Pro 360 (965QFG, subsystem `0x144dc1cb`) is not. The manual `hda_model` override forces the same quirk to apply.

