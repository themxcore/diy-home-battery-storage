# Wallbox-Vergleich & Empfehlungen

## Wallbox Quasar - Warum NICHT?

### Was ist die Quasar?
- **V2H/V2G fähige Wallbox** von Wallbox (Firma)
- CHAdeMO Anschluss
- 7,4 kW bidirektional
- **Preis: 3.500-4.500€** 💸

### ❌ Warum nicht empfohlen für deinen Use-Case:

**1. Viel zu teuer für deine Anforderungen**
- Du brauchst V2H **NICHT** (haben wir ja analysiert)
- Quasar kostet 10x mehr als einfache Wallbox
- ROI: nie

**2. Technische Probleme**
- V2H funktioniert NUR mit CHAdeMO (Nissan Leaf ✅)
- Aber: Software oft buggy
- Keine Insel-Fähigkeit ohne zusätzlichen Hybrid-WR

**3. Markt-Situation**
- Wallbox (Firma) hatte finanzielle Probleme
- Support unsicher
- Verfügbarkeit schlecht

**4. Du brauchst sie einfach nicht**
- Stationärer Speicher ist günstiger & besser
- V2H erst sinnvoll wenn Technik ausgereift & günstiger

---

## Empfohlene Wallboxen für deinen Use-Case

### Anforderungen:
- ✅ Nissan Leaf laden (Type 2 Stecker)
- ✅ 11 kW (für schnelles Laden)
- ✅ PV-Überschuss-Laden (optional)
- ✅ Robust & günstig

---

## Option 1: go-eCharger HOME+ (⭐ EMPFEHLUNG!)

**Preis:** ~550-650€

### Technische Daten:
- **Leistung:** 11 kW (3-phasig, 16A)
- **Anschluss:** Type 2 Buchse
- **Features:**
  - App-Steuerung (iOS/Android)
  - PV-Überschuss-Laden (API)
  - RFID-Zugang
  - Lastmanagement
  - WLAN/LAN
  - MID-Zähler (für Abrechnungen)

### Pro:
- ✅ Sehr gutes Preis-/Leistungsverhältnis
- ✅ Österreichische Qualität
- ✅ Hervorragender Support
- ✅ API für Home Assistant/ioBroker Integration
- ✅ PV-Überschuss automatisch nutzen
- ✅ Firmware-Updates
- ✅ Sehr kompakt (21 × 28 cm)

### Contra:
- ⚠️ Nur für Indoor/geschützt (IP54)

### Integration mit PV:
```yaml
# Home Assistant Beispiel
- Wenn PV-Überschuss > 2 kW
- Dann: go-eCharger auf Minimum (6A)
- Wenn PV-Überschuss > 4 kW
- Dann: go-eCharger auf 11 kW
```

**Bezugsquellen:**
- go-e.com (~600€)
- Amazon.de (~650€)

---

## Option 2: Juice Booster 2 (⭐⭐ Flexibel!)

**Preis:** ~750-900€

### Technische Daten:
- **Leistung:** 11 kW (3-phasig, 16A) bzw. 22 kW (32A Adapter)
- **Anschluss:** Type 2 Stecker (mobil!)
- **Features:**
  - Mobil (mit Tasche)
  - Verschiedene Adapter (Schuko, CEE, etc.)
  - App-Steuerung
  - Temperatur-Überwachung
  - Fehlerstromerkennung (DC + AC)

### Pro:
- ✅ **Extrem flexibel** (mitnehmen, überall laden)
- ✅ Wetterfest (IP67)
- ✅ Verschiedene Stecker (Schuko, CEE, Camping, etc.)
- ✅ Schweizer Qualität
- ✅ Für Urlaubsreisen ideal

### Contra:
- ❌ Teurer
- ⚠️ Keine fest verbaute Wallbox (muss verstaut werden)
- ⚠️ Kein PV-Überschuss-Laden integriert

### Wann sinnvoll?
- Du willst das Auto auch auf Reisen laden
- Du hast mehrere Standorte (Haus + Wohnung)
- Du willst Flexibilität

