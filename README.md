# LineageOS 24 for the Galaxy S21 Exynos (SM-G991B)

Unofficial LineageOS 24 (Android 17) builds for the Galaxy S21 Exynos (`o1s`), with VoLTE, Wi-Fi calling, eSIM (OpenEUICC), 4K60 video, updates over the air, a WPA3 hotspot and more. SELinux enforcing, signed with my own release keys.

**SM-G991B only.** It will not boot on the S21+, S21 Ultra, S21 FE, the Korean S21 (G991N) or any Snapdragon S21.

Downloads are on the [Releases](../../releases) page ([newest release](../../releases/latest)). There are three variants; pick one (switching between them needs a clean install, i.e. Format data):

| File | What it is |
|---|---|
| `…-o1s-NG.zip` | No Google apps |
| `…-o1s-MTG.zip` | With the minimal MindTheGapps set (Play Store, Play Services) |
| `…-o1s-AMTG.zip` | MTG plus the full Google suite: Google app ("Hey Google", Circle to Search) and Pixel apps (Phone, Messages, Contacts, Gboard, Calendar, Clock, Photos, Android System Intelligence) |
| `recovery.tar` | LineageOS recovery for Odin (works for all variants), in the [2026-10-06 release](../../releases/tag/lineage-23.2-20261006) |
| `SHA256SUMS` | Checksums |

**Updating** (same variant, no wipe): Settings → System → Updater, from LineageOS 24 or from the last 23.2 build ([2026-11-19](../../releases/tag/lineage-23.2-20261119)).

