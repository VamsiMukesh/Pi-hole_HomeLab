# Pi-hole_HomeLab
This project transforms a Raspberry Pi Zero W into a network-wide ad and tracker blocker using Pi-hole.

# Pi-hole DNS Sinkhole on Raspberry Pi Zero W

## Features
* **Network-wide Blocking:** Blocks ads on all devices (iOS, Android, Smart TVs).
* **Privacy:** Reduces tracking by blocking telemetry domains.
* **Performance:** Decreases bandwidth usage and speeds up page loading.

## Hardware Used
* Raspberry Pi Zero W
* 16GB MicroSD Card (Class 10)
* 5V/2A Power Supply

## Installation Summary
1. Flash Raspberry Pi OS Lite using Pi-hole Imager.
2. Enable SSH and WiFi in advanced settings.
3. Install Pi-hole via:
   `curl -sSL https://install.pi-hole.net | bash`
4. Configure Router DHCP to point to the Pi's Static IP.

## Future Enhancements
* [ ] Integrate **Unbound** for recursive DNS resolution.
* [ ] Add **Pivpn** (WireGuard) for secure ad-blocking on the go.
