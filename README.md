# Fix: AMD Ryzen Sleep Issues on Lenovo IdeaPad (Linux)

## Keyboard stops working after suspend & battery drains rapidly during sleep

**Laptop:** Lenovo IdeaPad 5 15ABA7 (82XM)
**CPU:** AMD Ryzen 5 7530U with Radeon Graphics (Barcelo)
**OS:** Pop!\_OS 24.04 LTS (Cosmic DE, Wayland)
**Kernel:** 6.17.9-76061709-generic

> This fix likely applies to other Lenovo laptops with AMD Ryzen 5000/7000 mobile CPUs (Barcelo, Lucienne, Cezanne) on any Linux distro.

---

## The Problem

After suspending (closing the lid), two things happen:

1. **Keyboard stops working on resume** — requires a hard reboot to recover.
2. **Battery drains rapidly during sleep** — the laptop stays in a high-power state instead of entering deep idle.

## Root Cause

Lenovo removed S3 (deep sleep) from the BIOS firmware. The laptop uses `s2idle` (Modern Standby / S0ix) instead, but:

- The AMD PMC (Power Management Controller) fails to enter the `s0i3` low-power state, so the CPU stays partially awake.
- USB wakeup sources (`XHC0`, `XHC1`) block s0i3 entry.
- The ACPI `_DSM` method for the Power Engine Plugin crashes due to a firmware bug (`ACPI BIOS Error: Could not resolve symbol [\_SB.PC00.LPCB.EC0.SNTM]`).
- The `atkbd` driver cannot properly deactivate/reactivate the PS/2 keyboard controller on suspend/resume due to a firmware quirk (`Disabling IRQ1 wakeup source to avoid platform firmware bug`).

## Diagnosis

```bash
# Confirm only s2idle is available (no "deep" option)
cat /sys/power/mem_sleep
# Output: [s2idle]

# Check s0ix residency (0 = CPU never entered low power)
sudo cat /sys/kernel/debug/amd_pmc/s0ix_stats

# Check which wakeup sources are enabled
cat /proc/acpi/wakeup
```

---

## The Fix

### Step 1: Add Kernel Parameters

Pop!\_OS uses `kernelstub` instead of GRUB:

```bash
sudo kernelstub -a "acpi_osi=\"Windows 2022\" amd_pmc.enable_stb=1 gpiolib_acpi.ignore_interrupt=AMDI0030:00@18"
```

**What each parameter does:**

| Parameter | Purpose |
|---|---|
| `acpi_osi="Windows 2022"` | Tells the firmware to behave as it would for Windows, unlocking proper s2idle power states |
| `amd_pmc.enable_stb=1` | Enables the Smart Trace Buffer on AMD PMC for better suspend diagnostics and behavior |
| `gpiolib_acpi.ignore_interrupt=AMDI0030:00@18` | Prevents a GPIO interrupt from blocking s0i3 entry |

> **For GRUB-based distros** (Ubuntu, Fedora, etc.), edit `/etc/default/grub` instead:
> ```bash
> GRUB_CMDLINE_LINUX_DEFAULT="quiet splash acpi_osi=\"Windows 2022\" amd_pmc.enable_stb=1 gpiolib_acpi.ignore_interrupt=AMDI0030:00@18"
> ```
> Then run `sudo update-grub` and reboot.

### Step 2: Disable USB Wakeup Sources

USB controllers `XHC0` and `XHC1` being enabled for wakeup prevents the CPU from entering s0i3.

Create a systemd service to disable them on every boot:

```bash
sudo tee /etc/systemd/system/disable-usb-wakeup.service << 'EOF'
[Unit]
Description=Disable USB wakeup to fix s0i3
After=multi-user.target

[Service]
Type=oneshot
ExecStart=/bin/bash -c 'for dev in XHC0 XHC1; do grep -q "$dev.*enabled" /proc/acpi/wakeup && echo $dev > /proc/acpi/wakeup; done'

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable disable-usb-wakeup.service
```

