# Marstek Firmware Archiv

[![Stars](https://img.shields.io/github/stars/sphings79/marstek-firmware-archiv?style=flat&logo=github&label=Sterne)](https://github.com/sphings79/marstek-firmware-archiv/stargazers)
[![Firmware](https://img.shields.io/badge/Firmware--Dateien-90-blue)](#verfügbare-firmware)
[![Updated](https://img.shields.io/github/last-commit/sphings79/marstek-firmware-archiv?label=zuletzt%20aktualisiert)](https://github.com/sphings79/marstek-firmware-archiv/commits/main)

[🇬🇧 English](README.md) · 🇩🇪 **Deutsch**

**Community-Archiv für originale Marstek-OTA-Firmware.** Hier findest du die
Firmware-Dateien für **Marstek Venus E, Venus D, Venus A, Saturn/B2500** und die
**CT002-/P1-Smart-Meter** zum Download — mit Release Notes auf Deutsch und
Englisch, SHA-256-Prüfsumme, Dateigröße und Changelog pro Version.

> ⭐ **Hilft dir das Archiv?** Ein Stern kostet einen Klick und sorgt dafür, dass
> andere Marstek-Nutzer es überhaupt finden.

## Warum ein Firmware-Archiv?

- **Downgrade möglich machen.** Marstek liefert immer nur die *aktuelle* Version
  aus. Wer nach einem Update Probleme hat, kommt ohne Archiv nicht zurück.
- **Vor dem Update sichern.** Die Download-URL einer Version verschwindet,
  sobald das Update auf dem Gerät angestoßen wurde.
- **Nachvollziehen, was sich ändert.** Die Release Notes kommen von Marstek auf
  Chinesisch — hier stehen sie übersetzt und versioniert nebeneinander.

> [!WARNING]
> Firmware-Updates auf eigene Gefahr. Die Dateien sind unveränderte Originale von
> Marsteks Update-Servern, aber ein fehlgeschlagenes Update kann ein Gerät
> unbrauchbar machen. Prüfe vor dem Flashen, dass Gerätecode **und** Modul
> (Control, BMS, Micro, MPPT, FC41D) zu deinem Gerät passen.

## Unterstützte Geräte

| Gerätecode | Modell | Firmware |
|------------|--------|----------|
| `HMA-1` | — | [1 Version](#hma-1) |
| `HME-3` | Marstek Smart Meter CT002 / P1 | [4 Versionen](#hme-3--marstek-smart-meter-ct002--p1) |
| `HME-4` | Marstek Smart Meter CT002 / P1 | [4 Versionen](#hme-4--marstek-smart-meter-ct002--p1) |
| `HMG-1` | Marstek Venus E 2.0 | [1 Version](#hmg-1--marstek-venus-e-20) |
| `HMG-50` | Marstek Venus E Gen 1/2 | [8 Versionen](#hmg-50--marstek-venus-e-gen-12) |
| `HMI-1` | Marstek Saturn M Microinverter 800 W | [1 Version](#hmi-1--marstek-saturn-m-microinverter-800-w) |
| `HMI-5` | Marstek Saturn M2-1000 Microinverter 1000 W | [2 Versionen](#hmi-5--marstek-saturn-m2-1000-microinverter-1000-w) |
| `HMJ-2` | Marstek Saturn / B2500 v2 | [4 Versionen](#hmj-2--marstek-saturn--b2500-v2) |
| `JPLS-8H` | Marstek Jupiter C Plus | [8 Versionen](#jpls-8h--marstek-jupiter-c-plus) |
| `SMR-0` | Marstek P1 Meter CT003 | [1 Version](#smr-0--marstek-p1-meter-ct003) |
| `VNSA-0` | Marstek Venus A | [17 Versionen](#vnsa-0--marstek-venus-a) |
| `VNSD-0` | Marstek Venus D | [14 Versionen](#vnsd-0--marstek-venus-d) |
| `VNSE3-0` | Marstek Venus E 3.0 | [20 Versionen](#vnse3-0--marstek-venus-e-30) |
| `VNSEMINI-0` | Marstek Venus E Mini | [5 Versionen](#vnsemini-0--marstek-venus-e-mini) |

Der Gerätecode steht in der Marstek-App bzw. wird vom
[Firmware-Checker](#-firmware-checker-tool) direkt mit ausgelesen.

## 🔍 Firmware-Checker-Tool

Mit dem **Marstek Firmware Checker** kannst du die aktuell verfügbare Firmware
für deine Geräte direkt bei Marstek abfragen, sichern und automatisch hierher
einreichen:

- 🌐 **Tool (gehostet):** <https://sphings-dev.de/marstek/marstek-fw-checker/>
- 💻 **Quellcode:** <https://github.com/sphings79/marstek-fw-checker>

> [!IMPORTANT]
> **Firmware kann nur gesichert werden, solange das Update noch nicht angestoßen
> wurde.** Sobald du das Update auf dem Gerät startest, ist die Download-URL nicht
> mehr abrufbar. Sichere die Firmware also **vor** dem Update.

> [!NOTE]
> Das Tool speichert **keine Logindaten**. Deine Marstek-Zugangsdaten werden nur
> für die Abfrage verwendet und nicht gespeichert.

> Automatisch gepflegt. Neue Firmware wird über GitHub-Issues mit dem Label
> `firmware-submission` eingereicht und per GitHub Action einsortiert.
> Zusätzlich gleicht ein täglicher Job das Archiv von
> [rweijnen/marstek-firmware-archive](https://github.com/rweijnen/marstek-firmware-archive)
> ab und schlägt fehlende Versionen per Pull Request vor (markiert mit ↗ ref).

## Verfügbare Firmware

### HMA-1

#### FC41D

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v202512040635 | 666.95 KB | 2026-11-11 | [📁 202512040635_fc41d_HMA-1_20251204_162614.rbl](firmwares/HMA-1/FC41D/202512040635/202512040635_fc41d_HMA-1_20251204_162614.rbl) | - |  |

### HME-3 — Marstek Smart Meter CT002 / P1

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v122 | 76 KB | 2025-12-01 | [📁 122_HME-3_2025091516373099b077494.bin](firmwares/HME-3/122/122_HME-3_2025091516373099b077494.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | UDP-Protokoll v4: Fehler beim UDP-Reset behoben |
| v118 | 72 KB | 2025-10-27 | [📁 118_HME-3_2025071415581563c0d7425.bin](firmwares/HME-3/118/118_HME-3_2025071415581563c0d7425.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | SML-Auslesewerte optimiert |
| v117 | 72 KB | 2025-08-25 | [📁 117_HME-3_20250702110345eebe62348.bin](firmwares/HME-3/117/117_HME-3_20250702110345eebe62348.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | 1. UDP-Empfang und Neustartverhalten optimiert<br>2. Bluetooth-Befehl zum Aktualisieren des Quectel-Moduls ergänzt<br>3. CT3: Fehler in der 7E1-Konfiguration behoben, SML-Auswertung optimiert und Protokollausgabe für SML ergänzt |
| v116 | 68 KB | 2025-11-14 | [📁 116_HME-3_20250610173327b6ce85859.bin](firmwares/HME-3/116/116_HME-3_20250610173327b6ce85859.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | 1. BLE und MQTT liefern jetzt Momentanwerte für die Phasen A, B, C sowie die Summe<br>2. Bluetooth-Einrichtung für WLANs ohne Passwort ergänzt<br>3. Verschlüsselung mit neuem MQTT-Server-Zertifikat<br>4. UDP-Protokoll um Energiezählerstände erweitert |

### HME-4 — Marstek Smart Meter CT002 / P1

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v202512040647 | 666.92 KB | 2026-12-10 | [📁 HME-4_202512040647_110620.rbl](firmwares/HME-4/202512040647/HME-4_202512040647_110620.rbl) | [#82](../../issues/82) |  |
| v202506141125 | 662.03 KB | 2026-08-21 | [📁 202506141125_HME-4_20250625175845d30f22583.rbl](firmwares/HME-4/202506141125/202506141125_HME-4_20250625175845d30f22583.rbl) | [#32](../../issues/32) |  |
| v124 | 72 KB | 2026-08-12 | [📁 124_HME-4_20250915163554648799838.bin](firmwares/HME-4/124/124_HME-4_20250915163554648799838.bin) | [#9](../../issues/9) | UDP-Protokoll v4: Fehler beim UDP-Reset behoben |
| v120 | 66 KB | 2025-08-25 | [📁 120_HME-4_202507021110400569f6547.bin](firmwares/HME-4/120/120_HME-4_202507021110400569f6547.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | 1. UDP-Empfang und Neustartverhalten optimiert<br>2. Bluetooth-Befehl zum Aktualisieren des Quectel-Moduls ergänzt<br>3. Anzahl verbindbarer Slave-Geräte auf 15 erhöht |

### HMG-1 — Marstek Venus E 2.0

#### BMS

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v216 | 72 KB | 2026-10-30 | [📁 216_bms_HMG-1_2026010611325667a1e9823.bin](firmwares/HMG-1/BMS/216/216_bms_HMG-1_2026010611325667a1e9823.bin) | - | Kompatibel mit einem 5-kWh-BMS |

### HMG-50 — Marstek Venus E Gen 1/2

#### BMS

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v216 | 72 KB | 2025-09-08 | [📁 216_bms_HMG-50_20250902100339408038111.bin](firmwares/HMG-50/BMS/216/216_bms_HMG-50_20250902100339408038111.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | SOC-Sprünge bei niedrigem Ladestand behoben |
| v215 | 72 KB | 2025-08-25 | [📁 215_bms_HMG-50_20250806112046448ef9739.bin](firmwares/HMG-50/BMS/215/215_bms_HMG-50_20250806112046448ef9739.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | 1. Ladeschluss-Hysterese von 97 auf 99 % angehoben<br>2. Stabilität des Update-Vorgangs verbessert |

#### Control

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v158.1 (Beta) | 238 KB | 2026-10-27 | [📁 1581_control_HMG-50_ac_app_1581_0228_1_164255.bin](firmwares/HMG-50/Control/1581/1581_control_HMG-50_ac_app_1581_0228_1_164255.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | Ausführungsausnahme im KI-Modus optimieren |
| v158 | 238 KB | 2026-10-27 | [📁 158_control_HMG-50_ac_app_0158_0228_2_102913.bin](firmwares/HMG-50/Control/158/158_control_HMG-50_ac_app_0158_0228_2_102913.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | 1. Manueller Modus für Selbstnutzungsfunktion hinzugefügt<br>2. Der neue KI-Modus unterstützt 30-Minuten- und 15-Minuten-Strategien<br>3. MQTT-Protokoll hinzugefügt, um den AI-Richtlinienstatus und die AI-Status-Flag-Bits abzufragen<br>4. Panel-LED-Lichtsteuerungsfunktion hinzugefügt<br>5. Phasenerkennungsfunktion hinzugefügt<br>6. API fügt USV-, Bluetooth-Sperr-, DOD- und Panel-LED-Schalterfunktionen hinzu |
| v156 | 236 KB | 2026-07-31 | [📁 156_control_HMG-50_20251118172129117290445.bin](firmwares/HMG-50/Control/156/156_control_HMG-50_20251118172129117290445.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | 1. Bluetooth-Broadcast lässt sich ein- und ausschalten<br>2. Konfiguration eines Drittanbieter-Servers ergänzt<br>3. Stabilität der OpenAPI-Schnittstelle verbessert |
| v155 | 232 KB | 2025-10-27 | [📁 155_control_HMG-50_202509161548003ff722863.bin](firmwares/HMG-50/Control/155/155_control_HMG-50_202509161548003ff722863.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | 1. Kumulierte Erfassung der Lade- und Entladezeit ergänzt<br>2. Netzanschlussnorm lässt sich jetzt an das Gerät übertragen |
| v153 | 222 KB | 2025-08-25 | [📁 153_control_HMG-50_202505301136007a5b57023.bin](firmwares/HMG-50/Control/153/153_control_HMG-50_202505301136007a5b57023.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | 1. Einrichtung in WLANs ohne Passwort möglich<br>2. Verschiedene bekannte Probleme behoben |

#### FC41D

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v202501211626 | 664.53 KB | 2026-11-16 | [📁 202501211626_fc41d_HMG-50_202502151733090a8104372.rbl](firmwares/HMG-50/FC41D/202501211626/202501211626_fc41d_HMG-50_202502151733090a8104372.rbl) | - |  |

### HMI-1 — Marstek Saturn M Microinverter 800 W

#### Control

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v132 | 96 KB | 2026-10-30 | [📁 132_control_HMI-1_20251010160748845913037.bin](firmwares/HMI-1/Control/132/132_control_HMI-1_20251010160748845913037.bin) | - | Optimieren Sie den Systembetrieb |

### HMI-5 — Marstek Saturn M2-1000 Microinverter 1000 W

#### Control

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v132 | 96 KB | 2026-10-30 | [📁 132_control_HMI-5_20251010160748845913037.bin](firmwares/HMI-5/Control/132/132_control_HMI-5_20251010160748845913037.bin) | - | Optimieren Sie den Systembetrieb |

#### FC41D

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v202512040649 | 667.05 KB | 2026-10-30 | [📁 202512040649_fc41d_HMI-5_20251218114942352277587.rbl](firmwares/HMI-5/FC41D/202512040649/202512040649_fc41d_HMI-5_20251218114942352277587.rbl) | - |  |

### HMJ-2 — Marstek Saturn / B2500 v2

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v202512040635 | 666.95 KB | 2026-10-30 | [📁 202512040635_HMJ-2_20251204_144106.rbl](firmwares/HMJ-2/202512040635/202512040635_HMJ-2_20251204_144106.rbl) | [#58](../../issues/58) |  |
| v202409090159 | 663.77 KB | 2026-10-30 | [📁 202409090159_HMJ-2_20250211163732a201f9183.rbl](firmwares/HMJ-2/202409090159/202409090159_HMJ-2_20250211163732a201f9183.rbl) | - |  |
| v116 | 160 KB | 2026-10-25 | [📁 116_HMJ-2_202508051050536604e3965.bin](firmwares/HMJ-2/116/116_HMJ-2_202508051050536604e3965.bin) | [#54](../../issues/54) |  |
| v110 | 146 KB | 2026-07-24 | [📁 110_HMJ-2_20250523160631745d66082.bin](firmwares/HMJ-2/110/110_HMJ-2_20250523160631745d66082.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) |  |

### JPLS-8H — Marstek Jupiter C Plus

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v217 | 96 KB | 2026-11-02 | [📁 217_JPLS-8H_20251014151654c62ef6524.bin](firmwares/JPLS-8H/217/217_JPLS-8H_20251014151654c62ef6524.bin) | [#60](../../issues/60) | Verkürzen Sie die Zeit zum Entsperren des BMS |
| v213 | 96 KB | 2026-11-23 | [📁 213_JPLS-8H_20250818162315786f61350.bin](firmwares/JPLS-8H/213/213_JPLS-8H_20250818162315786f61350.bin) | [#74](../../issues/74) | Ändern Sie den Schwellenwert für die Leerlaufspannung der Photovoltaik, der Rest stimmt mit 212 überein |
| v144 | 166 KB | 2026-12-25 | [📁 144_JPLS-8H_app_0144_1201_163117.bin](firmwares/JPLS-8H/144/144_JPLS-8H_app_0144_1201_163117.bin) | - | Optimising the packet splitting issue requires synchronised updates with the BMS |
| v143 | 166 KB | 2026-11-08 | [📁 143_JPLS-8H_app_0143_1012_182945.bin](firmwares/JPLS-8H/143/143_JPLS-8H_app_0143_1012_182945.bin) | - | Der HTTP-Datenupload fügt den SOC- und MOS-Status jedes Pakets im BMS hinzu |
| v142 | 166 KB | 2026-11-30 | [📁 142_JPLS-8H_app_0142_0331_155951.bin](firmwares/JPLS-8H/142/142_JPLS-8H_app_0142_0331_155951.bin) | [#78](../../issues/78) | Versionsupdate 142 |
| v39 | 94 KB | 2026-12-23 | [📁 39_JPLS-8H_JPLS_BMS_V39_APP_20261012_ota_181904.bin](firmwares/JPLS-8H/39/39_JPLS-8H_JPLS_BMS_V39_APP_20261012_ota_181904.bin) | - | small reange test,no oush |
| v38 | 94 KB | 2026-11-27 | [📁 38_JPLS-8H_BMS_JPLS_V38_app__0716_ota_234758.bin](firmwares/JPLS-8H/38/38_JPLS-8H_BMS_JPLS_V38_app__0716_ota_234758.bin) | [#77](../../issues/77) | Optimieren Sie die Paketschneidelogik |
| v37 | 94 KB | 2026-10-30 | [📁 37_JPLS-8H_jp37_ota_180048.bin](firmwares/JPLS-8H/37/37_JPLS-8H_jp37_ota_180048.bin) | - | Integrierte Logikoptimierung |

### SMR-0 — Marstek P1 Meter CT003

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v113 | 999.72 KB | 2026-10-30 | [📁 113_SMR-0_app_pack_170853.rbl](firmwares/SMR-0/113/113_SMR-0_app_pack_170853.rbl) | - | Neustarts verhindern: Die ATE-Funktion des Quectel-Moduls wurde deaktiviert, um endlose Reset-Schleifen zu verhindern |

### VNSA-0 — Marstek Venus A

#### BMS

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v115 | 106 KB | 2026-10-08 | [📁 115_bms_VNSA-0_VEPRO_BMS_V115_APP_20260901_ota_174540.bin](firmwares/VNSA-0/BMS/115/115_bms_VNSA-0_VEPRO_BMS_V115_APP_20260901_ota_174540.bin) | [#51](../../issues/51) | Offizielle VNSA115-Version |
| v110.5 (Beta) | 102 KB | 2026-08-12 | [📁 1105_bms_VNSA-0_VA50A_APP_V1105_ota_144658.bin](firmwares/VNSA-0/BMS/1105/1105_bms_VNSA-0_VA50A_APP_V1105_ota_144658.bin) | [#22](../../issues/22) | *Nur zusammen mit Micro-Firmware ab V119.3 verwenden.*<br>1. Tiefentladungs-Rettung der Batterie über PV-Start, gemeinsam mit dem Wechselrichter<br>2. Zwangsladelogik optimiert |
| v110 | 102 KB | 2026-10-06 | [📁 110_bms_VNSA-0_VABMS_APP_110_ota_163748.bin](firmwares/VNSA-0/BMS/110/110_bms_VNSA-0_VABMS_APP_110_ota_163748.bin) | [#48](../../issues/48) | Der maximale Lade- und Entladestrom wird auf 40A geändert |
| v109 | 102 KB | 2026-08-26 | [📁 109_bms_VNSA-0_20251226103854b52c66481.bin](firmwares/VNSA-0/BMS/109/109_bms_VNSA-0_20251226103854b52c66481.bin) | [#35](../../issues/35) | Siehe Changelog |

#### Control

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v151 | 382 KB | 2026-10-06 | [📁 151_control_VNSA-0_ems_app_0151_0928_095826.bin](firmwares/VNSA-0/Control/151/151_control_VNSA-0_ems_app_0151_0928_095826.bin) | [#49](../../issues/49) | 1. Optimieren Sie die Modbus-TCP-Stabilität<br>2. Das Problem, dass DOD aufgrund eines abnormalen Status vor der Optimierung nicht entlassen werden kann<br>3. Fügen Sie die Überprüfung des Ymodel-Upgrade-Typs hinzu<br>4. Optimieren Sie die Überprüfung des KI-Modus und fragen Sie die aktuelle KI-Strategie des Geräts ab<br>5. Der URL-Fehler des Vorabversionsservers wurde behoben, der zu einem Fehler beim Hochladen der Daten führte.<br>6. Optimieren Sie die Stabilität von HTTP-Upload-Daten<br>7. Optimieren Sie die CT-Kommunikationsfrequenz auf 1,1 S |
| v150.9 (Beta) | 382 KB | 2026-09-10 | [📁 1509_control_VNSA-0_ems_app_1509_0908_093804.bin](firmwares/VNSA-0/Control/1509/1509_control_VNSA-0_ems_app_1509_0908_093804.bin) | [#40](../../issues/40) | 1. Störung behoben, wenn die PV-Erzeugung während der Überschusseinspeisung abbricht<br>2. Dauerhaftes Blinken der LED behoben<br>3. Stabilität der CT-Verbindung und die Phasenerkennung verbessert |
| v150.8 (Beta) | 378 KB | 2026-09-10 | [📁 1508_control_VNSA-0_app_1508_0819_182932.bin](firmwares/VNSA-0/Control/1508/1508_control_VNSA-0_app_1508_0819_182932.bin) | [#41](../../issues/41) | Nur für Testzwecke |
| v150 | 378 KB | 2026-08-26 | [📁 150_control_VNSA-0_app_0150_0811_114724.bin](firmwares/VNSA-0/Control/150/150_control_VNSA-0_app_0150_0811_114724.bin) | [#36](../../issues/36) | 1. Fehlerhaftes Senden der Local API im Ethernet-Modus behoben<br>2. Fehlgeschlagene HTTP-Updates im Ethernet-Modus behoben<br>3. Peak-Shaving-Funktion ergänzt<br>4. Datenverlust durch zu lange HTTP-Datensätze behoben<br>5. Anbindung des Stromzählers auf CT_TYPE-Verbindung umgestellt |
| v149.1 (Beta) | 374 KB | 2026-10-12 | [📁 1491_control_VNSA-0_app_1491_0528_145327.bin](firmwares/VNSA-0/Control/1491/1491_control_VNSA-0_app_1491_0528_145327.bin) | [#52](../../issues/52) | V149 Alternativversion |
| v149 | 374 KB | 2026-08-12 | [📁 149_control_VNSA-0_app_0149_0528_102448.bin](firmwares/VNSA-0/Control/149/149_control_VNSA-0_app_0149_0528_102448.bin) | [#23](../../issues/23) | 1. Weitere OpenAPI-Funktionen ergänzt; behoben: ES-Schnittstelle lieferte PV-Daten als 0, und nach manuellem Umschalten wurde fälschlich UPS angezeigt<br>2. Reparaturmechanismus bei I²C-Deadlock ergänzt, behebt Lesefehler am EEPROM<br>3. Unterstützung für französische Stromzähler ergänzt<br>4. HTTP-Datenupload um IP-Adresse und kumulierte Lade-/Entlademenge der Batterie erweitert (nur VE3)<br>5. Überschusseinspeisung ins Netz optimiert<br>6. Fehlerhafte Übertragung der DOD-Konfiguration behoben<br>7. HTTP-Upload-Intervall auf 5 Minuten geändert; fehlerhafte Zellspannungswerte beim VA behoben<br>8. Konfiguration der maximalen Leistung wird unterstützt |
| v148.7 (Beta) | 374 KB | 2026-08-12 | [📁 1487_control_VNSA-0_app_1487_0511_1_155731.bin](firmwares/VNSA-0/Control/1487/1487_control_VNSA-0_app_1487_0511_1_155731.bin) | [#2](../../issues/2) | 1. Weitere OpenAPI-Funktionen ergänzt (siehe OpenAPI-Dokumentation); behoben: ES-Schnittstelle lieferte PV-Daten als 0, und nach manuellem Umschalten wurde fälschlich UPS angezeigt<br>2. Reparaturmechanismus bei I²C-Deadlock ergänzt, behebt Lesefehler am EEPROM<br>3. Unterstützung für französische Stromzähler ergänzt<br>4. HTTP-Datenupload um IP-Adresse und kumulierte Lade-/Entlademenge der Batterie erweitert (nur VE3)<br>5. Überschusseinspeisung ins Netz optimiert<br>6. Fehlerhafte Übertragung der DOD-Einstellung aus der App behoben<br>7. Paralleles Update mehrerer Geräte im WLAN-Modus ergänzt (nur in Sonderversionen freigeschaltet) |
| v148 | 368 KB | 2026-09-05 | [📁 148_control_VNSA-0_app_0148_0330_104509.bin](firmwares/VNSA-0/Control/148/148_control_VNSA-0_app_0148_0330_104509.bin) | [#38](../../issues/38) | Monats-Update 148 |
| v147 | 362 KB | 2026-12-16 | [📁 147_control_VNSA-0_20260128172708cb8110237.bin](firmwares/VNSA-0/Control/147/147_control_VNSA-0_20260128172708cb8110237.bin) | [#83](../../issues/83) | *Aufbauend auf dem bisherigen v147:*<br>1. Anbindung deutscher Stromzähler optimiert<br>2. Konfiguration des Drittanbieter-Servers im Ethernet-Betrieb optimiert<br>3. Gelegentlich ausbleibende HTTP-Datenübertragungen behoben |

#### FC41D

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v202512040647 | 666.92 KB | 2026-10-06 | [📁 202512040647_fc41d_VNSA-0_202512271054507d95a7957.rbl](firmwares/VNSA-0/FC41D/202512040647/202512040647_fc41d_VNSA-0_202512271054507d95a7957.rbl) | [#50](../../issues/50) |  |

#### Micro

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v121.1 (Beta) | 143 KB | 2026-08-12 | [📁 1211_micro_VNSA-0_VA_inv_app_1211_0520_ota_193621.bin](firmwares/VNSA-0/Micro/1211/1211_micro_VNSA-0_VA_inv_app_1211_0520_ota_193621.bin) | [#24](../../issues/24) | Belastbarkeit des VA-Notstromausgangs mit vorgeschaltetem RCD verbessert |
| v119.3 (Beta) | 143 KB | 2026-08-12 | [📁 1193_micro_VNSA-0_VA_inv_app_1193_0512_ota_092355.bin](firmwares/VNSA-0/Micro/1193/1193_micro_VNSA-0_VA_inv_app_1193_0512_ota_092355.bin) | [#3](../../issues/3) | *Nur zusammen mit BMS-Firmware V110.5 verwenden.*<br>1. Tiefentladungs-Rettung optimiert |
| v119 | 143 KB | 2026-09-05 | [📁 119_micro_VNSA-0_VA_inv_app_0119_0326_ota_144725.bin](firmwares/VNSA-0/Micro/119/119_micro_VNSA-0_VA_inv_app_0119_0326_ota_144725.bin) | [#39](../../issues/39) | 1. Nulldurchgangs-Schaltpunkt des Netzrelais optimiert<br>2. Behoben: unter 6 % Batterie-SOC konnte der Wechselrichter die Zwangsladung nicht selbst starten<br>3. Überlastschwellen am Notstromausgang von 1,1 / 1,25 / 1,4-fach auf 1,1 / 1,2-fach geändert<br>4. Verstärkungspunkt des LLC-Sanftanlaufs angepasst, um Schäden an der Leistungsstufe zu vermeiden |

### VNSD-0 — Marstek Venus D

#### BMS

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v118 | 104 KB | 2026-08-12 | [📁 118_bms_VNSD-0_20260119100535e43806957.bin](firmwares/VNSD-0/BMS/118/118_bms_VNSD-0_20260119100535e43806957.bin) | [#25](../../issues/25) | OTA-Test |
| v117.7 (Beta) | 104 KB | 2026-08-12 | [📁 1177_bms_VNSD-0_20251010135647565eb2036.bin](firmwares/VNSD-0/BMS/1177/1177_bms_VNSD-0_20251010135647565eb2036.bin) | [#19](../../issues/19) | OTA-Test 117.7 |
| v117 | 104 KB | 2026-10-19 | [📁 117_bms_VNSD-0_20250917111019d3c315055.bin](firmwares/VNSD-0/BMS/117/117_bms_VNSD-0_20250917111019d3c315055.bin) | [#53](../../issues/53) | Die Beispielversion 117 wird veröffentlicht, um den Ruhezustand und die Upgrade-Logik zu optimieren. |

#### Control

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v151 | 384 KB | 2026-09-29 | [📁 151_control_VNSD-0_ems_app_0151_0929_094333.bin](firmwares/VNSD-0/Control/151/151_control_VNSD-0_ems_app_0151_0929_094333.bin) | [#46](../../issues/46) | 1. Optimieren Sie die Modbus-TCP-Stabilität<br>2. Das Problem, dass DOD aufgrund eines abnormalen Status vor der Optimierung nicht entlassen werden kann<br>3. Fügen Sie die Überprüfung des Ymodel-Upgrade-Typs hinzu<br>4. Optimieren Sie die Überprüfung des KI-Modus und fragen Sie die aktuelle KI-Strategie des Geräts ab<br>5. Der URL-Fehler des Vorabversionsservers wurde behoben, der zu einem Fehler beim Hochladen der Daten führte.<br>6. Optimieren Sie die Stabilität von HTTP-Upload-Daten<br>7. Optimieren Sie die CT-Kommunikationsfrequenz auf 1,1 S |
| v150 | 380 KB | 2026-08-13 | [📁 150_control_VNSD-0_app_0150_0805_115146.bin](firmwares/VNSD-0/Control/150/150_control_VNSD-0_app_0150_0805_115146.bin) | [#28](../../issues/28) | 1. Fehlerhaftes Senden der Local API im Ethernet-Modus behoben<br>2. Fehlgeschlagene HTTP-Updates im Ethernet-Modus behoben<br>3. Peak-Shaving-Funktion ergänzt<br>4. Datenverlust durch zu lange HTTP-Datensätze behoben<br>5. Anbindung des Stromzählers auf CT_TYPE-Verbindung umgestellt |
| v149.2 (Beta) | 376 KB | 2026-08-12 | [📁 1492_control_VNSD-0_app_1492_0702_142136.bin](firmwares/VNSD-0/Control/1492/1492_control_VNSD-0_app_1492_0702_142136.bin) | [#17](../../issues/17) | Fehlerhafte Datenanzeige durch ausbleibende HTTP-Uploads behoben |
| v149 | 376 KB | 2026-08-12 | [📁 149_control_VNSD-0_app_0149_0521_094621.bin](firmwares/VNSD-0/Control/149/149_control_VNSD-0_app_0149_0521_094621.bin) | [#4](../../issues/4) | 1. Weitere OpenAPI-Funktionen ergänzt; behoben: ES-Schnittstelle lieferte PV-Daten als 0, und nach manuellem Umschalten wurde fälschlich UPS angezeigt<br>2. Reparaturmechanismus bei I²C-Deadlock ergänzt, behebt Lesefehler am EEPROM<br>3. Unterstützung für französische Stromzähler ergänzt<br>4. HTTP-Datenupload um IP-Adresse und kumulierte Lade-/Entlademenge der Batterie erweitert (nur VE3)<br>5. Überschusseinspeisung ins Netz optimiert<br>6. Fehlerhafte Übertragung der DOD-Konfiguration behoben<br>7. HTTP-Upload-Intervall auf 5 Minuten geändert; fehlerhafte Zellspannungswerte beim VA behoben<br>8. Konfiguration der maximalen Leistung wird unterstützt<br>9. Venus D unterstützt eine maximale Leistung von 2500 W |
| v147 | 364 KB | 2026-08-12 | [📁 147_control_VNSD-0_202601281721320b2053125.bin](firmwares/VNSD-0/Control/147/147_control_VNSD-0_202601281721320b2053125.bin) | [#16](../../issues/16) | *Aufbauend auf dem bisherigen v147:*<br>1. Anbindung deutscher Stromzähler optimiert<br>2. Konfiguration des Drittanbieter-Servers im Ethernet-Betrieb optimiert<br>3. Gelegentlich ausbleibende HTTP-Datenübertragungen behoben |

#### FC41D

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v202512040647 | 666.92 KB | 2026-08-21 | [📁 202512040647_fc41d_VNSD-0_202512271054507d95a7957.rbl](firmwares/VNSD-0/FC41D/202512040647/202512040647_fc41d_VNSD-0_202512271054507d95a7957.rbl) | [#31](../../issues/31) |  |
| v202409090159 | 663.77 KB | 2026-08-21 | [📁 202409090159_fc41d_VNSD-0_HM_HIE_FC41D_remote_ota.rbl](firmwares/VNSD-0/FC41D/202409090159/202409090159_fc41d_VNSD-0_HM_HIE_FC41D_remote_ota.rbl) | - | Installierte 2024er-Basisversion des FC41D-Kommunikationsmoduls, ausgeliefert über die statische hamedata-URL. |

#### MPPT

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v104 | 96 KB | 2026-11-05 | [📁 104_mppt_VNSD-0_20251010134652a65a88005.bin](firmwares/VNSD-0/MPPT/104/104_mppt_VNSD-0_20251010134652a65a88005.bin) | [#61](../../issues/61) | Neueste Version 104 |
| v102.5 (Beta) | 95 KB | 2026-11-23 | [📁 1025_mppt_VNSD-0_20251011093355e11fe4918.bin](firmwares/VNSD-0/MPPT/1025/1025_mppt_VNSD-0_20251011093355e11fe4918.bin) | [#73](../../issues/73) | Logik zum aktiven Entsperren von BMS hinzugefügt und die abnormale Anzahl von Frames behoben. |

#### Micro

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v116 | 113 KB | 2026-08-12 | [📁 116_micro_VNSD-0_vd_inv_app_0116_0702_ota_163439.bin](firmwares/VNSD-0/Micro/116/116_micro_VNSD-0_vd_inv_app_0116_0702_ota_163439.bin) | [#18](../../issues/18) | VD 2500w |
| v115 | 113 KB | 2026-08-12 | [📁 115_micro_VNSD-0_202601230921310c0e30687.bin](firmwares/VNSD-0/Micro/115/115_micro_VNSD-0_202601230921310c0e30687.bin) | [#21](../../issues/21) | Angepasst an Control-Firmware 147 |

### VNSE3-0 — Marstek Venus E 3.0

#### BMS

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v115 | 82 KB | 2026-08-12 | [📁 115_bms_VNSE3-0_Ac3.0BmsAPP_V115_ota_110451.bin](firmwares/VNSE3-0/BMS/115/115_bms_VNSE3-0_Ac3.0BmsAPP_V115_ota_110451.bin) | [#26](../../issues/26) | 1. Prüfbedingung beim Start optimiert, wenn der SOC 100 % oder 0 % beträgt<br>2. Tiefentladungs-Rettung gemeinsam mit dem Wechselrichter<br>3. Fehler behoben, durch den nach einer Vollladung weder geladen noch entladen werden konnte |
| v113 | 95 KB | 2026-08-12 | [📁 113_bms_VNSE3-0_Ac3.0BmsAPP_V113_ota_175955.bin](firmwares/VNSE3-0/BMS/113/113_bms_VNSE3-0_Ac3.0BmsAPP_V113_ota_175955.bin) | [#13](../../issues/13) | 1. Amperestunden-Zählung läuft jetzt im Timer-Interrupt anhand des Wechselrichterstroms<br>2. Berechnung der Schlafzeit ergänzt |
| v112 | 93 KB | 2026-07-07 | [📁 112_bms_VNSE3-0_20260121113157833696278.bin](firmwares/VNSE3-0/BMS/112/112_bms_VNSE3-0_20260121113157833696278.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | *Erfordert VNS-Firmware 117 und EMS-Firmware 147.*<br>1. Lade- und Entlade-MOSFETs werden extern angesteuert |
| v110 | 89 KB | 2025-12-22 | [📁 110_bms_VNSE3-0_202512031001144fcbf8852.bin](firmwares/VNSE3-0/BMS/110/110_bms_VNSE3-0_202512031001144fcbf8852.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | Erneute Auslieferung der Firmware 109 |
| v106 | 90 KB | 2025-10-27 | [📁 106_bms_VNSE3-0_2025081814112994acd7498.bin](firmwares/VNSE3-0/BMS/106/106_bms_VNSE3-0_2025081814112994acd7498.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | SOC-Sprünge beim BMS mit CORNEX-Zellen behoben |

#### Control

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v401 | 374 KB | 2026-11-24 | [📁 401_control_VNSE3-0_ems_app_0401_1109_175500.bin](firmwares/VNSE3-0/Control/401/401_control_VNSE3-0_ems_app_0401_1109_175500.bin) | [#76](../../issues/76) | Blockieren Sie alle Reset-Vorgänge, die durch Netzwerkprobleme verursacht werden könnten, exklusiv für die Ukraine |
| v151.1 (Beta) | 370 KB | 2026-10-30 | [📁 1511_control_VNSE3-0_ems_app_0151_0928_094421.bin](firmwares/VNSE3-0/Control/1511/1511_control_VNSE3-0_ems_app_0151_0928_094421.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | 1. Optimieren Sie die Modbus-TCP-Stabilität<br>2. Das Problem, dass DOD aufgrund eines abnormalen Status vor der Optimierung nicht entlassen werden kann<br>3. Fügen Sie die Überprüfung des Ymodel-Upgrade-Typs hinzu<br>4. Optimieren Sie die Überprüfung des KI-Modus und fragen Sie die aktuelle KI-Strategie des Geräts ab<br>5. Der URL-Fehler des Vorabversionsservers wurde behoben, der zu einem Fehler beim Hochladen der Daten führte.<br>6. Optimieren Sie die Stabilität von HTTP-Upload-Daten<br>7. Optimieren Sie die CT-Kommunikationsfrequenz auf 1,1 S |
| v151 | 370 KB | 2026-09-29 | [📁 151_control_VNSE3-0_ems_app_0151_0928_094421.bin](firmwares/VNSE3-0/Control/151/151_control_VNSE3-0_ems_app_0151_0928_094421.bin) | [#47](../../issues/47) | 1. Optimieren Sie die Modbus-TCP-Stabilität<br>2. Das Problem, dass DOD aufgrund eines abnormalen Status vor der Optimierung nicht entlassen werden kann<br>3. Fügen Sie die Überprüfung des Ymodel-Upgrade-Typs hinzu<br>4. Optimieren Sie die Überprüfung des KI-Modus und fragen Sie die aktuelle KI-Strategie des Geräts ab<br>5. Der URL-Fehler des Vorabversionsservers wurde behoben, der zu einem Fehler beim Hochladen der Daten führte.<br>6. Optimieren Sie die Stabilität von HTTP-Upload-Daten<br>7. Optimieren Sie die CT-Kommunikationsfrequenz auf 1,1 S |
| v150 | 366 KB | 2026-08-12 | [📁 150_control_VNSE3-0_app_0150_0804_151249.bin](firmwares/VNSE3-0/Control/150/150_control_VNSE3-0_app_0150_0804_151249.bin) | [#27](../../issues/27) | 1. Fehlerhaftes Senden der Local API im Ethernet-Modus behoben<br>2. Fehlgeschlagene HTTP-Updates im Ethernet-Modus behoben<br>3. Peak-Shaving-Funktion ergänzt<br>4. Datenverlust durch zu lange HTTP-Datensätze behoben<br>5. Anbindung des Stromzählers auf CT_TYPE-Verbindung umgestellt |
| v149 | 362 KB | 2026-08-12 | [📁 149_control_VNSE3-0_app_0149_0528_3_101940.bin](firmwares/VNSE3-0/Control/149/149_control_VNSE3-0_app_0149_0528_3_101940.bin) | [#12](../../issues/12) | 1. Weitere OpenAPI-Funktionen ergänzt; behoben: ES-Schnittstelle lieferte PV-Daten als 0, und nach manuellem Umschalten wurde fälschlich UPS angezeigt<br>2. Reparaturmechanismus bei I²C-Deadlock ergänzt, behebt Lesefehler am EEPROM<br>3. Unterstützung für französische Stromzähler ergänzt<br>4. HTTP-Datenupload um IP-Adresse und kumulierte Lade-/Entlademenge der Batterie erweitert (nur VE3)<br>5. Überschusseinspeisung ins Netz optimiert<br>6. Fehlerhafte Übertragung der DOD-Konfiguration behoben<br>7. HTTP-Upload-Intervall auf 5 Minuten geändert; fehlerhafte Zellspannungswerte beim VA behoben<br>8. Konfiguration der maximalen Leistung wird unterstützt |
| v148 | 358 KB | 2026-08-12 | [📁 148_control_VNSE3-0_app_0148_0331_093751.bin](firmwares/VNSE3-0/Control/148/148_control_VNSE3-0_app_0148_0331_093751.bin) | [#20](../../issues/20) | 1. Datensicherung ergänzt<br>2. Erkennung von Zählerabrissen und Phasenerkennung verbessert<br>3. Falsch angezeigtes MQTT-Verbindungsflag im Ethernet-Modus behoben<br>4. Verbindungsstabilität nach MQTT-Netzabriss und Reset verbessert<br>5. Behoben: nach erneutem Setzen der DOD war kein Entladen mehr möglich<br>6. Anbindung an Drittanbieter-Server verbessert, Timeout-Rücksetzung entfällt |
| v147.6 (Beta) | 356 KB | 2026-03-13 | [📁 1476_control_VNSE3-0_app_1476_0312_182736.bin](firmwares/VNSE3-0/Control/1476/1476_control_VNSE3-0_app_1476_0312_182736.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | Stabilität der MQTT-Verbindung verbessert |
| v147 | 352 KB | 2026-08-30 | [📁 147_control_VNSE3-0_202601281724177c3442083.bin](firmwares/VNSE3-0/Control/147/147_control_VNSE3-0_202601281724177c3442083.bin) | [#37](../../issues/37) | *Aufbauend auf dem bisherigen v147:*<br>1. Anbindung deutscher Stromzähler optimiert<br>2. Konfiguration des Drittanbieter-Servers im Ethernet-Betrieb optimiert<br>3. Gelegentlich ausbleibende HTTP-Datenübertragungen behoben |
| v144 | 346 KB | 2025-11-26 | [📁 144_control_VNSE3-0_20251118161530cc2d80857.bin](firmwares/VNSE3-0/Control/144/144_control_VNSE3-0_20251118161530cc2d80857.bin) | [↗ ref](https://github.com/rweijnen/marstek-firmware-archive) | *Neue Funktionen:*<br>1. Leistungs-Sollwert für die Rückspeisesperre: Die Leistung am Netzanschlusspunkt lässt sich frei vorgeben, das Gerät bezieht oder speist konstant mit diesem Wert<br>2. Unterstützung für vier weitere Stromzähler — Niederlande: SMR-P1, Deutschland: SMR-IR, Frankreich: SMR-TIC, neue CT002-Version: TPM2-100CT<br>3. Einstellbare Entladetiefe (DOD): Der nutzbare SOC-Bereich lässt sich auf [(12–70 %) – 100 %] festlegen. In kalten Regionen empfiehlt sich ein höherer unterer Wert, das verlängert die Lebensdauer der Batterie<br>4. Bluetooth des Geräts lässt sich über Server oder App abschalten<br>5. Verbindung zu einem Drittanbieter-Server über XID/VID, einstellbar in der App |

#### FC41D

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v202512040647 | 666.92 KB | 2026-09-23 | [📁 202512040647_fc41d_VNSE3-0_202512271054507d95a7957.rbl](firmwares/VNSE3-0/FC41D/202512040647/202512040647_fc41d_VNSE3-0_202512271054507d95a7957.rbl) | [#43](../../issues/43) |  |
| v202506241541 | 662.16 KB | 2026-11-05 | [📁 202506241541_fc41d_VNSE3-0_2025062416402018cf71689.rbl](firmwares/VNSE3-0/FC41D/202506241541/202506241541_fc41d_VNSE3-0_2025062416402018cf71689.rbl) | [#62](../../issues/62) |  |

#### Micro

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v121.0 (Beta) | 117 KB | 2026-11-13 | [📁 1210_micro_VNSE3-0_inv_app_1210_1110_ota_155120.bin](firmwares/VNSE3-0/Micro/1210/1210_micro_VNSE3-0_inv_app_1210_1110_ota_155120.bin) | - | Optimieren Sie das Phänomen, dass die Sicherung von Zeit zu Zeit getrennt wird |
| v119 | 117 KB | 2026-08-12 | [📁 119_micro_VNSE3-0_inv_app_0119_0326_ota_152726.bin](firmwares/VNSE3-0/Micro/119/119_micro_VNSE3-0_inv_app_0119_0326_ota_152726.bin) | [#14](../../issues/14) | Behoben: unterhalb von 6 % SOC wurde die Zwangsladung nicht gestartet |
| v117 | 117 KB | 2026-12-16 | [📁 117_micro_VNSE3-0_202601211146163207f0416.bin](firmwares/VNSE3-0/Micro/117/117_micro_VNSE3-0_202601211146163207f0416.bin) | [#84](../../issues/84) | 1. Neuer netzunabhängiger Anschluss kann bis zum niedrigsten SoC = 8 % entladen werden<br>2. Neuer netzunabhängiger 16 A-1s-Schutz<br>3. Hinzufügen der Statistik zur Entlademenge des netzunabhängigen Anschlusses |
| v116 | 115 KB | 2026-09-24 | [📁 116_micro_VNSE3-0_20251128103443b389c9748.bin](firmwares/VNSE3-0/Micro/116/116_micro_VNSE3-0_20251128103443b389c9748.bin) | [#45](../../issues/45) | Optimieren Sie das Problem, dass der Akku nach längerem Stehenlassen des Geräts stark entladen ist, was dazu führt, dass der Ladevorgang nicht erzwungen werden kann. |

### VNSEMINI-0 — Marstek Venus E Mini

#### Control

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v309 | 182.21 KB | 2026-11-19 | [📁 309_control_VNSEMINI-0_PMU_V135_186556_42_FF_152925.bin](firmwares/VNSEMINI-0/Control/309/309_control_VNSEMINI-0_PMU_V135_186556_42_FF_152925.bin) | [#70](../../issues/70) | 1. Optimieren Sie die Zuverlässigkeit der lokalen API im LAN<br>2. Nullpunktstromkalibrierung optimieren (verwendet mit DC-Version V269 oder V513)<br>3. Fügen Sie die Stromzähler EcoTracker P1 und HomeWizard p1 hinzu<br>4. Fügen Sie eine starke Ladelogik hinzu (wenn das Stromnetz online ist, liegt der SOC unter 5 % und es wird in jedem Modus auf 10 % geladen).<br>5. Fügen Sie eine Schaltfläche hinzu, um die Werkseinstellungen wiederherzustellen, indem Sie sie zehn Sekunden lang gedrückt halten. |
| v301 | 178.25 KB | 2026-12-03 | [📁 301_control_VNSEMINI-0_PMU_V12D_182500_35_FF_093314.bin](firmwares/VNSEMINI-0/Control/301/301_control_VNSEMINI-0_PMU_V12D_182500_35_FF_093314.bin) | [#79](../../issues/79) | Optimieren Sie die PMU-Software, um sie an neu veröffentlichte App-Interaktionsfehler anzupassen |

#### DCDC

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v269 | 49.11 KB | 2026-12-07 | [📁 269_dcdc_VNSEMINI-0_DCDC_V10D_50260_E4_FF_153951.bin](firmwares/VNSEMINI-0/DCDC/269/269_dcdc_VNSEMINI-0_DCDC_V10D_50260_E4_FF_153951.bin) | - | 1. Optimize the reliability of the Local API for use within the local network.<br>2. Optimize zero-point current calibration (use with DC version V269 or V513).<br>3. Add EcoTracker P1 and HomeWizard P1 electricity meters.<br>4. Add strong charging logic (when the |

#### Micro

| Version | Größe | Hinzugefügt | Download | Issue | Änderungen |
|---------|-------|-------------|----------|-------|------------|
| v276 | 97.26 KB | 2026-12-07 | [📁 276_micro_VNSEMINI-0_INV_V114_99560_E7_FFF_105225.bin](firmwares/VNSEMINI-0/Micro/276/276_micro_VNSEMINI-0_INV_V114_99560_E7_FFF_105225.bin) | - | 1. Optimize the reliability of the Local API for use within the local network.<br>2. Optimize zero-point current calibration (use with DC version V269 or V513).<br>3. Add EcoTracker P1 and HomeWizard P1 electricity meters.<br>4. Add strong charging logic (when the |
| v270 | 98.57 KB | 2026-10-29 | [📁 270_micro_VNSEMINI-0_INV_V10E_100904_AA_FF_111659.bin](firmwares/VNSEMINI-0/Micro/270/270_micro_VNSEMINI-0_INV_V10E_100904_AA_FF_111659.bin) | [#55](../../issues/55) | 1. Netzgebundene Ladeleistungsbegrenzung 800W/1500W hinzufügen (verfügbar nach App-Anpassung)<br>2. Optimieren Sie die Temperaturregelung, um die Leistung des Wärmemanagements zu verbessern |

---

**Firmware-Dateien gesamt:** 90
**Zuletzt aktualisiert:** 2026-12-25 16:55:15 UTC

## Mitmachen

Fehlt eine Version? Zieh sie mit dem [Firmware-Checker](#-firmware-checker-tool) und reiche
sie über das [Issue-Template](../../issues/new?template=firmware-submission.md)
ein — der Rest läuft automatisch. Jede Einsendung wird gegen die von Marstek
gemeldete Größe und CRC-16/MODBUS-Prüfsumme verifiziert, bevor sie im Archiv
landet.

## Changelogs

- Gesamt: [CHANGELOG.de.md](CHANGELOG.de.md)
- Pro Gerät: `firmwares/<Gerät>/CHANGELOG.de.md`
- Pro Modul: `firmwares/<Gerät>/<Typ>/CHANGELOG.de.md`

## Archiv-Struktur

- **Standard-Geräte** (VNSD-0, VNSE3-0, VNSA-0, HMG-50): `firmwares/<Gerät>/<Typ>/<Version>/`
- **Flat-Geräte** (HME-3, HME-4, HMJ-2): `firmwares/<Gerät>/<Version>/`
- **Kommunikationsmodul** (FC41D, WLAN-Modul): als Firmware-Typ unter dem Gerät, z. B. `firmwares/VNSD-0/FC41D/<Version>/` — eine `.rbl`-Datei

Jeder Versionsordner enthält die Firmware-Datei (`.bin` bzw. `.rbl`) und eine `metadata.json`
(Download-URL, SHA-256, Dateigröße, Release Notes inkl. Übersetzung, Issue-Referenz).
