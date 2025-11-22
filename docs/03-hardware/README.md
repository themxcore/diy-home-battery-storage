# Phase 3: Hardware-Aufbau

## ⚠️ Sicherheitshinweise

**LEBENSGEFAHR durch Hochspannung!**

- Niemals am System arbeiten, wenn es unter Spannung steht
- Isolierte Werkzeuge verwenden
- Spannungsfreiheit prüfen
- Zweite Person als Sicherheit dabei haben
- Not-Aus griffbereit

## Systemaufbau-Übersicht

```
[PV-Anlage] (optional)
     |
     v
[Wechselrichter] <--CAN--> [ESP32 Battery-Emulator]
     |                            |
     v                            v
[Hausversorgung]            [EV Battery Pack(s)]
                                 |
                            [BMS + Schütze]
```

## Batterie-Pack Vorbereitung

### Inspektion
- [ ] Visuell auf Beschädigungen prüfen
- [ ] Anschlüsse identifizieren (HV+, HV-, CAN-H, CAN-L, 12V)
- [ ] Isolationswiderstand messen (> 100 kΩ gegen Gehäuse)
- [ ] Spannungen der Module/Zellen messen

### Montage
- [ ] Unterbau vorbereiten (stabil, isoliert)
- [ ] Batterie sicher befestigen
- [ ] Ausreichend Abstand für Kühlung
- [ ] Zugänglichkeit für Wartung

## Verkabelung

### Hochvolt-Strecke (HV)
1. **Batterie → Schütz/Hauptschalter**
   - Kabelquerschnitt nach Stromstärke wählen
   - Beispiel: 100A → 16mm²
   
2. **Hauptschalter → Wechselrichter**
   - Gleicher Querschnitt
   - Zugentlastung
   - Beschriftung!

### CAN-Bus Verkabelung
1. **Batterie-Pack CAN → ESP32**
   - Twisted-Pair Kabel verwenden
   - CAN-H, CAN-L, GND
   - Terminierung beachten (120Ω Widerstände)

2. **ESP32 → Wechselrichter**
   - Je nach Wechselrichter (CAN oder RS485)
   - Siehe Battery-Emulator Doku

### Niedervolt (12V)
- Steuerversorgung für Relais
- ESP32 Versorgung (USB oder DC/DC-Wandler)

## ESP32 Hardware-Setup

### Benötigte Komponenten
- ESP32 DevKit
- CAN Transceiver (MCP2515 oder SN65HVD230)
- Breadboard/Lochraster für Prototyp
- Später: Gehäuse, Netzteil

### Pinout (Beispiel für MCP2515)

| ESP32 Pin | MCP2515 Pin | Funktion |
|-----------|-------------|----------|
| GPIO5     | CS          | Chip Select |
| GPIO18    | SCK         | SPI Clock |
| GPIO19    | MISO        | SPI Data In |
| GPIO23    | MOSI        | SPI Data Out |
| GND       | GND         | Ground |
| 3.3V      | VCC         | Power |

**Dokumentation:** Siehe [Battery-Emulator Hardware Guide](https://github.com/dalathegreat/Battery-Emulator/wiki/Hardware)

## Sicherheitssysteme

### Not-Aus Kette
```
[Not-Aus Schalter] → [Hauptschütz] → [HV-Verbindung]
```

- Not-Aus an zugänglicher Stelle
- Schütz öffnet HV-Kreislauf
- Redundanz überlegen (2 Schütze in Serie)

### Überwachung
- [ ] Rauchmelder installiert
- [ ] Temperatur-Sensoren (optional: DS18B20 an ESP32)
- [ ] Optisch: Warnleuchte bei Fehler

## Gehäuse & Montage

### Anforderungen
- Brandschutz (Metall-Schrank oder F90-Holz)
- Belüftung (Lüfter, falls nötig)
- IP-Schutz je nach Standort
- Zugangskontrolle (abschließbar)

### Empfohlene Aufteilung
- Oberer Bereich: Wechselrichter, Elektronik
- Mittlerer Bereich: Steuerung (ESP32)
- Unterer Bereich: Batterie-Packs

## Schaltplan

_Hier eigenen Schaltplan einfügen oder skizzieren_

→ Siehe auch: `/config/schaltplan.pdf` (später)

---

**Vorherige Phase:** ← [02-Beschaffung](../02-beschaffung/)  
**Nächste Phase:** → [04-Software](../04-software/)
