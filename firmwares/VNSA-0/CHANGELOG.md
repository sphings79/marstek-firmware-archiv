# Changelog — VNSA-0 (Marstek Venus A)

🇬🇧 **English** · [🇩🇪 Deutsch](CHANGELOG.de.md)

## Control v147 — 2026-12-16

_Based on the existing v147:_

- Improved the connection to German electricity meters
- Improved third-party server configuration in Ethernet mode
- Fixed occasionally missing HTTP data uploads

<sub>Issue [#83](../../../../issues/83) · File `147_control_VNSA-0_20260128172708cb8110237.bin` · SHA-256 `58566b93ba65…`</sub>

## Control v149.1 (Beta) — 2026-10-12

- V149 Alternate

<sub>Issue [#52](../../../../issues/52) · File `1491_control_VNSA-0_app_1491_0528_145327.bin` · SHA-256 `271c60265478…`</sub>

## BMS v115 — 2026-10-08

- VNSA115 Official Edition

<sub>Issue [#51](../../../../issues/51) · File `115_bms_VNSA-0_VEPRO_BMS_V115_APP_20260901_ota_174540.bin` · SHA-256 `d44833daebeb…`</sub>

## FC41D v202512040647 — 2026-10-06

_No release notes._

<sub>Issue [#50](../../../../issues/50) · File `202512040647_fc41d_VNSA-0_202512271054507d95a7957.rbl` · SHA-256 `63c2f3531306…`</sub>

## Control v151 — 2026-10-06

- Optimize modbus tcp stability
- The problem that DOD cannot be discharged due to abnormal status before optimization
- Add Ymodel upgrade type verification
- Optimize AI mode verification and query the current AI strategy of the device
- Fixed the pre-release server URL error, causing data upload failure.
- Optimize the stability of Https upload data
- Optimize CT communication frequency to 1.1S

<sub>Issue [#49](../../../../issues/49) · File `151_control_VNSA-0_ems_app_0151_0928_095826.bin` · SHA-256 `5cceb230f28c…`</sub>

## BMS v110 — 2026-10-06

- Maximum charge-discharge current modified to 40a

<sub>Issue [#48](../../../../issues/48) · File `110_bms_VNSA-0_VABMS_APP_110_ota_163748.bin` · SHA-256 `f4ee89c8837f…`</sub>

## Control v150.8 (Beta) — 2026-09-10

- For testing only

<sub>Issue [#41](../../../../issues/41) · File `1508_control_VNSA-0_app_1508_0819_182932.bin` · SHA-256 `664623dd130c…`</sub>

## Control v150.9 (Beta) — 2026-09-10

- Fixed a fault when PV generation drops out during surplus feed-in
- Fixed the LED blinking continuously
- Improved CT connection stability and phase detection

<sub>Issue [#40](../../../../issues/40) · File `1509_control_VNSA-0_ems_app_1509_0908_093804.bin` · SHA-256 `a8c58127189e…`</sub>

## Micro v119 — 2026-09-05

- Optimised the zero-crossing switching point of the grid relay
- Fixed the inverter being unable to start forced charging on its own below 6 % battery SOC
- Changed the off-grid port overload thresholds from 1.1 / 1.25 / 1.4× to 1.1 / 1.2×
- Adjusted the LLC soft-start gain point to prevent damage to the power stage

<sub>Issue [#39](../../../../issues/39) · File `119_micro_VNSA-0_VA_inv_app_0119_0326_ota_144725.bin` · SHA-256 `b00254c28127…`</sub>

## Control v148 — 2026-09-05

- Monthly update 148

<sub>Issue [#38](../../../../issues/38) · File `148_control_VNSA-0_app_0148_0330_104509.bin` · SHA-256 `02b5088cc9cf…`</sub>

## Control v150 — 2026-08-26

- Fixed faulty Local API transmission in Ethernet mode
- Fixed failing HTTP updates in Ethernet mode
- Added a peak-shaving function
- Fixed data loss caused by overlong HTTP payloads
- Switched the meter connection to CT_TYPE

<sub>Issue [#36](../../../../issues/36) · File `150_control_VNSA-0_app_0150_0811_114724.bin` · SHA-256 `7dbff622f394…`</sub>

## BMS v109 — 2026-08-26

- See changelog

<sub>Issue [#35](../../../../issues/35) · File `109_bms_VNSA-0_20251226103854b52c66481.bin` · SHA-256 `ceabe476044b…`</sub>

## Control v149 — 2026-08-12

- Added further OpenAPI functions; fixed the ES interface returning PV data as 0 and UPS being displayed incorrectly after a manual switchover
- Added a recovery mechanism for I²C deadlocks, fixing EEPROM read errors
- Added support for French electricity meters
- Extended the HTTP upload with the IP address and the cumulative battery charge/discharge energy (VE3 only)
- Optimised surplus feed-in to the grid
- Fixed the DOD configuration being sent incorrectly
- Changed the HTTP upload interval to 5 minutes; fixed incorrect cell voltage readings on the VA
- Maximum power configuration is now supported

<sub>Issue [#23](../../../../issues/23) · File `149_control_VNSA-0_app_0149_0528_102448.bin` · SHA-256 `f14fede53a07…`</sub>

## Control v148.7 (Beta) — 2026-08-12

- Added further OpenAPI functions (see the OpenAPI documentation); fixed the ES interface returning PV data as 0 and UPS being displayed incorrectly after a manual switchover
- Added a recovery mechanism for I²C deadlocks, fixing EEPROM read errors
- Added support for French electricity meters
- Extended the HTTP upload with the IP address and the cumulative battery charge/discharge energy (VE3 only)
- Optimised surplus feed-in to the grid
- Fixed the DOD setting being sent incorrectly from the app
- Added parallel updating of several devices in Wi-Fi mode (enabled in special builds only)

<sub>Issue [#2](../../../../issues/2) · File `1487_control_VNSA-0_app_1487_0511_1_155731.bin` · SHA-256 `338151c19b98…`</sub>

## Micro v121.1 (Beta) — 2026-08-12

- Improved the VA off-grid port's capability to drive loads behind an RCD

<sub>Issue [#24](../../../../issues/24) · File `1211_micro_VNSA-0_VA_inv_app_1211_0520_ota_193621.bin` · SHA-256 `277611ea8982…`</sub>

## Micro v119.3 (Beta) — 2026-08-12

_Use only together with BMS firmware V110.5._

- Optimised deep-discharge recovery

<sub>Issue [#3](../../../../issues/3) · File `1193_micro_VNSA-0_VA_inv_app_1193_0512_ota_092355.bin` · SHA-256 `4735bbe75d69…`</sub>

## BMS v110.5 (Beta) — 2026-08-12

_Use only together with micro-inverter firmware V119.3 or later._

- Deep-discharge recovery of the battery via PV start, together with the inverter
- Optimised the forced-charge logic

<sub>Issue [#22](../../../../issues/22) · File `1105_bms_VNSA-0_VA50A_APP_V1105_ota_144658.bin` · SHA-256 `c642c7ea1e84…`</sub>

