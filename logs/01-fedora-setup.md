# 01 — Fedora Installation on Asus ROG

## System Installation

Installed Fedora Workstation from a bootable USB drive. Enabled third-party software repositories during setup for better hardware compatibility.

---

## WiFi Not Detected After First Boot

After the first boot, the WiFi adapter was not recognized by the system. Diagnosed with:

```bash
lspci | grep -i network
```

Output identified the card as a **Broadcom BCM4352** — a chipset that requires proprietary drivers not included in Fedora by default.

---

## Broadcom Driver Setup

BCM4352 requires the `akmod-wl` driver from RPM Fusion Non-Free.

```bash
# Add RPM Fusion Free and Non-Free repositories
sudo dnf install \
  https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm \
  https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm

# Install the Broadcom driver
sudo dnf install akmod-wl
```

WiFi is working after installing the driver and rebooting.
