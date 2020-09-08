This project targets a toolchain for Vera home automation controllers. [Vera](https://getvera.com/) is a product of Vera Control, Ltd. Other products are the Ezlo controllers. These are out of scope for now. The toolchain in this project does not contain or rebuild the Vera firmware, but attempts to create an environment for building applications or libraries for use on an Vera device.

The official list of firmware releases is announced in the [Vera Community](https://community.getvera.com/) and in the [Release Notes](https://support.getvera.com/hc/en-us/sections/360003971134-Release-Notes) section of their support page. Those source typically do not contain download links, nor contain information on the Linux internals. This page attempts to add that information.

The overview below may contain errors and probably is incomplete (as multiple builds are sometimes released under the same release).

Firmware releases
=================

| Release | Version for VeraEdge | Version for VeraPlus | Version for VeraSecure | OpenWrt release |
|---|---|---|---|---|
| [7.0.31+ (Hotfix 2)](https://support.getvera.com/hc/en-us/articles/360016196880-UI7-Vera-Firmware-Update-Version-7-0-31-new-Cloud-storage-service-1-7-5185-1-7-5186-1-7-5187-September-2nd-2020) | 1.7.5185 | [1.7.5186](https://dl.mios.com/rl/HF_2/731/mt7621_Luup_ui7-1.7.5186-en-mios.squashfs) | 1.7.5187 | Not updated |
| [7.0.31 (Hotfix 1)](https://support.getvera.com/hc/en-us/articles/360011038779-UI7-Vera-Firmware-Update-Version-7-0-31-1-7-4969-1-7-4970-1-7-4971-March-2nd-2020) | 1.7.4969 | [1.7.4970](https://dl.mios.com/rl/HF/731/mt7621_Luup_ui7-1.7.4970-en-mios.squashfs) | 1.7.4971 | Not updated |
| 7.0.31 ([community thread](https://community.getvera.com/t/release-notes-ui7-vera-firmware-update-v-7-0-31-1-7-4954-1-7-4955-1-7-4956-february-19th-2020/212487), [community thread BETA 2](https://community.getvera.com/t/vera-7-31-core-firmware-beta-2-release/212335)) | [1.7.4954](https://dl.mios.com/rl/LIVE/731/mt7620a_Luup_ui7-1.7.4954-en-mios.squashfs) | [1.7.4955]( https://dl.mios.com/rl/LIVE/731/mt7621_Luup_ui7-1.7.4955-en-mios.squashfs) | [1.7.4956](https://dl.mios.com/rl/LIVE/731/mt7621s_Luup_ui7-1.7.4956-en-mios.squashfs) | Not updated |
| [7.0.30](https://support.getvera.com/hc/en-us/articles/360038208454-UI7-Vera-Software-Update-VeraProtect-Version-7-0-30-1-7-4832-1-7-4833-1-7-4834-November-20th-2019) | 1.7.4832 | [1.7.4833](https://dl.mios.com/firmware/mt7621/mios/release/mt7621_Luup_ui7-1.7.4833-en-mios.squashfs) | 1.7.4834 | Not updated |
| 7.0.30 [community thread BETA](https://community.getvera.com/t/vera-7-30-core-firmware-beta-release/210665) | [1.7.4799](https://dl.mios.com/mt7620a_betafirmware/mt7620a_Luup_ui7-1.7.4799-en-mios.squashfs) | [1.7.4800](https://dl.mios.com/firmware/mt7621/mios/release/mt7621_Luup_ui7-1.7.4800-en-mios.squashfs) | [1.7.4801](https://dl.mios.com/firmware/mt7621/mios/release/mt7621s_Luup_ui7-1.7.4801-en-mios.squashfs) | Not updated |
| [7.0.29](https://support.getvera.com/hc/en-us/articles/360021949813-UI7-Web-UI-7-0-29-GA-April-24-2019) | 1.7.4452 | [1.7.4453](http://dl.mios.com/firmware/mt7621/mios/release/mt7621_Luup_ui7-1.7.4453-en-mios.squashfs) | 1.7.4454 | Not updated |
| 7.0.29 revoked? [dead link to release notes](https://support.getvera.com/customer/en/portal/articles/2972778-ui7-%E2%96%BE-vera-software-update-%E2%96%BE-version-7-0-29-beta-1-7-4413-1-7-4414-1-7-4415-%E2%96%BE-april-2-2019) | 1.7.4413 | 1.7.4414 | 1.7.4415 | ? |
| ? || [1.7.4150](https://dl.mios.com/firmware/mt7621/mios/release/mt7621_Luup_ui7-1.7.4150-en-mios.squashfs) || ? |
| [7.0.27](https://support.getvera.com/hc/en-us/sections/360003971134-Release-Notes) | 1.7.4000 | [1.7.4001](http://dl.mios.com/firmware/mt7621/mios/release/mt7621_Luup_ui7-1.7.4001-en-mios.squashfs) | 1.7.4002 | ? |
| [7.0.26.01](https://support.getvera.com/hc/en-us/articles/360021751874-UI7-Vera-Software-Update-Version-7-0-26-01-1-7-1030-1-7-3830-1-7-3831-1-7-3832-May-14-2018) | 1.7.3830 | 1.7.3831 | 1.7.3832 | ? |
| [7.0.25.01](https://support.getvera.com/hc/en-us/articles/360021751894-UI7-Vera-Software-Update-Version-7-0-25-01-1-7-1017-1-7-3500-1-7-3532-1-7-3535-January-30-2018) | 1.7.3500 | 1.7.3532 | 1.7.3535 | ? |
| [7.0.25}(https://support.getvera.com/hc/en-us/articles/360021751934-UI7-Vera-Software-Update-Version-7-0-25-1-7-1017-1-7-3500-1-7-3501-1-7-3502-January-15-2018) | 1.7.3500 | 1.7.3501 | 1.7.3502 | ? |
| [7.0.24](https://support.getvera.com/hc/en-us/articles/360021751954-UI7-Software-Update-Version-7-0-24-1-7-1011-1-7-3452-1-7-3453-1-7-3454-December-19-2017) | 1.7.3452 | 1.7.3453 | 1.7.3454 | ? |
| [7.0.22](https://support.getvera.com/hc/en-us/articles/360021949853-UI7-Software-Update-Version-7-0-22-August-3-2017) | 1.7.3014 | 1.7.3015 | 1.7.3016 | ? |
| [7.0.21](https://support.getvera.com/hc/en-us/articles/360021949873-UI7-Software-Update-Version-7-0-21-June-19-2017-1-7-947-1-7-2931-1-7-2935-1-7-2937-) | 1.7.2931 | 1.7.2935 | 1.7.2937 | ? |
| [7.0.20](https://support.getvera.com/hc/en-us/articles/360021751974-UI7-Version-7-0-20-1-7-919-1-7-2607-1-7-2608-February-21-2017) | 1.7.919 | 1.7.2607 | [1.7.2608](http://dl.mios.com/firmware/mt7621/mios/release/mt7621_Luup_ui7-1.7.2608-en-mios.squashf) | Not updated |
| [7.0.19](https://support.getvera.com/hc/en-us/articles/360021751994-UI7-Version-7-0-19-1-7-902-1-7-2406-1-7-2414-December-12-2016) | 1.7.2406 | 1.7.2414 | - | ? |
| [7.0.17](https://support.getvera.com/hc/en-us/articles/360021949893-UI7-Version-7-0-17-1-7-855-1-7-2139-1-7-2138-August-24-2016) | 1.7.2139 | [1.7.2138](http://dl.mios.com/firmware/mt7621/mios/release/mt7621_Luup_ui7-1.7.2138-en-mios.squashfs) | - | ? |
| [7.0.15](https://support.getvera.com/hc/en-us/articles/360021752014-UI7-Version-7-0-15-1-7-830-1-7-2043-1-7-2044-July-12th-2016) | 1.7.2043 | [1.7.2044](http://dl.mios.com/firmware/mt7621/mios/release/mt7621_Luup_ui7-1.7.2044-en-mios.squashfs) | - | ? |
| ? | | [1.7.1786](http://dl.mios.com/firmware/mt7621/mios/release/mt7621_Luup_ui7-1.7.1786-en-mios.squashfs) | - | ? |
| [7.0.13](https://support.getvera.com/hc/en-us/articles/360021949913-UI7-Version-7-0-13-1-7-760-1-7-1707-1-7-1754-January-21-2016) | 1.7.1707 | 1.7.1754 | - | ? |
| [7.0.1](https://support.getvera.com/hc/en-us/articles/360021752174-UI7-General-Availability-Release-Version-7-0-1-1-7-374-Sep-28-2014) | [1.7.374](http://download.mios.com/rt3662_betafirmware/rt3662_Luup_ui7-1.7.374-en-mios.squashfs) | - | - | ? |
