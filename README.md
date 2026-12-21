# Project Silicium UEFI for ARM64-Based Devices

<!-- ![Banner](https://github.com/Project-Silicium/Mu-Silicium/blob/main/Resources/Pictures/Banner.png) -->

## Description

This Project focuses on Making ARM-Based Devices Boot Operating Systems like Windows or Linux using Custom UEFI Firmware.

## Resources

- [Status](Status.md)
- [Building](Building.md)
- [Guides](https://github.com/Project-Silicium/Guides/blob/main/README.md)
- [Discord Server](https://discord.gg/Dx2QgMx7Sv)

## Frequently asked Questions

### **Is my Device Supported in this Project?**
- To Check if your Device is Supported, Take a Look at the Status Page Referenced in the Section Above.

### **What do I do if my Device isn't Supported in this Project?**
- We made some Guides that Explain How to Port your Device that are Referenced in the Section Above.

## Credits

[Microsoft](https://github.com/microsoft/) for their [Project Mu](https://microsoft.github.io/mu/) which Powers this Project. <br>
[WOA-Project](https://github.com/WOA-Project/) for their [mu_andromeda_platforms](https://github.com/WOA-Project/mu_andromeda_platforms/) which is used as Base for this Project. <br>
[Project Aloha](https://github.com/Project-Aloha/) for their [mu_aloha_platforms](https://github.com/Project-Aloha/mu_aloha_platforms/) which is used as Reference for some SoCs. <br>
[Open Surface RT](https://openrt.gitbook.io/open-surfacert/) for their Help on Tegra Related Stuff.

[sonic011gamer](https://github.com/sonic011gamer/) and [halal-beef](https://github.com/halal-beef/) for their Amazing Work on Exynos Related Stuff.

## License

All code except drivers in `GPLDrivers` & `GPLApplications` & `GPLLibrary` directories are licensed under BSD-2-Clause. <br />
GPL Drivers are licensed under `GPLv2` or later license.


## Ace 3V UniXNU payload support

`ace3v` (OnePlus Ace 3V / PJF110, SM7675) is a first-pass platform package forked from
the `uke` (Xiaomi Pad 7, SM7675) package. It keeps the shared SM7675 / Palawan
(`SOC_TYPE = 1`) platform code and the UniXNU payload decompression window
(`0xA8000000-0xB2000000`), with these board deltas:

- platform package: `Platforms/Xiaomi/ace3vPkg` (`ace3v.dsc` / `ace3v.fdf` / `ace3v.dec`),
  device config `Resources/Configs/ace3v.toml`
- SMBIOS: OnePlus / Ace 3V / ace3v / Ace_3V_PJF110
- frame buffer: 2772 x 1240
- MemoryMapLib static reservations: Ace 3V stock `reserved-memory` values
  (`adspslpi 54 MiB`, `xbl_ramdump @0x81a40000`, `q6_adsp_dtb @0xa2600000`,
  `device_info_mem`, `botloader_mem`, demura carveout `0x816e0000+0x320000`)
- binary drivers: `Binaries/muyu` (SM7675 device binaries already present in the
  Device-Binaries submodule; `SecParti.cfg` is identical on muyu and peridot)
- `ACE3V_VENDOR_HW = 0`, `USE_CUSTOM_DISPLAY_DRIVER = 0` (same first-pass scope as uke)

Build through UniXNU: `./unixnu build firmware --uefi ../uefi-ace3v -D ../UniXNU-ace3v`.
