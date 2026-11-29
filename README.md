# BatteryAndYoutubeConfig

Minimalist `TLP` power-management and `mpv` + `yt-dlp` media streaming configurations tuned for maximum battery life, low thermal output, and minimal RAM/disk I/O on Linux.

## Target Hardware & Compatibility

- **Primary Tested Hardware:** Acer Aspire Lite 15 (Intel Core i5-13420H, Intel UHD Graphics)
- **Compatible Hardware:** 12th & 13th Gen Intel Core i3 / i5 / i7 H-series laptops using integrated graphics (`i915` + `intel_pstate`), such as thin-and-light variants of the Acer Aspire, ASUS Vivobook, and HP Pavilion / OmniBook series.
- **Not Supported:** Laptops relying on discrete NVIDIA/AMD GPUs (no dGPU power-gating rules are included).
- **Distributions:** Distribution-agnostic—works on Arch, Debian, Void, Alpine, or any minimal Linux setup running `tlp`, `mpv`, and `yt-dlp`.

---

## Configuration Overview

### 1. TLP Power Profile (`/etc/tlp.d/01-battery-efficiency.conf`)
- **CPU Scaling (`intel_pstate`):** Enforces `powersave` governor, `power` Energy Performance Preference (EPP), disables Turbo Boost (`CPU_BOOST_ON_BAT=0`) and HWP dynamic boost (`CPU_HWP_DYN_BOOST_ON_BAT=0`), and caps battery clock frequency at `1.8 GHz` to prevent transient power spikes.
- **Intel iGPU Clocks:** Caps integrated graphics frequency at `600 MHz` on battery (`1400 MHz` on AC).
- **Bus, Storage & Peripherals:** Enables PCIe `powersave` ASPM, runtime PM (`auto`), aggressive disk APM (`1`), Wi-Fi power saving, USB autosuspend, and 1-second audio controller idle power-down.

> **Important Note on AC vs. Battery Mode:** The included TLP config sets `TLP_DEFAULT_MODE=BAT` and `TLP_PERSISTENT_DEFAULT=1`, which keeps the system locked in battery-saving mode even when plugged into AC power. Set `TLP_PERSISTENT_DEFAULT=0` if you want automatic switching when plugging in the charger.

### 2. MPV Low-Power Streaming Profile (`~/.config/mpv/mpv.conf`)
- **Hardware Video Decoding:** Offloads video decode directly to Intel Quick Sync via `hwdec=vaapi` (`vo=gpu`), keeping CPU utilization near idle.
- **Lightweight Scaling:** Uses `bilinear` scalers with dithering and debanding disabled to minimize GPU shader load.
- **Bandwidth & Resolution Cap:** Uses `yt-dlp` to cap streams at `<=480p` (`avc1`/H.264 preferred for universal Quick Sync hardware decode support).
- **RAM Buffering:** Preloads up to `100 MB` forward and `50 MB` backward in system RAM to avoid waking the NVMe SSD during playback.

---

## Installation

### Prerequisites
Install `tlp`, `mpv`, `yt-dlp`, and Intel VA-API drivers (`intel-media-driver` on Arch/Debian) using your distribution's package manager.

### Apply TLP Config
```bash
sudo mkdir -p /etc/tlp.d
sudo cp tlp.conf /etc/tlp.d/01-battery-efficiency.conf
sudo tlp start

### Apply MPV Config
'''bash
mkdir -p ~/.config/mpv
cp mpv.conf ~/.config/mpv/mpv.conf

### Note: If you use Wayland instead of X11, change gpu-context=x11egl to gpu-context=auto in mpv.conf. ###

### Verification
  ### For TLP
sudo tlp-stat -c
sudo tlp-stat -p

  ### For MPV
Play a video from the terminal and look for Using hardware decoding (vaapi) in the output:
mpv "[https://www.youtube.com/watch?v=aqz-KE-bpKQ](https://www.youtube.com/watch?v=aqz-KE-bpKQ)"
