# E-Auto Integration: Nissan Leaf als Alltags-Fahrzeug

## Use-Case Analyse

**Fahrprofil:**
- Tägliche Strecke: 30 km one-way (60 km Roundtrip)
- Lademöglichkeit: Zuhause (13 kWp PV) + Arbeit
- Wochenende: Kurzstrecke

**Fazit:** ✅ Nissan Leaf ist PERFEKT geeignet!

---

## Modell-Empfehlung

### Option A: Nissan Leaf Gen1 (24 kWh) - Budget ⭐
**Baujahr:** 2011-2017  
**Reichweite:** 130-160 km (real, je nach SoH)  
**Preis:** 8.000-12.000€

**Pro:**
- ✅ Sehr günstig
- ✅ Für 60 km/Tag völlig ausreichend
- ✅ CHAdeMO Standard (falls später V2H)
- ✅ Wenn Batterie schwach → Second-Life für Hausstromspeicher!

**Contra:**
- ❌ Luftgekühlte Batterie (schnellere Alterung)
- ❌ Wenig Reserve im Winter

**Empfehlung:** Nur wenn SoH > 85%

---

### Option B: Nissan Leaf Gen2 (40 kWh) - Komfort ⭐⭐⭐
**Baujahr:** 2018-2022  
**Reichweite:** 220-270 km (real)  
**Preis:** 15.000-22.000€

**Pro:**
- ✅ Deutlich mehr Reserve
- ✅ Besseres BMS
- ✅ Mehr Komfort
- ✅ CHAdeMO
- ✅ Langstreckentauglich

**Contra:**
- ❌ Teurer
- ❌ Immer noch luftgekühlt

**Empfehlung:** ⭐ BESTE WAHL für dich!

---

### Option C: Nissan Leaf e+ (62 kWh) - Overkill
**Baujahr:** 2019+  
**Reichweite:** 350+ km  
**Preis:** 22.000-30.000€

**Pro:**
- ✅ Riesige Reserve
- ✅ Langstrecke easy

**Contra:**
- ❌ Zu teuer
- ❌ Überdimensioniert für deinen Use-Case
- ❌ Du nutzt die Kapazität nie aus

**Empfehlung:** ❌ Nicht sinnvoll für 60 km/Tag

---

## Laden & Kosten

### Szenario 1: Nur zuhause laden (mit PV)

**Verbrauch:**
- 60 km/Tag × 5 Tage = 300 km/Woche
- ~18 kWh/100km = **54 kWh/Woche**

**Mit 13 kWp PV (April-September):**
- Tagsüber PV-Überschuss: **GRATIS**
- Kosten: **0€**

**Winter (Oktober-März):**
- Mix PV + Netz
- ~50% Netzstrom = 27 kWh × 0,35€ = **9,45€/Woche**

**Jahreskosten (Durchschnitt):**
- Sommer (26 Wochen): 0€
- Winter (26 Wochen): 245€
- **TOTAL: ~250€/Jahr**

### Szenario 2: Bei Arbeit laden (kostenlos/günstig)

**Wenn Arbeit-Laden kostenlos:**
- **0€** für tägliches Pendeln
- Nur Wochenende zuhause laden: **~50€/Jahr**

**Wenn Arbeit 0,30€/kWh:**
- 12 kWh/Tag × 220 Tage = 2.640 kWh × 0,30€ = **792€/Jahr**

### Vergleich Verbrenner

**Annahme: 6L/100km, 1,70€/L**
- 60 km/Tag × 220 Tage = 13.200 km/Jahr
- 13.200 km × 6L/100km = 792L
- **792L × 1,70€ = 1.346€/Jahr**

**Ersparnis Leaf:**
- Szenario 1 (PV): **1.096€/Jahr** 🎉
- Szenario 2 (Arbeit kostenlos): **1.296€/Jahr** 🎉🎉

---

## Integration ins Projekt

### Phase 1: Auto als reines Fahrzeug (empfohlen)
```
[PV 13kWp] → [Stationärer Speicher 15-20kWh] → Haus
                        |
                [Wallbox 3,7-11kW] → [Nissan Leaf]
```

**Ladestrategie:**
1. **Morgen:** Auto kommt leer zurück
2. **Tagsüber:** PV → erst Hausspeicher voll → dann Auto laden
3. **Abend:** Hausspeicher versorgt Haus, Auto bleibt in Garage

**Vorteile:**
- ✅ Einfach
- ✅ Günstig (~300€ für Wallbox)
- ✅ Auto unabhängig vom Hausspeicher
- ✅ Keine V2H-Komplexität

