<p align="center">
  <a href="https://gazaos.github.io/">
    <img src="https://gazaos.github.io/profile/gazaos-org-logo.svg" alt="GazaOS Logo" height="64" />
  </a>
</p>

# GazaOS Official OTA Repository (`16.2`)

This repository tracks official over-the-air (`OTA`) update manifests and per-device changelogs consumed by the built-in **GazaOS Updater** app and [gazaos.github.io](https://gazaos.github.io/devices.html).

## Official Devices

| Brand | Device | Codename | Variant | Maintainer | Status | Links |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Xiaomi / Redmi / POCO** | Redmi Note 12 5G / POCO X5 5G | `stone` | `VANILLA` | Masud Parvez (`@Gtajisan`) | **Official Active** | [OTA JSON](builds/vanilla/stone.json) &bull; [Changelog](changelogs/stone.txt) &bull; [Releases](https://github.com/Gtajisan/stone/releases/tag/v16.2-20261127) |

## Repository Structure

```text
OTA/
├── builds/
│   └── <codename>.json              # Official GMS builds
├── builds/vanilla/
│   └── <codename>.json              # Official Vanilla builds
└── changelogs/
    └── <codename>.txt               # Device release & kernel/tree changelogs
```

- **GMS OTA Endpoint:** `https://raw.githubusercontent.com/GazaOS/OTA/refs/heads/16.2/builds/{device}.json`
- **Vanilla OTA Endpoint:** `https://raw.githubusercontent.com/GazaOS/OTA/refs/heads/16.2/builds/vanilla/{device}.json`
- **Changelog Endpoint:** `https://raw.githubusercontent.com/GazaOS/OTA/refs/heads/16.2/changelogs/{device}.txt`

## JSON Schema Reference

Generated automatically at build completion via `vendor/lineage/build/tools/createjson.sh`:

```json
{
  "response": [
    {
      "maintainer": "Masud Parvez",
      "oem": "xiaomi",
      "device": "stone",
      "filename": "GazaOSAndroid-16.2-20261127-stone-v16.2-OFFICIAL-VANILLA.zip",
      "download": "https://github.com/Gtajisan/stone/releases/download/v16.2-20261127/GazaOSAndroid-16.2-20261127-stone-v16.2-OFFICIAL-VANILLA.zip",
      "timestamp": 1795781529,
      "md5": "891a5a48b60b0b25ac370c04d3264e25",
      "sha256": "4b87c908f6444cc9831739647966b2c52a3cac219f037d23895a7ffbc681922b",
      "size": 1401335266,
      "version": "16.2",
      "os_patch_level": "2026-11-01",
      "os_sdk_level": 36,
      "buildtype": "OFFICIAL",
      "forum": "",
      "gapps": "false",
      "firmware": "",
      "modem": "",
      "bootloader": "",
      "recovery": "https://github.com/Gtajisan/stone/releases/tag/v16.2-20261127",
      "paypal": "",
      "telegram": "https://gazaos.github.io",
      "dt": "https://github.com/Gtajisan/device_xiaomi_stone/tree/16.2",
      "common-dt": "",
      "kernel": "https://github.com/Gtajisan/kernel_xiaomi_stone/tree/16.2"
    }
  ]
}
```

## Maintainer Workflow

1. Build an official signed ROM with `GAZAOS_BUILD_TYPE=OFFICIAL` and upload the package + `.sha256sum` to your release repository.
2. Update `builds/<codename>.json` (or `builds/vanilla/<codename>.json`) and `changelogs/<codename>.txt`.
3. Open a pull request against `16.2` — CI validates JSON schema, checksums, and matching changelog entries automatically.
