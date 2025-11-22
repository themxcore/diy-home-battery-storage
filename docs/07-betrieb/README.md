# Phase 7: Betrieb & Wartung

## Täglicher Betrieb

### Monitoring

**Was täglich prüfen? (erste Wochen)**
- [ ] SoC-Anzeige plausibel?
- [ ] Keine Fehlermeldungen?
- [ ] Temperatur im Normbereich?

**Nach Einlaufphase: wöchentlich ausreichend**

### Automatisches Monitoring Setup

#### Option 1: Home Assistant Integration

**Installation:**
```yaml
# configuration.yaml
sensor:
  - platform: mqtt
    name: "Battery SoC"
    state_topic: "battery/soc"
    unit_of_measurement: "%"
```

**Benötigt:**
- MQTT Broker (z.B. Mosquitto)
- Battery-Emulator mit MQTT aktiviert

#### Option 2: Grafana Dashboard

**Stack:**
- InfluxDB (Datenbank)
- Telegraf (Daten-Sammler)
- Grafana (Visualisierung)

**Beispiel-Metriken:**
- SoC über Zeit
- Lade-/Entladeleistung
- Temperatur-Verlauf
- Energie-Bilanz (täglich, monatlich)

#### Option 3: Einfaches Web-Interface

Battery-Emulator hat integriertes Webinterface:
```
http://[ESP32-IP]
```

Zeigt Live-Daten ohne zusätzliche Software.

## Wartungsplan

### Wöchentlich (erste 4 Wochen)
- [ ] Sichtprüfung
- [ ] Log-Dateien prüfen (Fehler?)
- [ ] Temperatur-Sensoren checken

### Monatlich
- [ ] Zell-Balance prüfen (max. Differenz)
- [ ] Software-Updates checken
- [ ] Rauchmelder testen

### Vierteljährlich
- [ ] Verschraubungen nachziehen
- [ ] Lüfter reinigen (Staub)
- [ ] Kabel auf Beschädigungen prüfen

### Halbjährlich
- [ ] Isolationswiderstand messen
- [ ] BMS-Kalibrierung (falls nötig)
- [ ] Backup der Config-Dateien

### Jährlich
- [ ] Vollständige Inspektion
- [ ] Batterie-Gesundheit analysieren (SoH-Test)
- [ ] Feuerlöscher prüfen lassen
- [ ] Versicherung informieren (falls relevant)

## Performance-Optimierung

### Lade-/Entlade-Strategie

**Ziel: Batterie-Lebensdauer maximieren**

#### Empfohlene SoC-Fenster
- **Dauerbetrieb:** 20-80% SoC
- **Nur bei Bedarf:** 10-90%
- **Vermeiden:** 0-10% und 90-100%

#### Lade-Regeln (falls PV vorhanden)
```
Optimale Strategie:
- Morgens: Batterie auf 30-40% vorbereiten
- Tagsüber: Laden mit PV-Überschuss
- Abends: Entladen für Hausverbrauch
- Nachts: Minimal-SoC halten (20%)
```

#### Beispiel-Automation (Home Assistant)
```yaml
automation:
  - alias: "Battery Night Mode"
    trigger:
      platform: time
      at: "22:00:00"
    action:
      service: mqtt.publish
      data:
        topic: "battery/max_soc"
        payload: "80"
```

### Temperatur-Management

**Ideal: 15-25°C**

**Wenn zu warm (>30°C):**
- Lüfter aktivieren
- Lade-/Entladeleistung reduzieren
- Standort überprüfen (direkte Sonne?)

**Wenn zu kalt (<10°C):**
- Beheizung erwägen (Heizkabel)
- Ladestrom reduzieren
- Nicht tief entladen

## Langzeit-Datenanalyse

### Wichtige KPIs

| Kennzahl | Berechnung | Ziel |
|----------|------------|------|
| Zyklus-Äquivalente | Geladene kWh / Kapazität | <300/Jahr für lange Lebensdauer |
| SoH (State of Health) | Ist-Kapazität / Nenn-Kapazität | >80% |
| Autarkiegrad | Eigenverbrauch / Gesamtverbrauch | >70% |
| Effizienz | Entladene kWh / Geladene kWh | >90% |

