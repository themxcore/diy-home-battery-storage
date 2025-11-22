# Phase 6: Inbetriebnahme

## Vorbereitung

### Checkliste vor dem ersten Einschalten
- [ ] Alle Sicherheits-Checks aus [Phase 5](../05-sicherheit/) durchgeführt
- [ ] Verkabelung nochmals geprüft
- [ ] Spannungen an Batterie gemessen (spannungslos!)
- [ ] Software konfiguriert und getestet (ohne Batterie)
- [ ] Not-Aus griffbereit
- [ ] Feuerlöscher bereit
- [ ] Zweite Person anwesend

## Schritt-für-Schritt Erstinbetriebnahme

### 1. Batterie-Check (ohne Wechselrichter)

**Spannungen messen:**
```
Erwartete Werte (Beispiel 24kWh Nissan Leaf):
- Gesamtspannung: ~350-390V (je nach SoC)
- Einzelne Module: ~3.7-4.1V pro Zelle
```

- [ ] Gesamtspannung im erwarteten Bereich?
- [ ] Keine Module mit starker Abweichung? (max. 0.1V Differenz)
- [ ] Isolationswiderstand > 100 kΩ gegen Erde

### 2. ESP32 Test (ohne Hochvolt)

- [ ] ESP32 mit USB-Netzteil versorgen
- [ ] Seriellen Monitor öffnen
- [ ] CAN-Bus Initialisierung erfolgreich?
- [ ] Ggf. Test-Daten sichtbar

### 3. BMS & CAN-Bus Verbindung

**Niedervolt (12V) zuerst:**
- [ ] 12V Hilfsversorgung anschließen
- [ ] BMS startet (LED oder Indikation)
- [ ] ESP32 empfängt CAN-Nachrichten vom BMS?

**Prüfen:**
```
Serielle Konsole sollte zeigen:
- Battery voltage: XXX V
- Battery current: 0 A
- SoC: XX %
- Temperatures: OK
```

### 4. Hochvolt-Freigabe (Vorsicht!)

⚠️ **AB HIER LEBENSGEFAHR**

- [ ] Bereich absperren
- [ ] Isolierte Werkzeuge verwenden
- [ ] Spannungsprüfer verwenden

**Hauptschütz schließen:**
1. Not-Aus aktivieren (offen)
2. Hauptsicherung einsetzen
3. Not-Aus deaktivieren (schließt Schütz)
4. Spannung am Wechselrichter prüfen (sollte Batterie-Spannung zeigen)

**Falls Spannung NICHT anliegt:**
- Schütz defekt?
- Verkabelung prüfen
- Not-Aus-Kette prüfen

### 5. Wechselrichter-Integration

#### Victron (Beispiel)

**VictronConnect App öffnen:**
- [ ] Wechselrichter gefunden?
- [ ] "CAN-Bus BMS" als Batterie-Typ eingestellt?
- [ ] Battery-Emulator wird erkannt?

**Anzeige sollte zeigen:**
- Batterie-Spannung
- Aktueller SoC
- Verfügbare Leistung (Charge/Discharge)

#### Andere Wechselrichter
- Siehe Hersteller-Dokumentation
- Battery-Emulator Wiki konsultieren

### 6. Erster Lade-/Entladetest

**Mini-Last-Test (z.B. 500W):**
- [ ] Kleine Last einschalten (z.B. Heizlüfter)
- [ ] Batterie entlädt sich?
- [ ] Strom in erwarteter Höhe?
- [ ] Temperatur im normalen Bereich?

**Mini-Lade-Test (falls PV vorhanden):**
- [ ] PV liefert Leistung?
- [ ] Batterie lädt?
- [ ] Ladestrom im Limit?

**Überwachen:**
- Temperatur (alle 5 min prüfen)
- Spannungen (keine Zelle > 4.2V)
- Geräusche (Schütze, Lüfter)

## Kalibrierung

### SoC-Kalibrierung

**100% Punkt:**
1. Batterie vollständig laden (bis BMS abregelt)
2. Spannung notieren (typisch ~4.1V/Zelle)
3. In Battery-Emulator Config als 100% SoC definieren

**0% Punkt:**
1. Batterie vorsichtig entladen (bis BMS abregelt)
2. Spannung notieren (typisch ~3.0V/Zelle)
3. Als 0% SoC definieren

**⚠️ ACHTUNG:**
- Erste Kalibrier-Zyklen unter Beobachtung!
- NICHT zu tief entladen (Zellschädigung)
- NICHT zu hoch laden (Brandgefahr)

### Strom-Limits anpassen

**Konservativ starten:**
- Max. Ladestrom: 0.5C (z.B. 24kWh → 12A)
- Max. Entladestrom: 0.5C

**Nach erfolgreichen Tests erhöhen:**
- Bis zu 1C möglich (je nach Batterie-Typ)
- Herstellerangaben beachten!

## Testphase (erste Woche)

### Tag 1-3: Beobachtung
- [ ] Alle 2 Stunden Status prüfen
- [ ] Temperatur-Verlauf dokumentieren
- [ ] Keine Alarme?

### Tag 4-7: Normalbetrieb
- [ ] Einmal täglich prüfen
- [ ] Vollständiger Lade-/Entladezyklus
- [ ] Logging aktivieren

## Erste Messwerte dokumentieren

**Template:** `measurements/first-run-YYYY-MM-DD.csv`

| Zeit | SoC (%) | Spannung (V) | Strom (A) | Temp (°C) | Bemerkung |
|------|---------|--------------|-----------|-----------|-----------|
| | | | | | |

## Häufige Probleme beim Start

### Problem: Wechselrichter zeigt "Batterie-Fehler"
- CAN-Kommunikation prüfen
- Spannungs-Limits korrekt konfiguriert?
- BMS sendet Fehlercode? (im Emulator-Log prüfen)

### Problem: SoC springt wild umher
- Kalibrierung durchführen
- Kapazität in Config korrekt?

### Problem: Batterie lädt nicht
- Max. Ladespannung erreicht?
- Ladestrom-Limit zu niedrig?
- Temperatur zu hoch/niedrig?

### Problem: Schütz schaltet sporadisch ab
- BMS-Fehler?
- Not-Aus-Kette wackelig?
- Spannungsversorgung des Schützes stabil?

## Erfolgreiche Inbetriebnahme?

**Wenn folgende Punkte erfüllt sind:**
- [ ] System läuft stabil über 24h
- [ ] Keine Fehler oder Alarme
- [ ] Lade-/Entladung funktioniert
- [ ] Temperaturen im grünen Bereich
- [ ] Wechselrichter kommuniziert sauber

→ **Glückwunsch! Weiter zu [Phase 7: Betrieb](../07-betrieb/)**

---

**Vorherige Phase:** ← [05-Sicherheit](../05-sicherheit/)  
**Nächste Phase:** → [07-Betrieb](../07-betrieb/)
