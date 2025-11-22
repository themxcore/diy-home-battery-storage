# Phase 2: Beschaffung

## Bezugsquellen EV-Batterien

### Online-Plattformen
- eBay Kleinanzeigen / Marktplatz
- Mobile.de / Autoscout (Unfallfahrzeuge)
- Spezialisierte Händler:
  - [EV-Power](https://ev-power.eu/)
  - [batt-tec](https://www.batt-tec.com/)
  - Weitere recherchieren

### Empfohlene Batterie-Typen

| Modell | Kapazität | Spannung | Chemie | Verfügbarkeit | Notizen |
|--------|-----------|----------|--------|---------------|---------|
| Nissan Leaf | 24-62 kWh | ~360V | NMC | ⭐⭐⭐ | Gut dokumentiert |
| BMW i3 | 22-42 kWh | ~350V | NMC | ⭐⭐⭐ | Kompakt |
| Tesla Module | variabel | ~24V/Modul | NCA | ⭐⭐ | Teurer |
| Renault Zoe | 22-52 kWh | ~400V | NMC | ⭐⭐ | Ggf. schwer zu beschaffen |

### Worauf achten?
- [ ] SoH (State of Health) > 80%
- [ ] Keine Unfallschäden am Pack
- [ ] BMS-Daten verfügbar?
- [ ] Transport & Handling geplant
- [ ] Preis: < 100€/kWh anstreben

## Elektronik & Steuerung

### ESP32 & CAN-Interface
- **ESP32 DevKit**: Amazon, AliExpress (~8-12€)
- **CAN Transceiver MCP2515**: AliExpress (~5€)
- **Alternative**: SN65HVD230 (~3€)

### Empfohlene Shops
- [Berrybase.de](https://www.berrybase.de/)
- [Reichelt.de](https://www.reichelt.de/)
- [Mouser.de](https://www.mouser.de/)

## Wechselrichter

### Kompatible Modelle (laut Battery-Emulator Wiki)

#### Victron
- MultiPlus-II
- Quattro
- → CAN-Bus Protokoll gut unterstützt

#### SMA
- Sunny Island
- Sunny Boy Storage

#### Weitere
- Fronius Symo/Primo Hybrid
- Goodwe
- SolarEdge (eingeschränkt)

**Budget:** 1.500 - 4.000€ (je nach Leistung)

### Gebraucht?
- [ ] eBay Kleinanzeigen durchsuchen
- [ ] Solar-Foren (z.B. photovoltaikforum.com)
- [ ] B-Ware Anbieter

## Sicherheitskomponenten

| Artikel | Shop | Kosten |
|---------|------|--------|
| Rauchmelder (vernetzt) | Baumarkt | ~40€ |
| Thermomelder | Elektro-Fachhandel | ~30€ |
| Feuerlöscher Klasse D | Brandschutz-Händler | ~100€ |
| Not-Aus Schalter 400V | Reichelt, Conrad | ~30€ |
| Hauptschütz/Relais | | ~50-150€ |

## Verkabelung & Installation

- Hochstromkabel: 10mm², 16mm² (je nach Auslegung)
- MC4-Stecker (falls PV vorhanden)
- Kabelkanäle
- Sicherungen (NH-Sicherungen für Hauptstromkreis)

---

## Checkliste vor Bestellung

- [ ] Gesamtkosten im Budget?
- [ ] Kompatibilität aller Komponenten geprüft?
- [ ] Lieferzeiten berücksichtigt?
- [ ] Rückgaberecht bei Elektronik?

---

**Vorherige Phase:** ← [01-Planung](../01-planung/)  
**Nächste Phase:** → [03-Hardware](../03-hardware/)