Installation, known issues and support: see the release notes and the [XDA thread](https://xdaforums.com/t/4804206/).

> [!WARNING]
> **Every build before `lineage-24.0-20270101` has known security holes in the kernel (GhostLock, Dirty Frag), including all 23.2 builds.** Please update. Your apps and data stay if you keep the same variant.

The last LineageOS 23.2 (Android 16) build stays available, but it won't get fixes: [2026-11-19](../../releases/tag/lineage-23.2-20261119).

## Source code
**How to build LineageOS 24, the full manifest and the patches: [los24](https://github.com/Macktherealonereally/galaxy-s21-exynos-lineageos-fixes/tree/main/los24)**

Every LineageOS 24 release has one tag for all three variants, with the same name in the source repos below.

| Release | Device tree o1s | universal2100-common | Kernel | Extra |
|---|---|---|---|---|
| [`lineage-24.0-20270101`](../../releases/tag/lineage-24.0-20270101) | [tag](https://github.com/Macktherealonereally/android_device_samsung_o1s/tree/lineage-24.0-20270101) | [tag](https://github.com/Macktherealonereally/android_device_samsung_universal2100-common/tree/lineage-24.0-20270101) | [tag](https://github.com/Macktherealonereally/android_kernel_samsung_universal2100/tree/lineage-24.0-20270101) | [hardware/samsung](https://github.com/Macktherealonereally/android_hardware_samsung/tree/lineage-24.0-20270101), [lineage-sdk](https://github.com/Macktherealonereally/android_lineage-sdk/tree/lineage-24.0-20270101), [Settings](https://github.com/Macktherealonereally/android_packages_apps_Settings/tree/lineage-24.0-20270101), [SetupWizard](https://github.com/Macktherealonereally/android_packages_apps_SetupWizard/tree/lineage-24.0-20270101), [Aperture](https://github.com/Macktherealonereally/android_packages_apps_Aperture/tree/lineage-24.0-20270101), [vendor_mack-apps](https://github.com/Macktherealonereally/vendor_mack-apps/tree/lineage-24.0-20270101), [vendor_amtg](https://github.com/Macktherealonereally/vendor_amtg/tree/lineage-24.0-20270101) (AMTG only) |
| [`lineage-24.0-20261231`](../../releases/tag/lineage-24.0-20261231) | [tag](https://github.com/Macktherealonereally/android_device_samsung_o1s/tree/lineage-24.0-20261231) | [tag](https://github.com/Macktherealonereally/android_device_samsung_universal2100-common/tree/lineage-24.0-20261231) | [tag](https://github.com/Macktherealonereally/android_kernel_samsung_universal2100/tree/lineage-24.0-20261231) | [hardware/samsung](https://github.com/Macktherealonereally/android_hardware_samsung/tree/lineage-24.0-20261231), [lineage-sdk](https://github.com/Macktherealonereally/android_lineage-sdk/tree/lineage-24.0-20261231), [Settings](https://github.com/Macktherealonereally/android_packages_apps_Settings/tree/lineage-24.0-20261231), [SetupWizard](https://github.com/Macktherealonereally/android_packages_apps_SetupWizard/tree/lineage-24.0-20261231), [Aperture](https://github.com/Macktherealonereally/android_packages_apps_Aperture/tree/lineage-24.0-20261231), [vendor_mack-apps](https://github.com/Macktherealonereally/vendor_mack-apps/tree/lineage-24.0-20261231), [vendor_amtg](https://github.com/Macktherealonereally/vendor_amtg/tree/lineage-24.0-20261231) (AMTG only) |
| [`lineage-24.0-20261229`](../../releases/tag/lineage-24.0-20261229) | [tag](https://github.com/Macktherealonereally/android_device_samsung_o1s/tree/lineage-24.0-20261229) | [tag](https://github.com/Macktherealonereally/android_device_samsung_universal2100-common/tree/lineage-24.0-20261229) | [tag](https://github.com/Macktherealonereally/android_kernel_samsung_universal2100/tree/lineage-24.0-20261229) | [hardware/samsung](https://github.com/Macktherealonereally/android_hardware_samsung/tree/lineage-24.0-20261229), [lineage-sdk](https://github.com/Macktherealonereally/android_lineage-sdk/tree/lineage-24.0-20261229), [Settings](https://github.com/Macktherealonereally/android_packages_apps_Settings/tree/lineage-24.0-20261229), [SetupWizard](https://github.com/Macktherealonereally/android_packages_apps_SetupWizard/tree/lineage-24.0-20261229), [Aperture](https://github.com/Macktherealonereally/android_packages_apps_Aperture/tree/lineage-24.0-20261229), [vendor_mack-apps](https://github.com/Macktherealonereally/vendor_mack-apps/tree/lineage-24.0-20261229), [vendor_amtg](https://github.com/Macktherealonereally/vendor_amtg/tree/lineage-24.0-20261229) (AMTG only) |
| [`lineage-24.0-20261222`](../../releases/tag/lineage-24.0-20261222) | [tag](https://github.com/Macktherealonereally/android_device_samsung_o1s/tree/lineage-24.0-20261222) | [tag](https://github.com/Macktherealonereally/android_device_samsung_universal2100-common/tree/lineage-24.0-20261222) | [tag](https://github.com/Macktherealonereally/android_kernel_samsung_universal2100/tree/lineage-24.0-20261222) | [hardware/samsung](https://github.com/Macktherealonereally/android_hardware_samsung/tree/lineage-24.0-20261222), [lineage-sdk](https://github.com/Macktherealonereally/android_lineage-sdk/tree/lineage-24.0-20261222), [Settings](https://github.com/Macktherealonereally/android_packages_apps_Settings/tree/lineage-24.0-20261222), [SetupWizard](https://github.com/Macktherealonereally/android_packages_apps_SetupWizard/tree/lineage-24.0-20261222), [Aperture](https://github.com/Macktherealonereally/android_packages_apps_Aperture/tree/lineage-24.0-20261222), [vendor_mack-apps](https://github.com/Macktherealonereally/vendor_mack-apps/tree/lineage-24.0-20261222), [vendor_amtg](https://github.com/Macktherealonereally/vendor_amtg/tree/lineage-24.0-20261222) (AMTG only) |

Changes to the other repos (frameworks/base, Launcher3 and so on) are patches in the `los24` folder above. The device trees and the kernel are based on the [exy2100](https://github.com/exy2100) trees.

- [vendor_mack-apps](https://github.com/Macktherealonereally/vendor_mack-apps): Aurora Store as a prebuilt (sha256-pinned, fetched at build time; the APK is not in git). Aurora's GPL source is attached to each release that contains it.
- [vendor_amtg](https://github.com/Macktherealonereally/vendor_amtg): the AMTG layer (makefiles, permission lists, fetch script with pinned hashes). The Google APKs are not in the repo.
- Every fix explained (symptom → log → cause → fix → PR): [galaxy-s21-exynos-lineageos-fixes](https://github.com/Macktherealonereally/galaxy-s21-exynos-lineageos-fixes)

<details>
<summary><b>Source code of the older LineageOS 23.2 releases</b></summary>

Every release has a tag with the same name in the source repos below, pointing at exactly the commits that were built. Branches named `next-…` may move ahead of the last build.

| Release | Device tree o1s | universal2100-common | Kernel | Extra |
|---|---|---|---|---|
| `lineage-23.2-20261006` | – | – | [`lineage-23.2-20261006`](https://github.com/Macktherealonereally/android_kernel_samsung_universal2100/tree/lineage-23.2-20261006) | – |
| `lineage-23.2-20261020` (MTG hotfix) | [tag](https://github.com/Macktherealonereally/android_device_samsung_o1s/tree/lineage-23.2-20261020) | [tag](https://github.com/Macktherealonereally/android_device_samsung_universal2100-common/tree/lineage-23.2-20261020) | same as 20261006 | frameworks/base patch |
| `test-2026-10-21` (NG, MTG) | [tag](https://github.com/Macktherealonereally/android_device_samsung_o1s/tree/test-2026-10-21) | [tag](https://github.com/Macktherealonereally/android_device_samsung_universal2100-common/tree/test-2026-10-21) | same as 20261006 | frameworks/base patch, vendor_mack-apps |
| `lineage-23.2-20261021-amtg` (AMTG) | [tag](https://github.com/Macktherealonereally/android_device_samsung_o1s/tree/lineage-23.2-20261021-amtg) | [tag](https://github.com/Macktherealonereally/android_device_samsung_universal2100-common/tree/lineage-23.2-20261021-amtg) | same as 20261006 | frameworks/base patch, vendor_mack-apps, vendor_amtg |
| `lineage-23.2-20261031` (NG, MTG, AMTG) | NG/MTG: [tag](https://github.com/Macktherealonereally/android_device_samsung_o1s/tree/lineage-23.2-20261031); AMTG: [tag](https://github.com/Macktherealonereally/android_device_samsung_o1s/tree/lineage-23.2-20261031-amtg) | [tag](https://github.com/Macktherealonereally/android_device_samsung_universal2100-common/tree/lineage-23.2-20261031) | [tag](https://github.com/Macktherealonereally/android_kernel_samsung_universal2100/tree/lineage-23.2-20261031) | frameworks/base patches, [Settings](https://github.com/Macktherealonereally/android_packages_apps_Settings/tree/lineage-23.2-20261031), [Aperture](https://github.com/Macktherealonereally/android_packages_apps_Aperture/tree/lineage-23.2-20261031), vendor_mack-apps, vendor_amtg (AMTG only) |
| `lineage-23.2-20261106` (NG, MTG, AMTG) | NG/MTG: [tag](https://github.com/Macktherealonereally/android_device_samsung_o1s/tree/lineage-23.2-20261106); AMTG: [tag](https://github.com/Macktherealonereally/android_device_samsung_o1s/tree/lineage-23.2-20261106-amtg) (same commits as 20261031) | [tag](https://github.com/Macktherealonereally/android_device_samsung_universal2100-common/tree/lineage-23.2-20261106) | [tag](https://github.com/Macktherealonereally/android_kernel_samsung_universal2100/tree/lineage-23.2-20261106) | frameworks/base patches, [SetupWizard](https://github.com/Macktherealonereally/android_packages_apps_SetupWizard/tree/lineage-23.2-20261106), [Settings](https://github.com/Macktherealonereally/android_packages_apps_Settings/tree/lineage-23.2-20261106), [Aperture](https://github.com/Macktherealonereally/android_packages_apps_Aperture/tree/lineage-23.2-20261106), [vendor_mack-apps](https://github.com/Macktherealonereally/vendor_mack-apps/tree/lineage-23.2-20261106), vendor_amtg (AMTG only) |
| `lineage-23.2-20261119` (NG, MTG, AMTG) | [tag](https://github.com/Macktherealonereally/android_device_samsung_o1s/tree/lineage-23.2-20261119) | [tag](https://github.com/Macktherealonereally/android_device_samsung_universal2100-common/tree/lineage-23.2-20261119) | – | see the [release notes](../../releases/tag/lineage-23.2-20261119) |

- Device trees: forks of the exy2100 trees, [android_device_samsung_o1s](https://github.com/Macktherealonereally/android_device_samsung_o1s) and [android_device_samsung_universal2100-common](https://github.com/Macktherealonereally/android_device_samsung_universal2100-common). Working branches: o1s `next-2026-10-31` (NG/MTG) and `next-amtg-2026-10-31` (AMTG), common `next-2026-10-31`.
- Kernel: [android_kernel_samsung_universal2100](https://github.com/Macktherealonereally/android_kernel_samsung_universal2100), branch `lineage-23.2-20261006` (releases up to 20261021) and `lineage-23.2-20261031` (adds the charging-voltage fix) and `lineage-23.2-20261106` (adds exFAT support: sdFAT also registers as `exfat`).
- OpenEUICC (GPLv3): [OpenEUICC fork, branch `lineage-23.2-20261006`](https://gitea.angry.im/Macktherealonereally/OpenEUICC/src/branch/lineage-23.2-20261006) (used by all releases so far).
- frameworks/base (MTG and AMTG builds, from 20261020 on): one patch on LineageOS `lineage-23.2`, [privapp-updated-allowlist](https://github.com/Macktherealonereally/galaxy-s21-exynos-lineageos-fixes/tree/main/patches/lineage-frameworks-base/privapp-updated-allowlist). It lets Play services updated from the Play Store get the privileged permissions our allowlist grants it. This is a deliberate change from AOSP, made only for these GApps builds; it is not submitted upstream.
- frameworks/base (20261031): three more patches on top of that one, in [qs-lock-and-tile-gap](https://github.com/Macktherealonereally/galaxy-s21-exynos-lineageos-fixes/tree/main/patches/lineage-frameworks-base/qs-lock-and-tile-gap): the optional "Lock network and security" quick settings lock and a tile icon-gap fix. Apply `privapp-updated-allowlist` first, then these.
- Settings (20261031): [android_packages_apps_Settings](https://github.com/Macktherealonereally/android_packages_apps_Settings), branch `lineage-23.2-20261031`, one commit on exy2100's `lineage-23.2` (the setting for the quick settings lock).
- Aperture (20261031): [android_packages_apps_Aperture](https://github.com/Macktherealonereally/android_packages_apps_Aperture), branch `lineage-23.2-20261031`, one commit on LineageOS `lineage-23.2` (preview matches the video aspect ratio and frame rate).
- frameworks/base (20261106): one more patch, [frp-secret-reset-after-verify](https://github.com/Macktherealonereally/galaxy-s21-exynos-lineageos-fixes/tree/main/patches/lineage-frameworks-base/frp-secret-reset-after-verify) (factory reset protection stays off after the old screen lock was verified). Apply it after the patches above.
- SetupWizard (20261106): [android_packages_apps_SetupWizard](https://github.com/Macktherealonereally/android_packages_apps_SetupWizard), branch `lineage-23.2-20261106`, one commit on LineageOS `lineage-23.2` (asks for the previous screen lock after a reset, so a new lock can be set).
- [vendor_mack-apps](https://github.com/Macktherealonereally/vendor_mack-apps): Aurora Store as a prebuilt (sha256-pinned, fetched at build time; the APK is not in git). Aurora's GPL source is attached to each release that contains it. From 20261106 on, Aurora Store is a normal removable user app, installed once per user by a small system helper (`MackAppInstaller`); branch `lineage-23.2-20261106`, tags as in the table.
- [vendor_amtg](https://github.com/Macktherealonereally/vendor_amtg): the AMTG layer (makefiles, permission lists, fetch script with pinned hashes). The Google APKs are not in the repo.
- MindTheGapps: [vendor_gapps](https://gitlab.com/MindTheGapps/vendor_gapps), branch `baklava`, commit `f8cdcff`.
- Every fix explained (symptom → log → cause → fix → PR): [galaxy-s21-exynos-lineageos-fixes](https://github.com/Macktherealonereally/galaxy-s21-exynos-lineageos-fixes)

</details>

## Credits
@ata-kaner, @mst8981 and @Flopster101 (exy2100 trees and kernel), ExtremeXT and everyone on Exynos AOSP, krazey (open-source IMS stack), PeterCxy and septs (OpenEUICC), the MindTheGapps team.

The fixes were developed with the help of Claude (Anthropic) as a coding assistant; every change was tested on my own S21.

*Your warranty is now void. Knox will trip; Samsung Pay/Wallet and Secure Folder stop working for good. Make a backup first.*