### Step 3: Fix Keyboard on Resume

The PS/2 keyboard controller fails to reinitialize after suspend. This script unbinds and rebinds the `atkbd` driver on every resume:

```bash
sudo tee /lib/systemd/system-sleep/fix-keyboard.sh << 'EOF'
#!/bin/bash
if [ "$1" = "post" ]; then
    sleep 1
    echo -n "serio0" > /sys/bus/serio/drivers/atkbd/unbind 2>/dev/null
    sleep 0.5
    echo -n "serio0" > /sys/bus/serio/drivers/atkbd/bind 2>/dev/null
fi
EOF

sudo chmod +x /lib/systemd/system-sleep/fix-keyboard.sh
```

> Scripts in `/lib/systemd/system-sleep/` are executed automatically by systemd on suspend (`pre`) and resume (`post`). No service enablement needed.

### Step 4: Reboot

```bash
sudo reboot
```

---

## Verification

After rebooting, confirm everything is working:

```bash
# Verify kernel parameters are active
cat /proc/cmdline
# Should include: acpi_osi="Windows 2022" amd_pmc.enable_stb=1 gpiolib_acpi.ignore_interrupt=AMDI0030:00@18

# Verify USB wakeup is disabled
cat /proc/acpi/wakeup
# XHC0 and XHC1 should show *disabled*

# Test suspend (auto-wakes after 15 seconds)
sudo rtcwake -m mem -s 15

# Check s0ix residency after resume (should be non-zero)
sudo cat /sys/kernel/debug/amd_pmc/s0ix_stats
# Residency Time should be > 0

# Check keyboard works after resume
# Try typing immediately after wake
```

**Before the fix:**
```
S0ix Entry Time: 0
S0ix Exit Time: 0
Residency Time: 0       ← CPU never entered low power
```

**After the fix:**
```
S0ix Entry Time: 6685130254
S0ix Exit Time: 6690911990
Residency Time: 120452   ← CPU is now entering s0i3
```

---

## Optional: Update BIOS

Lenovo has released BIOS updates that fix AMD sleep-related ACPI bugs at the firmware level. Check for updates:

```bash
# Using fwupd (if supported)
fwupdmgr get-devices
fwupdmgr refresh
fwupdmgr get-updates
```

If fwupd doesn't list your device, download the BIOS update manually from [Lenovo Support](https://pcsupport.lenovo.com/) for your model (IdeaPad 5 15ABA7 / 82XM).

---

## Files Created

| File | Purpose |
|---|---|
| `/lib/systemd/system-sleep/fix-keyboard.sh` | Rebinds keyboard driver on resume |
| `/etc/systemd/system/disable-usb-wakeup.service` | Disables USB wakeup sources on boot |

## Kernel Parameters Added

```
acpi_osi="Windows 2022"
amd_pmc.enable_stb=1
gpiolib_acpi.ignore_interrupt=AMDI0030:00@18
```

To remove them if needed:

```bash
sudo kernelstub -d "acpi_osi=\"Windows 2022\""
sudo kernelstub -d "amd_pmc.enable_stb=1"
sudo kernelstub -d "gpiolib_acpi.ignore_interrupt=AMDI0030:00@18"
```

---

## Troubleshooting

**Keyboard still doesn't work after resume:**
Check if the script ran: `journalctl -b | grep fix-keyboard`. If not, verify the script is executable: `ls -la /lib/systemd/system-sleep/fix-keyboard.sh`.

**S0ix residency is still 0:**
Run `sudo dmesg | grep -i "pmc\|s0i3\|s2idle"` and look for errors. Also check `cat /proc/acpi/wakeup` to ensure XHC0/XHC1 are disabled.

**Battery still drains fast:**
The residency time should be proportional to sleep duration. If it's significantly lower, other devices may be blocking s0i3. Check `sudo cat /sys/kernel/debug/amd_pmc/s0ix_stats` after a longer sleep period (30+ minutes).
