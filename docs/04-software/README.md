# Phase 4: Software & Konfiguration

## Battery-Emulator Installation

### Voraussetzungen
- ESP32 DevKit
- USB-Kabel
- Computer mit:
  - Arduino IDE ODER
  - PlatformIO (empfohlen)

### Schritt 1: Repository klonen

```bash
git clone https://github.com/dalathegreat/Battery-Emulator.git
cd Battery-Emulator
```

### Schritt 2: PlatformIO Setup

**Installation:**
```bash
# VS Code Extension installieren
# Oder via CLI:
pip install platformio
```

**Projekt öffnen:**
- Battery-Emulator Ordner in VS Code öffnen
- PlatformIO erkennt automatisch `platformio.ini`

### Schritt 3: Konfiguration anpassen

**Wichtigste Dateien:**
- `USER_SETTINGS.h` - Hauptkonfiguration
- `BATTERY_TYPE.h` - Batterie-Typ auswählen

#### USER_SETTINGS.h anpassen

```cpp
// Batterie-Typ wählen
#define BATTERY_TYPE NISSAN_LEAF  // Beispiel

// Wechselrichter-Protokoll
#define INVERTER_TYPE VICTRON_CAN  // Beispiel

// CAN-Bus Pins (falls abweichend)
#define CAN_TX_PIN 5
#define CAN_RX_PIN 4

// Kapazität (in Wh)
#define BATTERY_CAPACITY_WH 24000  // 24kWh

// Weitere Einstellungen...
```

#### Unterstützte Batterietypen prüfen
Siehe: `Battery-Emulator/Software/src/battery/`

Verfügbar z.B.:
- NISSAN_LEAF
- BMW_I3
- TESLA_MODEL_S
- RENAULT_ZOE
- Custom (eigene Implementierung)

### Schritt 4: Kompilieren & Flashen

```bash
# Via PlatformIO CLI
pio run -t upload

# Oder via VS Code:
# "Upload" Button in PlatformIO Toolbar
```

### Schritt 5: Serielle Konsole öffnen

```bash
pio device monitor
# Oder in VS Code: "Serial Monitor" öffnen
```

**Was du sehen solltest:**
- Initialisierung des CAN-Bus
- Batterie-Daten (Spannung, Strom, SoC)
- Kommunikation mit Wechselrichter

## Konfiguration testen

### CAN-Bus Verbindung prüfen
- [ ] CAN-Nachrichten werden gesendet
- [ ] Batterie antwortet
- [ ] Wechselrichter empfängt Daten

### Wichtige Parameter kalibrieren
- [ ] Maximale Ladespannung
- [ ] Maximale Entladespannung
- [ ] Lade-/Entladestrom-Limits
- [ ] SoC-Kalibrierung (0% und 100%)

## Wechselrichter-Konfiguration

### Victron (Beispiel)
- VictronConnect App oder VE.Configure verwenden
- Batterie-Typ auf "CAN-Bus BMS" stellen
- Battery-Emulator wird automatisch erkannt
- Parameter werden vom Emulator übermittelt

### Andere Wechselrichter
Siehe spezifische Anleitung:
- [Battery-Emulator Wiki](https://github.com/dalathegreat/Battery-Emulator/wiki)

## Monitoring & Logging

### Web-Interface (falls unterstützt)
- ESP32 kann Webserver bereitstellen
- Zugriff via `http://[ESP32-IP]`
- Zeigt: SoC, Spannung, Strom, Temperatur

### Externe Logging-Tools
- **Node-RED** für Dashboard
- **Grafana + InfluxDB** für langfristige Datenerfassung
- **Home Assistant** Integration möglich

#### Beispiel: InfluxDB Logging

```cpp
// In USER_SETTINGS.h aktivieren:
#define USE_INFLUXDB
#define INFLUXDB_URL "http://192.168.1.100:8086"
#define INFLUXDB_DB "battery"
```

## Firmware-Updates

### OTA (Over-The-Air) Updates
- Kann in USER_SETTINGS.h aktiviert werden
- Erlaubt Updates über WLAN
- Nützlich nach finaler Montage

### Manuelle Updates
```bash
pio run -t upload
```

## Fehlersuche

### Häufige Probleme

**Problem:** CAN-Bus keine Kommunikation
- Verkabelung prüfen (CAN-H, CAN-L vertauscht?)
- Terminierung (120Ω Widerstände)
- Baudrate korrekt? (meist 500 kbit/s)

**Problem:** Wechselrichter erkennt Batterie nicht
- Protokoll richtig konfiguriert?
- CAN-IDs korrekt?
- Wechselrichter-Firmware aktuell?

**Problem:** SoC-Anzeige ungenau
- Kalibrierung durchführen (Voll-/Entladezyklus)
- Kapazität in Config anpassen

---

## Weiterführende Dokumentation

- [Battery-Emulator GitHub](https://github.com/dalathegreat/Battery-Emulator)
- [Battery-Emulator Wiki](https://github.com/dalathegreat/Battery-Emulator/wiki)
- [Discord Community](https://discord.gg/...) (Link im Repo)

---

**Vorherige Phase:** ← [03-Hardware](../03-hardware/)  
**Nächste Phase:** → [05-Sicherheit](../05-sicherheit/)
