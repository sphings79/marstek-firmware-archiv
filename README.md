# Marstek Firmware Archive

[![Stars](https://img.shields.io/github/stars/sphings79/marstek-firmware-archiv?style=flat&logo=github&label=stars)](https://github.com/sphings79/marstek-firmware-archiv/stargazers)
[![Firmware](https://img.shields.io/badge/firmware--files-90-blue)](#available-firmware)
[![Updated](https://img.shields.io/github/last-commit/sphings79/marstek-firmware-archiv?label=last%20updated)](https://github.com/sphings79/marstek-firmware-archiv/commits/main)

🇬🇧 **English** · [🇩🇪 Deutsch](README.de.md)

**Community archive of original Marstek OTA firmware.** Download the firmware
for **Marstek Venus E, Venus D, Venus A, Saturn/B2500** and the **CT002 / P1
smart meters** — each version with release notes in English and German, its
SHA-256 checksum, file size and a per-device changelog.

> ⭐ **Does this archive help you?** A star costs one click, and it is what makes
> other Marstek owners find it in the first place.

## Why a firmware archive?

- **Make downgrades possible at all.** Marstek only ever serves the *current*
  version. Once an update causes trouble, there is no way back without an archive.
- **Save it before you update.** A version's download URL disappears the moment
  the update is triggered on the device.
- **See what actually changed.** Marstek writes its release notes in Chinese —
  here they sit translated and versioned side by side.

> [!WARNING]
> Flashing firmware is at your own risk. The files are untouched originals from
> Marstek's update servers, but a failed update can brick a device. Before
> flashing, make sure both the device code **and** the module (Control, BMS,
> Micro, MPPT, FC41D) match your hardware.

## Supported devices

| Device code | Model | Firmware |
|-------------|-------|----------|
| `HMA-1` | — | [1 version](#hma-1) |
| `HME-3` | Marstek Smart Meter CT002 / P1 | [4 versions](#hme-3--marstek-smart-meter-ct002--p1) |
| `HME-4` | Marstek Smart Meter CT002 / P1 | [4 versions](#hme-4--marstek-smart-meter-ct002--p1) |
| `HMG-1` | Marstek Venus E 2.0 | [1 version](#hmg-1--marstek-venus-e-20) |
| `HMG-50` | Marstek Venus E Gen 1/2 | [8 versions](#hmg-50--marstek-venus-e-gen-12) |
| `HMI-1` | Marstek Saturn M Microinverter 800 W | [1 version](#hmi-1--marstek-saturn-m-microinverter-800-w) |
| `HMI-5` | Marstek Saturn M2-1000 Microinverter 1000 W | [2 versions](#hmi-5--marstek-saturn-m2-1000-microinverter-1000-w) |
| `HMJ-2` | Marstek Saturn / B2500 v2 | [4 versions](#hmj-2--marstek-saturn--b2500-v2) |
| `JPLS-8H` | Marstek Jupiter C Plus | [8 versions](#jpls-8h--marstek-jupiter-c-plus) |
| `SMR-0` | Marstek P1 Meter CT003 | [1 version](#smr-0--marstek-p1-meter-ct003) |
| `VNSA-0` | Marstek Venus A | [17 versions](#vnsa-0--marstek-venus-a) |
| `VNSD-0` | Marstek Venus D | [14 versions](#vnsd-0--marstek-venus-d) |
| `VNSE3-0` | Marstek Venus E 3.0 | [20 versions](#vnse3-0--marstek-venus-e-30) |
| `VNSEMINI-0` | Marstek Venus E Mini | [5 versions](#vnsemini-0--marstek-venus-e-mini) |

Your device code is shown in the Marstek app, and the
[Firmware Checker](#-firmware-checker-tool) reads it out for you.

## 🔍 Firmware Checker tool

The **Marstek Firmware Checker** queries the firmware currently offered for your
devices straight from Marstek, lets you save it, and submits it here
automatically:

- 🌐 **Hosted tool:** <https://sphings-dev.de/marstek/marstek-fw-checker/>
- 💻 **Source:** <https://github.com/sphings79/marstek-fw-checker>

> [!IMPORTANT]
> **Firmware can only be saved as long as the update has not been triggered yet.**
> The moment you start the update on the device, the download URL is gone. So
> save the firmware **before** updating.

> [!NOTE]
> The tool stores **no login data**. Your Marstek credentials are used for the
> query only and are never saved.

> Maintained automatically. New firmware is submitted through GitHub issues
> labelled `firmware-submission` and filed by a GitHub Action. A daily job also
> compares this archive against
> [rweijnen/marstek-firmware-archive](https://github.com/rweijnen/marstek-firmware-archive) and proposes
> missing versions as a pull request (marked ↗ ref).

## Available firmware

### HMA-1

#### FC41D

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v202512040635 | 666.95 KB | 2026-11-11 | [📁 202512040635_fc41d_HMA-1_20251204_162614.rbl](firmwares/HMA-1/FC41D/202512040635/202512040635_fc41d_HMA-1_20251204_162614.rbl) | - |  |

### HME-3 — Marstek Smart Meter CT002 / P1

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v122 | 76 KB | 2025-12-01 | [📁 122_HME-3_2025091516373099b077494.bin](firmwares/HME-3/122/122_HME-3_2025091516373099b077494.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | UDP protocol v4: fixed a UDP reset bug |
| v118 | 72 KB | 2025-10-27 | [📁 118_HME-3_2025071415581563c0d7425.bin](firmwares/HME-3/118/118_HME-3_2025071415581563c0d7425.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | Optimised SML meter readings |
| v117 | 72 KB | 2025-08-25 | [📁 117_HME-3_20250702110345eebe62348.bin](firmwares/HME-3/117/117_HME-3_20250702110345eebe62348.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | 1. Optimised UDP reception and restart behaviour<br>2. Added a Bluetooth command for updating the Quectel module<br>3. CT3: fixed a bug in the 7E1 configuration, improved SML parsing and added SML protocol logging |
| v116 | 68 KB | 2025-11-14 | [📁 116_HME-3_20250610173327b6ce85859.bin](firmwares/HME-3/116/116_HME-3_20250610173327b6ce85859.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | 1. BLE and MQTT now report live values for phases A, B, C and the combined total<br>2. Added Bluetooth setup for open (passwordless) Wi-Fi networks<br>3. Encryption now uses the new MQTT server certificate<br>4. UDP protocol extended with energy meter readings |

### HME-4 — Marstek Smart Meter CT002 / P1

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v202512040647 | 666.92 KB | 2026-12-10 | [📁 HME-4_202512040647_110620.rbl](firmwares/HME-4/202512040647/HME-4_202512040647_110620.rbl) | [#82](../../issues/82) |  |
| v202506141125 | 662.03 KB | 2026-08-21 | [📁 202506141125_HME-4_20250625175845d30f22583.rbl](firmwares/HME-4/202506141125/202506141125_HME-4_20250625175845d30f22583.rbl) | [#32](../../issues/32) |  |
| v124 | 72 KB | 2026-08-12 | [📁 124_HME-4_20250915163554648799838.bin](firmwares/HME-4/124/124_HME-4_20250915163554648799838.bin) | [#9](../../issues/9) | UDP protocol v4: fixed a UDP reset bug |
| v120 | 66 KB | 2025-08-25 | [📁 120_HME-4_202507021110400569f6547.bin](firmwares/HME-4/120/120_HME-4_202507021110400569f6547.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | 1. Optimised UDP reception and restart behaviour<br>2. Added a Bluetooth command for updating the Quectel module<br>3. Raised the number of connectable slave devices to 15 |

### HMG-1 — Marstek Venus E 2.0

#### BMS

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v216 | 72 KB | 2026-10-30 | [📁 216_bms_HMG-1_2026010611325667a1e9823.bin](firmwares/HMG-1/BMS/216/216_bms_HMG-1_2026010611325667a1e9823.bin) | - | Compatible with a 5 kWh BMS |

### HMG-50 — Marstek Venus E Gen 1/2

#### BMS

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v216 | 72 KB | 2025-09-08 | [📁 216_bms_HMG-50_20250902100339408038111.bin](firmwares/HMG-50/BMS/216/216_bms_HMG-50_20250902100339408038111.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | Fixed SOC jumps at a low state of charge |
| v215 | 72 KB | 2025-08-25 | [📁 215_bms_HMG-50_20250806112046448ef9739.bin](firmwares/HMG-50/BMS/215/215_bms_HMG-50_20250806112046448ef9739.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | 1. Raised the full-charge hysteresis from 97 to 99 %<br>2. Improved firmware update stability |

#### Control

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v158.1 (Beta) | 238 KB | 2026-10-27 | [📁 1581_control_HMG-50_ac_app_1581_0228_1_164255.bin](firmwares/HMG-50/Control/1581/1581_control_HMG-50_ac_app_1581_0228_1_164255.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | Optimized AI mode execution exception |
| v158 | 238 KB | 2026-10-27 | [📁 158_control_HMG-50_ac_app_0158_0228_2_102913.bin](firmwares/HMG-50/Control/158/158_control_HMG-50_ac_app_0158_0228_2_102913.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | 1. New manual mode spontaneous self-use function<br>2. Added AI mode to support 30min and 15min strategies<br>3. Added MQTT protocol to query AI policy status and AI status marker bits<br>4. Added panel LED light control function<br>5. Added phase detection function<br>6. Api adds UPS, Bluetooth lock, DoD and panel led switch functions |
| v156 | 236 KB | 2026-07-31 | [📁 156_control_HMG-50_20251118172129117290445.bin](firmwares/HMG-50/Control/156/156_control_HMG-50_20251118172129117290445.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | 1. Bluetooth broadcasting can now be switched on and off<br>2. Added configuration for a third-party server<br>3. Improved OpenAPI interface stability |
| v155 | 232 KB | 2025-10-27 | [📁 155_control_HMG-50_202509161548003ff722863.bin](firmwares/HMG-50/Control/155/155_control_HMG-50_202509161548003ff722863.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | 1. Added cumulative tracking of charge and discharge time<br>2. The grid connection standard can now be pushed to the device |
| v153 | 222 KB | 2025-08-25 | [📁 153_control_HMG-50_202505301136007a5b57023.bin](firmwares/HMG-50/Control/153/153_control_HMG-50_202505301136007a5b57023.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | 1. Network setup now supports open (passwordless) Wi-Fi<br>2. Fixed various known issues |

#### FC41D

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v202501211626 | 664.53 KB | 2026-11-16 | [📁 202501211626_fc41d_HMG-50_202502151733090a8104372.rbl](firmwares/HMG-50/FC41D/202501211626/202501211626_fc41d_HMG-50_202502151733090a8104372.rbl) | - |  |

### HMI-1 — Marstek Saturn M Microinverter 800 W

#### Control

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v132 | 96 KB | 2026-10-30 | [📁 132_control_HMI-1_20251010160748845913037.bin](firmwares/HMI-1/Control/132/132_control_HMI-1_20251010160748845913037.bin) | - | Optimize system operation |

### HMI-5 — Marstek Saturn M2-1000 Microinverter 1000 W

#### Control

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v132 | 96 KB | 2026-10-30 | [📁 132_control_HMI-5_20251010160748845913037.bin](firmwares/HMI-5/Control/132/132_control_HMI-5_20251010160748845913037.bin) | - | Optimize system operation |

#### FC41D

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v202512040649 | 667.05 KB | 2026-10-30 | [📁 202512040649_fc41d_HMI-5_20251218114942352277587.rbl](firmwares/HMI-5/FC41D/202512040649/202512040649_fc41d_HMI-5_20251218114942352277587.rbl) | - |  |

### HMJ-2 — Marstek Saturn / B2500 v2

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v202512040635 | 666.95 KB | 2026-10-30 | [📁 202512040635_HMJ-2_20251204_144106.rbl](firmwares/HMJ-2/202512040635/202512040635_HMJ-2_20251204_144106.rbl) | [#58](../../issues/58) |  |
| v202409090159 | 663.77 KB | 2026-10-30 | [📁 202409090159_HMJ-2_20250211163732a201f9183.rbl](firmwares/HMJ-2/202409090159/202409090159_HMJ-2_20250211163732a201f9183.rbl) | - |  |
| v116 | 160 KB | 2026-10-25 | [📁 116_HMJ-2_202508051050536604e3965.bin](firmwares/HMJ-2/116/116_HMJ-2_202508051050536604e3965.bin) | [#54](../../issues/54) |  |
| v110 | 146 KB | 2026-07-24 | [📁 110_HMJ-2_20250523160631745d66082.bin](firmwares/HMJ-2/110/110_HMJ-2_20250523160631745d66082.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) |  |

### JPLS-8H — Marstek Jupiter C Plus

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v217 | 96 KB | 2026-11-02 | [📁 217_JPLS-8H_20251014151654c62ef6524.bin](firmwares/JPLS-8H/217/217_JPLS-8H_20251014151654c62ef6524.bin) | [#60](../../issues/60) | Shorten the time to unlock BMS |
| v213 | 96 KB | 2026-11-23 | [📁 213_JPLS-8H_20250818162315786f61350.bin](firmwares/JPLS-8H/213/213_JPLS-8H_20250818162315786f61350.bin) | [#74](../../issues/74) | Modify the photovoltaic open-circuit voltage threshold; the rest is consistent with 212. |
| v144 | 166 KB | 2026-12-25 | [📁 144_JPLS-8H_app_0144_1201_163117.bin](firmwares/JPLS-8H/144/144_JPLS-8H_app_0144_1201_163117.bin) | - | Optimising the packet splitting issue requires synchronised updates with the BMS |
| v143 | 166 KB | 2026-11-08 | [📁 143_JPLS-8H_app_0143_1012_182945.bin](firmwares/JPLS-8H/143/143_JPLS-8H_app_0143_1012_182945.bin) | - | http data upload adds SOC and MOS status of each package in BMS |
| v142 | 166 KB | 2026-11-30 | [📁 142_JPLS-8H_app_0142_0331_155951.bin](firmwares/JPLS-8H/142/142_JPLS-8H_app_0142_0331_155951.bin) | [#78](../../issues/78) | Version Update 142 |
| v39 | 94 KB | 2026-12-23 | [📁 39_JPLS-8H_JPLS_BMS_V39_APP_20261012_ota_181904.bin](firmwares/JPLS-8H/39/39_JPLS-8H_JPLS_BMS_V39_APP_20261012_ota_181904.bin) | - | small reange test,no oush |
| v38 | 94 KB | 2026-11-27 | [📁 38_JPLS-8H_BMS_JPLS_V38_app__0716_ota_234758.bin](firmwares/JPLS-8H/38/38_JPLS-8H_BMS_JPLS_V38_app__0716_ota_234758.bin) | [#77](../../issues/77) | Optimize package splitting logic |
| v37 | 94 KB | 2026-10-30 | [📁 37_JPLS-8H_jp37_ota_180048.bin](firmwares/JPLS-8H/37/37_JPLS-8H_jp37_ota_180048.bin) | - | Integrated logic optimization |

### SMR-0 — Marstek P1 Meter CT003

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v113 | 999.72 KB | 2026-10-30 | [📁 113_SMR-0_app_pack_170853.rbl](firmwares/SMR-0/113/113_SMR-0_app_pack_170853.rbl) | - | Prevent rebooting: the Quectel ATE function has been disabled to stop endless reset loops |

### VNSA-0 — Marstek Venus A

#### BMS

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v115 | 106 KB | 2026-10-08 | [📁 115_bms_VNSA-0_VEPRO_BMS_V115_APP_20260901_ota_174540.bin](firmwares/VNSA-0/BMS/115/115_bms_VNSA-0_VEPRO_BMS_V115_APP_20260901_ota_174540.bin) | [#51](../../issues/51) | VNSA115 Official Edition |
| v110.5 (Beta) | 102 KB | 2026-08-12 | [📁 1105_bms_VNSA-0_VA50A_APP_V1105_ota_144658.bin](firmwares/VNSA-0/BMS/1105/1105_bms_VNSA-0_VA50A_APP_V1105_ota_144658.bin) | [#22](../../issues/22) | *Use only together with micro-inverter firmware V119.3 or later.*<br>1. Deep-discharge recovery of the battery via PV start, together with the inverter<br>2. Optimised the forced-charge logic |
| v110 | 102 KB | 2026-10-06 | [📁 110_bms_VNSA-0_VABMS_APP_110_ota_163748.bin](firmwares/VNSA-0/BMS/110/110_bms_VNSA-0_VABMS_APP_110_ota_163748.bin) | [#48](../../issues/48) | Maximum charge-discharge current modified to 40a |
| v109 | 102 KB | 2026-08-26 | [📁 109_bms_VNSA-0_20251226103854b52c66481.bin](firmwares/VNSA-0/BMS/109/109_bms_VNSA-0_20251226103854b52c66481.bin) | [#35](../../issues/35) | See changelog |

#### Control

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v151 | 382 KB | 2026-10-06 | [📁 151_control_VNSA-0_ems_app_0151_0928_095826.bin](firmwares/VNSA-0/Control/151/151_control_VNSA-0_ems_app_0151_0928_095826.bin) | [#49](../../issues/49) | 1. Optimize modbus tcp stability<br>2. The problem that DOD cannot be discharged due to abnormal status before optimization<br>3. Add Ymodel upgrade type verification<br>4. Optimize AI mode verification and query the current AI strategy of the device<br>5. Fixed the pre-release server URL error, causing data upload failure.<br>6. Optimize the stability of Https upload data<br>7. Optimize CT communication frequency to 1.1S |
| v150.9 (Beta) | 382 KB | 2026-09-10 | [📁 1509_control_VNSA-0_ems_app_1509_0908_093804.bin](firmwares/VNSA-0/Control/1509/1509_control_VNSA-0_ems_app_1509_0908_093804.bin) | [#40](../../issues/40) | 1. Fixed a fault when PV generation drops out during surplus feed-in<br>2. Fixed the LED blinking continuously<br>3. Improved CT connection stability and phase detection |
| v150.8 (Beta) | 378 KB | 2026-09-10 | [📁 1508_control_VNSA-0_app_1508_0819_182932.bin](firmwares/VNSA-0/Control/1508/1508_control_VNSA-0_app_1508_0819_182932.bin) | [#41](../../issues/41) | For testing only |
| v150 | 378 KB | 2026-08-26 | [📁 150_control_VNSA-0_app_0150_0811_114724.bin](firmwares/VNSA-0/Control/150/150_control_VNSA-0_app_0150_0811_114724.bin) | [#36](../../issues/36) | 1. Fixed faulty Local API transmission in Ethernet mode<br>2. Fixed failing HTTP updates in Ethernet mode<br>3. Added a peak-shaving function<br>4. Fixed data loss caused by overlong HTTP payloads<br>5. Switched the meter connection to CT_TYPE |
| v149.1 (Beta) | 374 KB | 2026-10-12 | [📁 1491_control_VNSA-0_app_1491_0528_145327.bin](firmwares/VNSA-0/Control/1491/1491_control_VNSA-0_app_1491_0528_145327.bin) | [#52](../../issues/52) | V149 Alternate |
| v149 | 374 KB | 2026-08-12 | [📁 149_control_VNSA-0_app_0149_0528_102448.bin](firmwares/VNSA-0/Control/149/149_control_VNSA-0_app_0149_0528_102448.bin) | [#23](../../issues/23) | 1. Added further OpenAPI functions; fixed the ES interface returning PV data as 0 and UPS being displayed incorrectly after a manual switchover<br>2. Added a recovery mechanism for I²C deadlocks, fixing EEPROM read errors<br>3. Added support for French electricity meters<br>4. Extended the HTTP upload with the IP address and the cumulative battery charge/discharge energy (VE3 only)<br>5. Optimised surplus feed-in to the grid<br>6. Fixed the DOD configuration being sent incorrectly<br>7. Changed the HTTP upload interval to 5 minutes; fixed incorrect cell voltage readings on the VA<br>8. Maximum power configuration is now supported |
| v148.7 (Beta) | 374 KB | 2026-08-12 | [📁 1487_control_VNSA-0_app_1487_0511_1_155731.bin](firmwares/VNSA-0/Control/1487/1487_control_VNSA-0_app_1487_0511_1_155731.bin) | [#2](../../issues/2) | 1. Added further OpenAPI functions (see the OpenAPI documentation); fixed the ES interface returning PV data as 0 and UPS being displayed incorrectly after a manual switchover<br>2. Added a recovery mechanism for I²C deadlocks, fixing EEPROM read errors<br>3. Added support for French electricity meters<br>4. Extended the HTTP upload with the IP address and the cumulative battery charge/discharge energy (VE3 only)<br>5. Optimised surplus feed-in to the grid<br>6. Fixed the DOD setting being sent incorrectly from the app<br>7. Added parallel updating of several devices in Wi-Fi mode (enabled in special builds only) |
| v148 | 368 KB | 2026-09-05 | [📁 148_control_VNSA-0_app_0148_0330_104509.bin](firmwares/VNSA-0/Control/148/148_control_VNSA-0_app_0148_0330_104509.bin) | [#38](../../issues/38) | Monthly update 148 |
| v147 | 362 KB | 2026-12-16 | [📁 147_control_VNSA-0_20260128172708cb8110237.bin](firmwares/VNSA-0/Control/147/147_control_VNSA-0_20260128172708cb8110237.bin) | [#83](../../issues/83) | *Based on the existing v147:*<br>1. Improved the connection to German electricity meters<br>2. Improved third-party server configuration in Ethernet mode<br>3. Fixed occasionally missing HTTP data uploads |

#### FC41D

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v202512040647 | 666.92 KB | 2026-10-06 | [📁 202512040647_fc41d_VNSA-0_202512271054507d95a7957.rbl](firmwares/VNSA-0/FC41D/202512040647/202512040647_fc41d_VNSA-0_202512271054507d95a7957.rbl) | [#50](../../issues/50) |  |

#### Micro

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v121.1 (Beta) | 143 KB | 2026-08-12 | [📁 1211_micro_VNSA-0_VA_inv_app_1211_0520_ota_193621.bin](firmwares/VNSA-0/Micro/1211/1211_micro_VNSA-0_VA_inv_app_1211_0520_ota_193621.bin) | [#24](../../issues/24) | Improved the VA off-grid port's capability to drive loads behind an RCD |
| v119.3 (Beta) | 143 KB | 2026-08-12 | [📁 1193_micro_VNSA-0_VA_inv_app_1193_0512_ota_092355.bin](firmwares/VNSA-0/Micro/1193/1193_micro_VNSA-0_VA_inv_app_1193_0512_ota_092355.bin) | [#3](../../issues/3) | *Use only together with BMS firmware V110.5.*<br>1. Optimised deep-discharge recovery |
| v119 | 143 KB | 2026-09-05 | [📁 119_micro_VNSA-0_VA_inv_app_0119_0326_ota_144725.bin](firmwares/VNSA-0/Micro/119/119_micro_VNSA-0_VA_inv_app_0119_0326_ota_144725.bin) | [#39](../../issues/39) | 1. Optimised the zero-crossing switching point of the grid relay<br>2. Fixed the inverter being unable to start forced charging on its own below 6 % battery SOC<br>3. Changed the off-grid port overload thresholds from 1.1 / 1.25 / 1.4× to 1.1 / 1.2×<br>4. Adjusted the LLC soft-start gain point to prevent damage to the power stage |

### VNSD-0 — Marstek Venus D

#### BMS

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v118 | 104 KB | 2026-08-12 | [📁 118_bms_VNSD-0_20260119100535e43806957.bin](firmwares/VNSD-0/BMS/118/118_bms_VNSD-0_20260119100535e43806957.bin) | [#25](../../issues/25) | OTA test |
| v117.7 (Beta) | 104 KB | 2026-08-12 | [📁 1177_bms_VNSD-0_20251010135647565eb2036.bin](firmwares/VNSD-0/BMS/1177/1177_bms_VNSD-0_20251010135647565eb2036.bin) | [#19](../../issues/19) | OTA test 117.7 |
| v117 | 104 KB | 2026-10-19 | [📁 117_bms_VNSD-0_20250917111019d3c315055.bin](firmwares/VNSD-0/BMS/117/117_bms_VNSD-0_20250917111019d3c315055.bin) | [#53](../../issues/53) | Sampling version 117, optimizing hibernation, upgrading logic. |

#### Control

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v151 | 384 KB | 2026-09-29 | [📁 151_control_VNSD-0_ems_app_0151_0929_094333.bin](firmwares/VNSD-0/Control/151/151_control_VNSD-0_ems_app_0151_0929_094333.bin) | [#46](../../issues/46) | 1. Optimize modbus tcp stability<br>2. The problem that DOD cannot be discharged due to abnormal status before optimization<br>3. Add Ymodel upgrade type verification<br>4. Optimize AI mode verification and query the current AI strategy of the device<br>5. Fixed the pre-release server URL error, causing data upload failure.<br>6. Optimize the stability of Https upload data<br>7. Optimize CT communication frequency to 1.1S |
| v150 | 380 KB | 2026-08-13 | [📁 150_control_VNSD-0_app_0150_0805_115146.bin](firmwares/VNSD-0/Control/150/150_control_VNSD-0_app_0150_0805_115146.bin) | [#28](../../issues/28) | 1. Fixed faulty Local API transmission in Ethernet mode<br>2. Fixed failing HTTP updates in Ethernet mode<br>3. Added a peak-shaving function<br>4. Fixed data loss caused by overlong HTTP payloads<br>5. Switched the meter connection to CT_TYPE |
| v149.2 (Beta) | 376 KB | 2026-08-12 | [📁 1492_control_VNSD-0_app_1492_0702_142136.bin](firmwares/VNSD-0/Control/1492/1492_control_VNSD-0_app_1492_0702_142136.bin) | [#17](../../issues/17) | Fixed incorrect data display caused by missing HTTP uploads |
| v149 | 376 KB | 2026-08-12 | [📁 149_control_VNSD-0_app_0149_0521_094621.bin](firmwares/VNSD-0/Control/149/149_control_VNSD-0_app_0149_0521_094621.bin) | [#4](../../issues/4) | 1. Added further OpenAPI functions; fixed the ES interface returning PV data as 0 and UPS being displayed incorrectly after a manual switchover<br>2. Added a recovery mechanism for I²C deadlocks, fixing EEPROM read errors<br>3. Added support for French electricity meters<br>4. Extended the HTTP upload with the IP address and the cumulative battery charge/discharge energy (VE3 only)<br>5. Optimised surplus feed-in to the grid<br>6. Fixed the DOD configuration being sent incorrectly<br>7. Changed the HTTP upload interval to 5 minutes; fixed incorrect cell voltage readings on the VA<br>8. Maximum power configuration is now supported<br>9. Venus D supports a maximum power of 2500 W |
| v147 | 364 KB | 2026-08-12 | [📁 147_control_VNSD-0_202601281721320b2053125.bin](firmwares/VNSD-0/Control/147/147_control_VNSD-0_202601281721320b2053125.bin) | [#16](../../issues/16) | *Based on the existing v147:*<br>1. Improved the connection to German electricity meters<br>2. Improved third-party server configuration in Ethernet mode<br>3. Fixed occasionally missing HTTP data uploads |

#### FC41D

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v202512040647 | 666.92 KB | 2026-08-21 | [📁 202512040647_fc41d_VNSD-0_202512271054507d95a7957.rbl](firmwares/VNSD-0/FC41D/202512040647/202512040647_fc41d_VNSD-0_202512271054507d95a7957.rbl) | [#31](../../issues/31) |  |
| v202409090159 | 663.77 KB | 2026-08-21 | [📁 202409090159_fc41d_VNSD-0_HM_HIE_FC41D_remote_ota.rbl](firmwares/VNSD-0/FC41D/202409090159/202409090159_fc41d_VNSD-0_HM_HIE_FC41D_remote_ota.rbl) | - | Installed 2024 baseline version of the FC41D communication module, served from the static hamedata URL. |

#### MPPT

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v104 | 96 KB | 2026-11-05 | [📁 104_mppt_VNSD-0_20251010134652a65a88005.bin](firmwares/VNSD-0/MPPT/104/104_mppt_VNSD-0_20251010134652a65a88005.bin) | [#61](../../issues/61) | Latest version 104 |
| v102.5 (Beta) | 95 KB | 2026-11-23 | [📁 1025_mppt_VNSD-0_20251011093355e11fe4918.bin](firmwares/VNSD-0/MPPT/1025/1025_mppt_VNSD-0_20251011093355e11fe4918.bin) | [#73](../../issues/73) | Added logic for actively unlocking the BMS and fixed the issue of abnormal frame count. |

#### Micro

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v116 | 113 KB | 2026-08-12 | [📁 116_micro_VNSD-0_vd_inv_app_0116_0702_ota_163439.bin](firmwares/VNSD-0/Micro/116/116_micro_VNSD-0_vd_inv_app_0116_0702_ota_163439.bin) | [#18](../../issues/18) | VD 2500w |
| v115 | 113 KB | 2026-08-12 | [📁 115_micro_VNSD-0_202601230921310c0e30687.bin](firmwares/VNSD-0/Micro/115/115_micro_VNSD-0_202601230921310c0e30687.bin) | [#21](../../issues/21) | Adapted to control firmware 147 |

### VNSE3-0 — Marstek Venus E 3.0

#### BMS

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v115 | 82 KB | 2026-08-12 | [📁 115_bms_VNSE3-0_Ac3.0BmsAPP_V115_ota_110451.bin](firmwares/VNSE3-0/BMS/115/115_bms_VNSE3-0_Ac3.0BmsAPP_V115_ota_110451.bin) | [#26](../../issues/26) | 1. Optimised the start-up check when SOC reads 100 % or 0 %<br>2. Deep-discharge recovery together with the inverter<br>3. Fixed a bug that could prevent charging and discharging after a full charge |
| v113 | 95 KB | 2026-08-12 | [📁 113_bms_VNSE3-0_Ac3.0BmsAPP_V113_ota_175955.bin](firmwares/VNSE3-0/BMS/113/113_bms_VNSE3-0_Ac3.0BmsAPP_V113_ota_175955.bin) | [#13](../../issues/13) | 1. Ampere-hour integration now runs in the timer interrupt using the inverter current<br>2. Added sleep-time calculation |
| v112 | 93 KB | 2026-07-07 | [📁 112_bms_VNSE3-0_20260121113157833696278.bin](firmwares/VNSE3-0/BMS/112/112_bms_VNSE3-0_20260121113157833696278.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | *Requires VNS firmware 117 and EMS firmware 147.*<br>1. The charge and discharge MOSFETs are now controlled externally |
| v110 | 89 KB | 2025-12-22 | [📁 110_bms_VNSE3-0_202512031001144fcbf8852.bin](firmwares/VNSE3-0/BMS/110/110_bms_VNSE3-0_202512031001144fcbf8852.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | Re-release of firmware 109 |
| v106 | 90 KB | 2025-10-27 | [📁 106_bms_VNSE3-0_2025081814112994acd7498.bin](firmwares/VNSE3-0/BMS/106/106_bms_VNSE3-0_2025081814112994acd7498.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | Fixed SOC jumps on BMS units with CORNEX cells |

#### Control

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v401 | 374 KB | 2026-11-24 | [📁 401_control_VNSE3-0_ems_app_0401_1109_175500.bin](firmwares/VNSE3-0/Control/401/401_control_VNSE3-0_ems_app_0401_1109_175500.bin) | [#76](../../issues/76) | Block all reset operations that may be caused by network issues; for use in Ukraine only |
| v151.1 (Beta) | 370 KB | 2026-10-30 | [📁 1511_control_VNSE3-0_ems_app_0151_0928_094421.bin](firmwares/VNSE3-0/Control/1511/1511_control_VNSE3-0_ems_app_0151_0928_094421.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | 1. Optimize modbus tcp stability<br>2. The problem that DOD cannot be discharged due to abnormal status before optimization<br>3. Add Ymodel upgrade type verification<br>4. Optimize AI mode verification and query the current AI strategy of the device<br>5. Fixed the pre-release server URL error, causing data upload failure.<br>6. Optimize the stability of Https upload data<br>7. Optimize CT communication frequency to 1.1S |
| v151 | 370 KB | 2026-09-29 | [📁 151_control_VNSE3-0_ems_app_0151_0928_094421.bin](firmwares/VNSE3-0/Control/151/151_control_VNSE3-0_ems_app_0151_0928_094421.bin) | [#47](../../issues/47) | 1. Optimize modbus tcp stability<br>2. The problem that DOD cannot be discharged due to abnormal status before optimization<br>3. Add Ymodel upgrade type verification<br>4. Optimize AI mode verification and query the current AI strategy of the device<br>5. Fixed the pre-release server URL error, causing data upload failure.<br>6. Optimize the stability of Https upload data<br>7. Optimize CT communication frequency to 1.1S |
| v150 | 366 KB | 2026-08-12 | [📁 150_control_VNSE3-0_app_0150_0804_151249.bin](firmwares/VNSE3-0/Control/150/150_control_VNSE3-0_app_0150_0804_151249.bin) | [#27](../../issues/27) | 1. Fixed faulty Local API transmission in Ethernet mode<br>2. Fixed failing HTTP updates in Ethernet mode<br>3. Added a peak-shaving function<br>4. Fixed data loss caused by overlong HTTP payloads<br>5. Switched the meter connection to CT_TYPE |
| v149 | 362 KB | 2026-08-12 | [📁 149_control_VNSE3-0_app_0149_0528_3_101940.bin](firmwares/VNSE3-0/Control/149/149_control_VNSE3-0_app_0149_0528_3_101940.bin) | [#12](../../issues/12) | 1. Added further OpenAPI functions; fixed the ES interface returning PV data as 0 and UPS being displayed incorrectly after a manual switchover<br>2. Added a recovery mechanism for I²C deadlocks, fixing EEPROM read errors<br>3. Added support for French electricity meters<br>4. Extended the HTTP upload with the IP address and the cumulative battery charge/discharge energy (VE3 only)<br>5. Optimised surplus feed-in to the grid<br>6. Fixed the DOD configuration being sent incorrectly<br>7. Changed the HTTP upload interval to 5 minutes; fixed incorrect cell voltage readings on the VA<br>8. Maximum power configuration is now supported |
| v148 | 358 KB | 2026-08-12 | [📁 148_control_VNSE3-0_app_0148_0331_093751.bin](firmwares/VNSE3-0/Control/148/148_control_VNSE3-0_app_0148_0331_093751.bin) | [#20](../../issues/20) | 1. Added data backup<br>2. Improved meter disconnection detection and phase detection<br>3. Fixed the MQTT connection flag being displayed incorrectly in Ethernet mode<br>4. Improved connection stability after an MQTT network dropout and reset<br>5. Fixed discharging becoming impossible after setting DOD a second time<br>6. Improved the third-party server connection; the timeout clearing function was removed |
| v147.6 (Beta) | 356 KB | 2026-03-13 | [📁 1476_control_VNSE3-0_app_1476_0312_182736.bin](firmwares/VNSE3-0/Control/1476/1476_control_VNSE3-0_app_1476_0312_182736.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | Improved MQTT connection stability |
| v147 | 352 KB | 2026-08-30 | [📁 147_control_VNSE3-0_202601281724177c3442083.bin](firmwares/VNSE3-0/Control/147/147_control_VNSE3-0_202601281724177c3442083.bin) | [#37](../../issues/37) | *Based on the existing v147:*<br>1. Improved the connection to German electricity meters<br>2. Improved third-party server configuration in Ethernet mode<br>3. Fixed occasionally missing HTTP data uploads |
| v144 | 346 KB | 2025-11-26 | [📁 144_control_VNSE3-0_20251118161530cc2d80857.bin](firmwares/VNSE3-0/Control/144/144_control_VNSE3-0_20251118161530cc2d80857.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | *New features:*<br>1. Anti-backfeed power setpoint: the power at the grid connection point can be set freely, and the device draws or feeds at that value continuously<br>2. Support for four additional meters — Netherlands: SMR-P1, Germany: SMR-IR, France: SMR-TIC, new CT002 version: TPM2-100CT<br>3. Configurable depth of discharge (DOD): the usable SOC range can be set to [(12–70 %) – 100 %]. In cold regions a higher lower limit is recommended, as it extends battery life<br>4. Device Bluetooth can be switched off via the server or the app<br>5. Third-party server connection via XID/VID, configurable in the app |

#### FC41D

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v202512040647 | 666.92 KB | 2026-09-23 | [📁 202512040647_fc41d_VNSE3-0_202512271054507d95a7957.rbl](firmwares/VNSE3-0/FC41D/202512040647/202512040647_fc41d_VNSE3-0_202512271054507d95a7957.rbl) | [#43](../../issues/43) |  |
| v202506241541 | 662.16 KB | 2026-11-05 | [📁 202506241541_fc41d_VNSE3-0_2025062416402018cf71689.rbl](firmwares/VNSE3-0/FC41D/202506241541/202506241541_fc41d_VNSE3-0_2025062416402018cf71689.rbl) | [#62](../../issues/62) |  |

#### Micro

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v121.0 (Beta) | 117 KB | 2026-11-13 | [📁 1210_micro_VNSE3-0_inv_app_1210_1110_ota_155120.bin](firmwares/VNSE3-0/Micro/1210/1210_micro_VNSE3-0_inv_app_1210_1110_ota_155120.bin) | - | Optimized the issue of backup disconnecting at irregular intervals |
| v119 | 117 KB | 2026-08-12 | [📁 119_micro_VNSE3-0_inv_app_0119_0326_ota_152726.bin](firmwares/VNSE3-0/Micro/119/119_micro_VNSE3-0_inv_app_0119_0326_ota_152726.bin) | [#14](../../issues/14) | Fixed forced charging not starting below 6 % SOC |
| v117 | 117 KB | 2026-12-16 | [📁 117_micro_VNSE3-0_202601211146163207f0416.bin](firmwares/VNSE3-0/Micro/117/117_micro_VNSE3-0_202601211146163207f0416.bin) | [#84](../../issues/84) | 1. Added off-grid port that can discharge to a minimum SOC of 8%.<br>2. Added off-grid 16A 1s protection<br>3. Added statistics for off-grid port discharge capacity |
| v116 | 115 KB | 2026-09-24 | [📁 116_micro_VNSE3-0_20251128103443b389c9748.bin](firmwares/VNSE3-0/Micro/116/116_micro_VNSE3-0_20251128103443b389c9748.bin) | [#45](../../issues/45) | Optimization After the device has been stationary for a long time, the battery is seriously out of power and cannot be strongly charged. |

### VNSEMINI-0 — Marstek Venus E Mini

#### Control

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v309 | 182.21 KB | 2026-11-19 | [📁 309_control_VNSEMINI-0_PMU_V135_186556_42_FF_152925.bin](firmwares/VNSEMINI-0/Control/309/309_control_VNSEMINI-0_PMU_V135_186556_42_FF_152925.bin) | [#70](../../issues/70) | 1. Optimized the reliability of Local API usage within the local area network<br>2. Optimized zero-point current calibration (for use with DC versions V269 or V513)<br>3. Added EcoTracker P1 and HomeWizard P1 meters<br>4. Added forced charging logic (when the grid is online and the SoC is below 5%, any mode will charge to 10%)<br>5. Added the function to restore factory settings by pressing and holding the button for ten seconds. |
| v301 | 178.25 KB | 2026-12-03 | [📁 301_control_VNSEMINI-0_PMU_V12D_182500_35_FF_093314.bin](firmwares/VNSEMINI-0/Control/301/301_control_VNSEMINI-0_PMU_V12D_182500_35_FF_093314.bin) | [#79](../../issues/79) | Optimize PMU software to adapt to interaction bugs in the latest app release |

#### DCDC

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v269 | 49.11 KB | 2026-12-07 | [📁 269_dcdc_VNSEMINI-0_DCDC_V10D_50260_E4_FF_153951.bin](firmwares/VNSEMINI-0/DCDC/269/269_dcdc_VNSEMINI-0_DCDC_V10D_50260_E4_FF_153951.bin) | - | 1. Optimize the reliability of the Local API for use within the local network.<br>2. Optimize zero-point current calibration (use with DC version V269 or V513).<br>3. Add EcoTracker P1 and HomeWizard P1 electricity meters.<br>4. Add strong charging logic (when the |

#### Micro

| Version | Size | Added | Download | Issue | Changes |
|---------|------|-------|----------|-------|---------|
| v276 | 97.26 KB | 2026-12-07 | [📁 276_micro_VNSEMINI-0_INV_V114_99560_E7_FFF_105225.bin](firmwares/VNSEMINI-0/Micro/276/276_micro_VNSEMINI-0_INV_V114_99560_E7_FFF_105225.bin) | - | 1. Optimize the reliability of the Local API for use within the local network.<br>2. Optimize zero-point current calibration (use with DC version V269 or V513).<br>3. Add EcoTracker P1 and HomeWizard P1 electricity meters.<br>4. Add strong charging logic (when the |
| v270 | 98.57 KB | 2026-10-29 | [📁 270_micro_VNSEMINI-0_INV_V10E_100904_AA_FF_111659.bin](firmwares/VNSEMINI-0/Micro/270/270_micro_VNSEMINI-0_INV_V10E_100904_AA_FF_111659.bin) | [#55](../../issues/55) | 1. Add grid-connected charging power limit 800W/1500W (available after the app is adapted)<br>2. Optimize temperature control to improve thermal management performance |

---

**Firmware files in total:** 90
**Last updated:** 2026-12-25 16:55:15 UTC

## Contributing

Missing a version? Pull it with the [Firmware Checker](#-firmware-checker-tool) and submit
it through the [issue template](../../issues/new?template=firmware-submission.md)
— the rest happens automatically. Every submission is verified against the file
size and CRC-16/MODBUS checksum reported by Marstek before it enters the archive.

## Changelogs

- Everything: [CHANGELOG.md](CHANGELOG.md)
- Per device: `firmwares/<device>/CHANGELOG.md`
- Per module: `firmwares/<device>/<type>/CHANGELOG.md`

German versions sit next to each file as `CHANGELOG.de.md`.

## Archive layout

- **Standard devices** (VNSD-0, VNSE3-0, VNSA-0, HMG-50): `firmwares/<device>/<type>/<version>/`
- **Flat devices** (HME-3, HME-4, HMJ-2): `firmwares/<device>/<version>/`
- **Comms module** (FC41D, the Wi-Fi module): stored as a firmware type under its device, e.g. `firmwares/VNSD-0/FC41D/<version>/` — an `.rbl` file

Every version folder holds the firmware file (`.bin` or `.rbl`) and a `metadata.json`
(download URL, SHA-256, file size, release notes incl. translations, issue reference).
