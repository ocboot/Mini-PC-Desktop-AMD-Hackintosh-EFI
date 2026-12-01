# Mini PC Desktop AMD — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-2-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Mini PC Desktop AMD** (Desktop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ECS A300AM4-T15** | - | - | macOS | [Download 7z](https://github.com/ocboot/Mini-PC-Desktop-AMD-Hackintosh-EFI/releases/download/latest/ECS-A300AM4-T15-EFI.7z) · [Details](https://ocboot.com/ecs-a300am4-t15-efi/) |
| **Maxtang FP650** | - | - | macOS | [Download 7z](https://github.com/ocboot/Mini-PC-Desktop-AMD-Hackintosh-EFI/releases/download/latest/Maxtang-FP650-EFI.7z) · [Details](https://ocboot.com/maxtang-fp650-efi/) |

## Model Notes & BIOS Settings

### ECS A300AM4-T15

ECS AM4 Ryzen barebone mini-ITX desktop build. The Ryzen 5700G iGPU delivers solid, well-rounded performance.

Please use the HDMI port for display output; VGA is not supported.

### Maxtang FP650

Maxtang AMD mini-PC built on standard laptop-class hardware (barebone / soft-router form factor). A standard AMD iGPU-only mini-PC setup; installing via a recovery image is straightforward.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Mini-PC-Desktop-AMD-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