---

### Phase 2: Optional V2H (später, falls sinnvoll)

**Falls du in 2-3 Jahren merkst:**
- "Ich hätte gerne mehr Notstrom-Reserve"
- "Im Sommer ist zu viel PV-Überschuss"
- V2H-Technik ist günstiger geworden

**Dann kannst du nachrüsten:**
- V2H CHAdeMO Wandler (~5.000€, Tendenz fallend)
- Auto wird Backup-Speicher

**Aber:** Erstmal NICHT nötig!

---

## Empfehlung konkret

### 🎯 Kauf-Strategie:

**1. Auto: Nissan Leaf 40 kWh (2018-2020)**
- Budget: 15.000-18.000€
- Worauf achten:
  - SoH > 90% (Leaf Spy App!)
  - Max. 50.000 km
  - Keine Unfallschäden
  - Service-Historie

**2. Wallbox: einfache 11kW Wallbox**
- Budget: 300-600€
- Beispiele:
  - go-eCharger (~600€)
  - Juice Booster (~800€)
  - Einfache China-Wallbox (~300€)

**3. Installation:**
- Elektriker: ~300-600€
- Zuleitung (falls nötig): ~200-500€

**Total Auto + Lade-Infrastruktur: 16.000-20.000€**

---

## Synergie mit Batterie-Projekt

### Vorteil 1: Lerneffekt
- Du verstehst Leaf-Batterietechnik
- Du kannst SoH, CAN-Bus, BMS analysieren (Leaf Spy)
- Erfahrung für dein Hausspeicher-Projekt

### Vorteil 2: Zukunft
**In ~8-10 Jahren:**
- Auto-Batterie hat noch ~70% SoH
- Für Auto nicht mehr ideal
- **Für Hausspeicher PERFEKT!**
- → Du baust deine eigene Auto-Batterie in den Hausspeicher

**Szenario:**
```
2025: Leaf kaufen (40 kWh, 95% SoH)
2030: Stationärer Speicher (20 kWh Second-Life)
2035: Leaf-Batterie als Second-Life nutzen (28 kWh @ 70% SoH)
       → Dann hast du 48 kWh Hausspeicher!
```

---

## Budget-Übersicht Gesamt-Projekt

### Jahr 1 (2025)
| Position | Kosten |
|----------|--------|
| Nissan Leaf 40 kWh | 16.000€ |
| Wallbox + Installation | 1.000€ |
| **TOTAL Jahr 1** | **17.000€** |

### Jahr 2 (2026) - wenn Budget da
| Position | Kosten |
|----------|--------|
| Second-Life Batterie 20 kWh | 2.000€ |
| Victron MultiPlus II | 1.800€ |
| ESP32 + Battery-Emulator | 100€ |
| Sicherheit & Gehäuse | 700€ |
| Installation (DIY) | 500€ |
| **TOTAL Jahr 2** | **5.100€** |

### Optional Jahr 3-5: V2H
| Position | Kosten |
|----------|--------|
| CHAdeMO V2H Wandler | 5.000€ |
| Installation | 1.000€ |
| **TOTAL V2H** | **6.000€** |

---

## Fazit & Empfehlung

### ✅ JA, Nissan Leaf kaufen!

**Gründe:**
1. **Perfekt für deinen Arbeitsweg** (60 km/Tag)
2. **Spart ~1.000€/Jahr** vs. Verbrenner
3. **Lädt mit deiner PV kostenlos**
4. **Passt ins Batterie-Projekt** (Lerneffekt)
5. **Zukunftssicher:** In 10 Jahren wird die Leaf-Batterie dein Second-Life Speicher

**Aber:** V2H erstmal NICHT! 
- Zu teuer
- Zu komplex
- Stationärer Speicher reicht
- Optional später nachrüstbar

---

## Nächste Schritte

### Sofort (Auto):
- [ ] Nissan Leaf 40 kWh suchen (Autoscout, Mobile.de)
- [ ] Leaf Spy App downloaden (für SoH-Check beim Kauf)
- [ ] Budget: 15.000-18.000€

### In 1-2 Wochen (Laden):
- [ ] Wallbox auswählen
- [ ] Elektriker für Installation finden
- [ ] Standort Wallbox planen

### In 6-12 Monaten (Speicher):
- [ ] Second-Life Batterie recherchieren
- [ ] Battery-Emulator Projekt starten

**Soll ich dir helfen, konkrete Leaf-Angebote zu bewerten oder Wallboxen zu vergleichen?**