**Bezugsquellen:**
- juice-technology.com (~800€)
- Amazon.de (~850€)

---

## Option 3: ABL eMH1 (Budget, robust)

**Preis:** ~350-450€

### Technische Daten:
- **Leistung:** 11 kW (3-phasig, 16A)
- **Anschluss:** Type 2 Buchse
- **Features:**
  - Sehr robust (IP54)
  - FI Typ A + DC-Fehlerstromerkennung
  - Keine App (simpel!)
  - Deutsche Produktion

### Pro:
- ✅ **Sehr günstig**
- ✅ Extrem robust & zuverlässig
- ✅ Keine Schnickschnack (plug & play)
- ✅ Made in Germany

### Contra:
- ❌ Keine App
- ❌ Kein PV-Überschuss-Laden
- ❌ Kein Lastmanagement

### Wann sinnvoll?
- Du willst es einfach & günstig
- Keine Smart-Features nötig
- "Es soll einfach nur laden"

**Bezugsquellen:**
- abl.de (~400€)
- Elektro-Großhandel (~350€)

---

## Option 4: China-Wallbox (Ultra-Budget)

**Preis:** ~200-300€

### Beispiel: "Generic 11kW Wallbox" von AliExpress/Amazon

### Pro:
- ✅ Sehr günstig
- ⚠️ Funktioniert (meistens)

### Contra:
- ❌ Keine Zertifizierung (oft)
- ❌ Support = 0
- ❌ Qualität fragwürdig
- ❌ Elektriker will das oft nicht installieren

### Wann sinnvoll?
- Nur wenn extrem knapp bei Kasse
- Risikobereitschaft vorhanden
- **NICHT EMPFOHLEN!**

---

## Vergleichstabelle

| Modell | Preis | Leistung | Smart | PV | Mobil | Empfehlung |
|--------|-------|----------|-------|----|----|------------|
| **go-eCharger HOME+** | 600€ | 11 kW | ✅ | ✅ | ❌ | ⭐⭐⭐ BESTE WAHL |
| **Juice Booster 2** | 800€ | 11 kW | ✅ | ⚠️ | ✅ | ⭐⭐ Wenn Flexibilität wichtig |
| **ABL eMH1** | 400€ | 11 kW | ❌ | ❌ | ❌ | ⭐ Budget & Simpel |
| **China-Wallbox** | 250€ | 11 kW | ❌ | ❌ | ❌ | ❌ Nicht empfohlen |
| **Wallbox Quasar** | 4.000€ | 7,4 kW | ✅ | ✅ | ❌ | ❌ Viel zu teuer! |

---

## Meine Empfehlung für dich: go-eCharger HOME+

### Warum?

**1. Perfekt für PV-Integration:**
```
Szenario Sommer-Tag:
08:00 - Auto kommt von Arbeit (leer)
09:00 - PV startet (5 kW)
10:00 - Hausspeicher voll → go-e startet Laden
10:00-14:00 - Auto lädt mit PV-Überschuss (kostenlos!)
14:00 - Auto voll (40 kWh)
```

**2. Smart Home Integration:**
- Home Assistant / ioBroker / FHEM
- Automatisierung möglich
- Logs & Statistiken

**3. Zukunftssicher:**
- Firmware-Updates
- API für zukünftige Features
- Dynamisches Lastmanagement (falls später 2. Auto)

**4. Preis/Leistung:**
- 600€ vs. 4.000€ Quasar
- **Du sparst 3.400€!**
- Für das Geld kannst du fast einen Second-Life Speicher kaufen

---

## Installation

### Voraussetzungen:
- **Stromanschluss:** 3-phasig, 16A (11 kW)
- **Absicherung:** 3× B16 Automat + FI Typ A
- **Kabel:** 5× 2,5mm² (falls Länge < 20m)
- **Standort:** Garage/Carport, geschützt

