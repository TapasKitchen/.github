# Tapas Kitchen

Unofficial Android ROMs, and the source to build them, for the Redmi Note 12 4G (`tapas`) and its NFC model (`topaz`).

[Telegram channel](https://t.me/TapasKitchen) · [Support chat](https://t.me/TapasKitchenChat)

## Downloads

| ROM | Android | Google apps | Signed with | Get it |
|---|---|---|---|---|
| LineageOS 24.0 | 17 | No | Public test keys | [Post and links](https://t.me/TapasKitchen/2) |
| Lunaris AOSP 3.15 | 16 | Yes | Our own keys | [Post and links](https://t.me/TapasKitchen/5) |

Each post has the changelog, screenshots and flashing guide.

**Before you flash**

- Back up your data. Installing either ROM for the first time erases the phone.
- Install the matching Xiaomi firmware first. The ROMs do not include it.
  - `tapas`: OS2.0.210.0.VMTMIXM
  - `topaz`: OS2.0.211.0.VMGMIXM
- Never flash firmware made for the other model. It can leave the phone unable to start.
- Never lock the bootloader while a custom ROM is installed.

## Build it yourself

| Android | Works with | Start here |
|---|---|---|
| 17 | LineageOS 24.0 | [Build guide](https://github.com/TapasKitchen/local_manifests#readme) and [`tapas.xml`](https://github.com/TapasKitchen/local_manifests/blob/main/local_manifests/tapas.xml) |
| 16 QPR2 | Lunaris 16.2. Written to also fit LineageOS 23.2 and ROMs based on it, which we have not built. | [`tapas-16.xml`](https://github.com/TapasKitchen/local_manifests/blob/rjriajul/tapas-16-branches/local_manifests/tapas-16.xml) |

GitHub shows the Android 16 branches first. For Android 17, use branch `17` in each repo the manifest lists.

## Main repos

| Repo | What it holds |
|---|---|
| [local_manifests](https://github.com/TapasKitchen/local_manifests) | Source lists and the build guide |
| [android_device_xiaomi_tapas](https://github.com/TapasKitchen/android_device_xiaomi_tapas) | Device tree |
| [proprietary_vendor_xiaomi_tapas](https://github.com/TapasKitchen/proprietary_vendor_xiaomi_tapas) | Closed files from Xiaomi and Qualcomm, taken from OS2.0.210.0.VMTMIXM |
| [android_device_xiaomi_tapas-kernel](https://github.com/TapasKitchen/android_device_xiaomi_tapas-kernel) | The compiled 5.15.202 kernel both ROMs use |
| [kernel_common-android13-5.15-lts](https://github.com/TapasKitchen/kernel_common-android13-5.15-lts) | Kernel source for our 5.15.227 update. Not in any ROM yet. |
| [OTA](https://github.com/TapasKitchen/OTA) | Update lists for the Lunaris Updater app |

The other repos hold SELinux policy, Qualcomm and Xiaomi hardware code, Dolby and the Xiaomi camera app.

## Report a problem

Post in the [support chat](https://t.me/TapasKitchenChat) with your model, the ROM and its build date, and the steps that cause the problem. Logs can contain phone numbers and SIM details, so do not post them in public.

## Credits

- [Masood-J](https://github.com/Masood-J), [Ali Hasan](https://github.com/AliHasan7671) and [SM6225 Android Playground](https://github.com/SM6225-Android-Playground) for the device tree and hardware repos ours are based on
- [LineageOS](https://github.com/LineageOS) and [Lunaris AOSP](https://github.com/Lunaris-AOSP)
- [dkpost3](https://github.com/dkpost3) for Dolby fixes
- [@DINESH_4k_king](https://t.me/DINESH_4k_king) for testing

These builds are not made or supported by Xiaomi, LineageOS or Lunaris AOSP.