### SoH-Bestimmung

**Methode 1: Kapazitätstest**
1. Batterie voll laden (100%)
2. Mit konstanter Last entladen (z.B. 1kW)
3. Bis Abschaltung (BMS-Grenze)
4. Entnommene Energie = nutzbare Kapazität

**Methode 2: BMS-Daten**
- Manche BMS geben SoH direkt aus
- Battery-Emulator kann dies anzeigen

**Erwartete Degradation:**
- Jahr 1-2: ~5%
- Danach: ~2-3% pro Jahr
- Nach 10 Jahren: 70-80% (Ende Lebensdauer)

## Fehlerbehandlung im Betrieb

### Häufige Fehler & Lösungen

#### Fehler: "Cell Imbalance"
**Ursache:** Zellen haben unterschiedliche Spannungen

**Lösung:**
1. Balancing aktivieren (BMS)
2. Batterie auf 100% laden (langsam)
3. 1-2h auf 100% halten
4. Entladen und wiederholen

#### Fehler: "Over Temperature"
**Ursache:** Batterie zu heiß

**Lösung:**
1. Last reduzieren
2. Lüfter prüfen
3. Umgebung kühlen
4. Pause einlegen (abkühlen lassen)

#### Fehler: "Communication Lost"
**Ursache:** CAN-Bus Verbindung unterbrochen

**Lösung:**
1. Verkabelung prüfen
2. ESP32 neu starten
3. BMS neu starten (Hauptschütz kurz öffnen)

### Alarm-Behandlung

**Kritische Alarme (sofort handeln):**
- Rauchmelder ausgelöst
- Übertemperatur (>50°C)
- Überspannung einzelner Zellen (>4.3V)

→ **NOT-AUS betätigen, Feuerwehr rufen falls nötig**

**Unkritische Alarme (beobachten):**
- Geringe Zell-Imbalance
- Temperatur leicht erhöht (30-35°C)
- Kommunikations-Timeouts (kurz)

## Backup & Dokumentation

### Config-Backup
```bash
# ESP32 Config sichern
pio run -t backup  # falls unterstützt

# Oder manuell:
# USER_SETTINGS.h kopieren
# Wechselrichter-Einstellungen dokumentieren
```

**Speicherort:** `config/backup-YYYY-MM-DD/`

### Änderungen dokumentieren

**Log-Datei führen:**
`measurements/maintenance-log.md`

```markdown
## 2025-11-22 - Erstinbetriebnahme
- System gestartet
- Kalibrierung durchgeführt
- Keine Fehler

## 2025-12-01 - Firmware-Update
- Battery-Emulator v3.5 -> v3.6
- Neue Features: XYZ
```

## Weiterentwicklung & Tuning

### Mögliche Erweiterungen
- [ ] Zusätzliche Batteriemodule (Kapazität erhöhen)
- [ ] Redundante Sensorik
- [ ] Smart-Home Integration
- [ ] PV-Prognose für optimierte Steuerung
- [ ] Notstrom-Funktion (Inselbetrieb)

### Community & Support

**Austausch mit anderen:**
- [Photovoltaikforum.com](https://www.photovoltaikforum.com)
- Battery-Emulator Discord/Forum
- Lokale Energie-Genossenschaften

---

## Zusammenfassung

✅ **System läuft stabil**
- Regelmäßige Wartung durchführen
- Daten auswerten
- Bei Problemen: Dokumentation & Community nutzen

🎯 **Projektziel erreicht:**
- Kostengünstige Speicherlösung realisiert
- Autarkie erhöht
- Erfahrung gesammelt
- Dokumentation für andere erstellt

---

**Vorherige Phase:** ← [06-Inbetriebnahme](../06-inbetriebnahme/)

**Viel Erfolg mit deinem DIY-Speicher!** 🔋⚡