### Kosten Installation:
| Position | Kosten |
|----------|--------|
| Wallbox (go-eCharger) | 600€ |
| Elektriker (2-4h) | 200-400€ |
| Material (Kabel, FI, Automat) | 100-200€ |
| Falls Zuleitung > 20m | +200-500€ |
| **TOTAL** | **900-1.700€** |

### Förderung?
- Aktuell (2025): KfW-Förderung ausgelaufen ❌
- Regional: Manche Bundesländer/Gemeinden fördern noch
- Prüfe: https://www.energiefoerderung.info

---

## Integration ins Gesamtsystem

### Phase 1: Simpel (Start)
```
[PV 13kWp] → [Hausverbrauch]
                    |
            [go-eCharger] → [Nissan Leaf]
```

**Steuerung:**
- Manuell in App: "Lade mit 11 kW"
- Oder: Timer (z.B. 10-14 Uhr)

---

### Phase 2: Smart (mit Hausspeicher)
```
[PV 13kWp] → [Victron MultiPlus] ← [Cerbo GX / Venus GX]
                    |                        |
                    v                        v
        [Hausspeicher 15kWh]         [go-eCharger]
                    |                        |
                    v                        v
            [Hausverbrauch]          [Nissan Leaf]
```

**Steuerung via Home Assistant:**
```yaml
automation:
  - alias: "PV-Überschuss ins Auto"
    trigger:
      - platform: numeric_state
        entity_id: sensor.pv_ueberschuss
        above: 2000  # 2 kW
    action:
      - service: switch.turn_on
        entity_id: switch.go_echarger
```

---

### Phase 3: Maximum (mit V2H, optional)
```
[PV 13kWp] → [Victron] ← [Hausspeicher] ← [V2H CHAdeMO]
                 |                               ↕
                 v                         [Nissan Leaf]
         [Hausverbrauch]
```

**Aber:** Erst in 3-5 Jahren, wenn:
- V2H-Wandler günstiger (<3.000€)
- Technik ausgereift
- Wirklich Bedarf

---

## FAQ

### Kann ich mit go-eCharger V2H machen?
❌ Nein. go-eCharger ist **unidirektional** (nur laden, nicht entladen).

### Brauche ich 22 kW?
❌ Nein. Nissan Leaf lädt max. 6,6 kW (AC).
- 11 kW Wallbox reicht völlig
- 22 kW kostet mehr, bringt nichts

### Schuko-Steckdose reicht doch?
⚠️ Technisch ja (2,3 kW), aber:
- Viel zu langsam (40 kWh = 17 Stunden!)
- Steckdose nicht für Dauerlast ausgelegt
- Brandgefahr
- **Nicht empfohlen!**

### CEE 16A (Camping-Stecker)?
✅ Geht (3,7 kW, 1-phasig)
- 40 kWh = ~11 Stunden
- Okay als Übergangslösung
- Mit Juice Booster 2 nutzbar

---

## Zusammenfassung & Empfehlung

### 🎯 Kauf: go-eCharger HOME+ für ~600€

**Warum nicht Quasar?**
- ❌ 4.000€ vs. 600€ = **3.400€ zu teuer!**
- ❌ V2H brauchst du nicht (stationärer Speicher besser)
- ❌ Nur 7,4 kW (go-e hat 11 kW)
- ❌ Schlechterer Support

**Mit den gesparten 3.400€ kannst du:**
- ✅ Fast kompletten Hausspeicher finanzieren!
- ✅ Oder: 10 Jahre kostenloses Laden 😄

---

## Nächste Schritte

### Sofort:
- [ ] go-eCharger HOME+ bestellen (go-e.com oder Amazon)
- [ ] Elektriker kontaktieren für Installation
- [ ] Standort für Wallbox festlegen

### In 1 Woche:
- [ ] Installation vereinbaren
- [ ] go-e App einrichten
- [ ] Erste Ladung testen 🎉

### Optional (später):
- [ ] Home Assistant Integration
- [ ] PV-Überschuss-Automatisierung

**Soll ich dir helfen, einen Elektriker-Kostenvoranschlag zu formulieren oder die Home Assistant Integration vorzubereiten?**
