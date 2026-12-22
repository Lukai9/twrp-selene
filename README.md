# TWRP for Redmi 10 (selene)

GitHub Actions build of TWRP 12.1 for the Xiaomi Redmi 10 (2021, codename `selene`, MediaTek Helio G88 / mt6768).

- Source: [minimal-manifest-twrp](https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp) branch `twrp-12.1`
- Device tree: [hasan6034/recovery_device_xiaomi_selene](https://github.com/hasan6034/recovery_device_xiaomi_selene), pinned to a commit given when the workflow runs

The device has no recovery partition (recovery-as-boot, A/B). The output is a boot image: try it first with `fastboot boot twrp-3.7-selene-boot.img`, which installs nothing.

Run it from the **Actions** tab → **Build TWRP (selene)** → **Run workflow**. Finished images appear under **Releases**.
