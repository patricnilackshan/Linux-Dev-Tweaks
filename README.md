<div align="center">

# Linux Dev Tweaks

A curated collection of scripts, tweaks and step-by-step guides for setting up and optimizing Fedora and Ubuntu developer workstations.

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Fedora](https://img.shields.io/badge/Fedora-51A2DA?style=flat-square&logo=fedora&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

</div>

## Overview

A personal knowledge base of fixes and tools collected while running Linux as a daily development machine. It combines two small utilities (a Python clipboard-to-QR tool and a Bash script for GNOME Weather) with documented procedures for common setup problems such as signing NVIDIA drivers for Secure Boot and running a full Ubuntu desktop inside WSL2.

## Features

### Fedora

- **[Clip 2 QR](fedora/clip-2-qr)** — Python script that turns the current clipboard text into a QR code shown in a Tkinter window, for quick computer-to-phone transfer.
- **[GNOME Weather Location Adder](fedora/gnome-weather-location-adder)** — Bash script that looks up a place with OpenStreetMap Nominatim and adds it to GNOME Weather (system or Flatpak install) when the app's own search finds nothing.
- **[NVIDIA Driver with Secure Boot](fedora/nvidia-driver-with-secure-boot)** — step-by-step guide to installing and signing NVIDIA drivers on Fedora with Secure Boot enabled (MOK enrollment).
- **[Tweaks](fedora/tweaks)** — faster DNF downloads, cleaning logs and old kernels, Wine Bottles, VLC codecs, fractional scaling, volume above 100%, removing bloatware, GNOME extensions, and installing Java JDK, Node.js, C++ tools and MongoDB.

### Ubuntu

- **[Ubuntu GUI Desktop for WSL2](ubuntu/wsl)** — enable systemd in WSL2, install a minimal or full Ubuntu desktop, and display it on Windows using X11 forwarding with X410.

### General Linux fixes

- **Docker socket link fix** — if Docker fails to connect to the daemon (Docker Desktop on Linux), create a symbolic link to the Docker socket:

  ```bash
  sudo ln -s /home/$(whoami)/.docker/desktop/docker.sock /var/run/docker.sock
  ```

## Tech Stack

| Layer | Technology |
|-------|------------|
| Distributions | Fedora, Ubuntu (including WSL2) |
| Scripting | Bash, Python 3 |
| Python libraries | `qrcode`, `pyperclip`, Tkinter |
| External services | OpenStreetMap Nominatim API (via `curl`) |

## Getting Started

### Prerequisites
- A Fedora or Ubuntu system (see each guide for specifics)
- Python 3 and pip (for Clip 2 QR)
- `curl` and GNOME Weather (for the location adder)

### Installation & Run
```bash
git clone https://github.com/patricnilackshan/linux-dev-tweaks.git
cd linux-dev-tweaks

# Clip 2 QR
cd fedora/clip-2-qr
pip install -r requirements.txt
python3 clip2qr.py

# GNOME Weather Location Adder
cd ../gnome-weather-location-adder
bash AddLocationToGnomeWeather.sh "Colombo"
```

The guides (NVIDIA, Tweaks, WSL) are documentation only; follow the README in each folder.

## Project Structure

```
linux-dev-tweaks/
├── fedora/
│   ├── clip-2-qr/                       # clip2qr.py + requirements.txt
│   ├── gnome-weather-location-adder/    # AddLocationToGnomeWeather.sh
│   ├── nvidia-driver-with-secure-boot/  # guide + images/
│   └── tweaks/                          # Fedora tweaks and dev-tool installs
└── ubuntu/
    └── wsl/                             # Ubuntu GUI desktop on WSL2 guide
```

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

## Author

**Patric Nilackshan** — [GitHub](https://github.com/patricnilackshan) · [LinkedIn](https://linkedin.com/in/patricnilackshan)
