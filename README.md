<p align="center">
  <a href="https://gazaos.github.io/">
    <img src="https://gazaos.github.io/profile/gazaos-org-logo.svg" alt="GazaOS Logo" height="64" />
  </a>
</p>

# GazaOS Official Maintainership

Standards, responsibilities, official device roster, and application workflow for **GazaOS 16.2 Official** device maintainers.

---

## Official Device Roster

| Brand | Device | Codename | Variant | Maintainer | GitHub |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Xiaomi** | Redmi Note 12 5G / POCO X5 5G | `stone` | Vanilla | Masud Parvez | [stone Releases](https://github.com/Gtajisan/stone) &bull; [Device Tree](https://github.com/Gtajisan/device_xiaomi_stone) |

---

## 1. General Requirements

- Maintainers must own the device they maintain and test every Official release on real hardware before publishing.
- Understanding of Android build systems (`Soong`/`Kati`), device/vendor/kernel tree bringup, SELinux policies, and `git` is required.
- Set `GAZAOS_BUILD_TYPE ?= OFFICIAL` and `GAZAOS_MAINTAINER ?= <Your Name>` cleanly in `lineage_<codename>.mk` or the build environment.

## 2. Source Cleanliness

- At least the **device tree** and **kernel source** must remain public and inspectable with clean, meaningful commits.
- Keep `gazaos.dependencies` updated in your device tree so contributors can `breakfast <codename>` directly.
- Never embed signing private keys (`vendor/gazaos-priv/keys`) or secrets in public repositories.

## 3. Stability & Testing Checklist

Verify all critical subsystems before submitting an Official OTA PR to [GazaOS/OTA](https://github.com/GazaOS/OTA):
- Boots cleanly to SetupWizard & Launcher with SELinux enforcing
- RIL / Calls / SMS / Mobile Data / VoLTE
- Wi-Fi, Bluetooth audio, GPS, Sensors
- Fingerprint / FaceUnlock (where supported), Camera & Audio playback (`ViPER4AndroidFX` / `Dolby Atmos`)
- System Updater check against `GazaOS/OTA` JSON & changelog

## 4. Update & Inactivity Policy

- Aim for monthly security patch updates (`>= 1` Official release every 60 days).
- Notify the core team if stepping away; unmaintained devices inactive for more than 60 days without notice may be moved to Community status.

---

## Apply for Official Maintainership

Open an application issue using the **Maintainership Application** template in [Issues -> New Issue](../../issues/new/choose).
