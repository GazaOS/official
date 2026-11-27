# GazaOS Official Maintainership

Code of conduct, device requirements, and official maintainer roster for GazaOS 16.2.

## Official Devices

| Device | Codename | Maintainer | Repository |
| :--- | :--- | :--- | :--- |
| Redmi Note 12 5G / POCO X5 5G | `stone` | Masud Parvez | [Gtajisan/stone](https://github.com/Gtajisan/stone) |

## 1. General Requirements

- Maintainers must own the device they maintain.
- Working knowledge of Android build systems (`Soong`/`Kati`), git, SELinux, and device tree bringup is expected.

## 2. Source Cleanliness

- At least two of the following must be publicly available: device tree, vendor tree, and kernel source.
- Maintain a clean git history without unnecessary merge commits or spam.

## 3. Commit Standards

- Use clear, descriptive commit messages.
- Rebase rather than merging when syncing changes.
- Keep `gazaos.dependencies` updated in the device tree.

## 4. Device Maintenance Standards

- Verify builds boot with SELinux enforcing.
- Test RIL, Wi-Fi, Bluetooth, Camera, GPS, Fingerprint, Audio, and System Updater before submitting an OTA update.
- Push regular monthly security updates.

## 5. No Unauthorized Actions

- Do not push unreviewed OTA manifests or alter builds after approval.
- Do not bundle private signing keys in public trees.

## 6. Support Expectations

- Respond to reproducible device-specific bug reports in a timely manner.
- Notify the team in advance if stepping down from maintainership.

## 7. Inactivity Policy

- Devices missing 2 consecutive monthly security patches or inactive for more than 60 days without prior notice may be dropped from official status.

## Apply

Submit an application via [Issues](../../issues/new/choose).
