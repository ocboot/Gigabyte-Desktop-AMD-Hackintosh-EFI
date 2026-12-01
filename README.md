# Gigabyte Desktop AMD — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-4-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Gigabyte Desktop AMD** (Desktop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Gigabyte A520I AC** | - | - | macOS | [Download 7z](https://github.com/ocboot/Gigabyte-Desktop-AMD-Hackintosh-EFI/releases/download/latest/Gigabyte-A520I-AC-EFI.7z) · [Details](https://ocboot.com/gigabyte-a520i-ac-rx6600-efi/) |
| **Gigabyte B450M DS3H V1/V2** | - | - | macOS | [Download 7z](https://github.com/ocboot/Gigabyte-Desktop-AMD-Hackintosh-EFI/releases/download/latest/Gigabyte-B450M-DS3H-V1-V2-EFI.7z) · [Details](https://ocboot.com/gigabyte-b450m-ds3h-v1-v2-efi/) |
| **Gigabyte B850M GAMING X WIFI6E** | - | - | macOS | [Download 7z](https://github.com/ocboot/Gigabyte-Desktop-AMD-Hackintosh-EFI/releases/download/latest/Gigabyte-B850M-GAMING-X-WIFI6E-EFI.7z) · [Details](https://ocboot.com/gigabyte-b850m-gaming-x-wifi6e-efi/) |
| **Gigabyte X570 AORUS PRO WIFI** | - | - | macOS | [Download 7z](https://github.com/ocboot/Gigabyte-Desktop-AMD-Hackintosh-EFI/releases/download/latest/Gigabyte-X570-AORUS-PRO-WIFI-EFI.7z) · [Details](https://ocboot.com/gigabyte-x570-aorus-pro-wifi-efi/) |

## Model Notes & BIOS Settings

### Gigabyte A520I AC

This CPU has an integrated iGPU, which is also supported for Hackintosh.

### Gigabyte B450M DS3H V1/V2

Simple iGPU-only AMD Hackintosh build with Ethernet; basic features work properly. The iGPU is accelerated, but hardware video decoding is not supported and there is no working microphone.

Notes: Update the BIOS to the latest version, enable Above 4G Decoding and Re-Size BAR, and disable CSM.

### Gigabyte B850M GAMING X WIFI6E

Onboard Ethernet is supported and works normally.

### Gigabyte X570 AORUS PRO WIFI

12-core CPU: CSM must be disabled in BIOS to install macOS, and VT-d should be enabled.

This EFI only works with the RX 6950 XT, as a device-id spoof is already configured for this dGPU in the EFI. Other dGPUs are not supported without manual modification.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Gigabyte-Desktop-AMD-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
