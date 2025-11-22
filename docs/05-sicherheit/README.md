# Phase 5: Sicherheit

## ⚠️ Grundprinzipien

**Diese Seite ist NICHT optional!**

Der Betrieb einer DIY-Hochvolt-Batterieanlage birgt erhebliche Risiken:
- **Elektrischer Schlag** (bis 400V DC)
- **Brandgefahr** (Lithium-Ionen Batterien)
- **Explosionsgefahr** (Gasbildung bei Defekt)
- **Chemische Gefahren** (Elektrolyt)

## Rechtliche Aspekte

### Anmeldung & Genehmigungen
- [ ] Netzbetreiber informiert
- [ ] Versicherung angepasst
- [ ] Brandschutz mit lokaler Feuerwehr besprochen
- [ ] Baurecht geprüft (ggf. Genehmigung nötig)

### Normen & Standards
- **DIN VDE 0100** - Errichten von Niederspannungsanlagen
- **DIN VDE 0510-2** - Errichtung von Batterien
- **TAB** - Technische Anschlussbedingungen des Netzbetreibers

**Empfehlung:** Elektrofachkraft für Abnahme hinzuziehen!

## Brandschutz

### Passive Maßnahmen
- [ ] Feuerfeste Umgebung (F90 Wände oder Metallschrank)
- [ ] Keine brennbaren Materialien in Nähe
- [ ] Mindestabstand zu Gebäudeteilen
- [ ] Feuerfeste Unterlage

### Aktive Maßnahmen
- [ ] Rauchmelder (min. 2x, vernetzt)
- [ ] Temperatur-Überwachung
- [ ] Automatische Abschaltung bei Übertemperatur
- [ ] Feuerlöscher **Klasse D** (Metallbrand!)
  - Standard ABC-Löscher sind NICHT ausreichend!
  - Lithium-Brand erfordert spezielle Löschmittel

### Löschdecke & Sand
- Metallbrand-Löschdecke bereithalten
- Sand in Eimer (für kleinere Brände)

### Im Brandfall
1. **Gebäude räumen**
2. **Feuerwehr rufen** (112)
3. **Lithium-Batterie-Brand melden!**
4. **NICHT mit Wasser löschen** (außer in großen Mengen)

## Elektrische Sicherheit

### Schutzmaßnahmen
- [ ] **Not-Aus Schalter** an zugänglicher Stelle
- [ ] Hauptschütz trennt HV-Kreislauf
- [ ] Fehlerstrom-Schutzschalter (FI/RCD)
- [ ] Überstrom-Schutz (Sicherungen)
- [ ] Berührungsschutz (IP2X minimum)

### Not-Aus Konzept
```
[NOT-AUS] ---> [Schütz 1] ---> [Schütz 2] ---> [Batterie]
                    |               |
                [Relais]       [Manuell]
```

- Redundante Abschaltung
- Not-Aus muss manuell zurückgesetzt werden
- Rot, groß, gut sichtbar

### Spannungsfreiheit herstellen
**5 Sicherheitsregeln:**
1. Freischalten
2. Gegen Wiedereinschalten sichern
3. Spannungsfreiheit feststellen
4. Erden und Kurzschließen (bei Hochvolt)
5. Benachbarte, unter Spannung stehende Teile abdecken

## BMS-Überwachung

### Kritische Parameter
- **Zellspannung**: Min/Max-Grenzen
- **Temperatur**: Max. 45°C im Betrieb
- **Strom**: Überlade-/Entlade-Schutz
- **Isolationswiderstand**: > 100 kΩ gegen Erde

### Alarm-Funktionen
- [ ] BMS löst bei Fehler aus
- [ ] Hauptschütz öffnet automatisch
- [ ] Optische/Akustische Warnung
- [ ] Benachrichtigung (SMS/E-Mail) optional

## Mechanische Sicherheit

### Stabilität
- [ ] Batterien sicher montiert (Erdbebensicher?)
- [ ] Schwingungsdämpfung
- [ ] Keine scharfen Kanten an Kabeln

### Zugangskontrolle
- [ ] Schrank abschließbar
- [ ] Warnschilder:
  - "Hochspannung - Lebensgefahr"
  - "Zutritt nur für Fachpersonal"
  - "Im Notfall: Not-Aus betätigen"

## Umweltschutz

### Belüftung
- [ ] Ausreichende Luftzirkulation
- [ ] Abluft nach außen (falls möglich)
- [ ] Keine Ansammlung von Gasen

### Temperatur
- **Betriebstemperatur**: 10-30°C ideal
- **Lagerung**: 15-25°C
- **Kühlung**: Passive oder aktive Lüfter

## Notfallplan

### Personen-Unfall (Stromschlag)
1. **NICHT anfassen!** (Eigenschutz)
2. Spannungsfreiheit herstellen (Not-Aus)
3. Notruf 112
4. Erste Hilfe (nach Freischaltung)

### Brand
1. Gebäude räumen
2. Feuerwehr 112
3. **"Lithium-Batterie-Brand"** melden
4. Nicht selbst löschen (außer Entstehungsbrand mit geeignetem Löschmittel)

### Gasaustritt
1. Bereich verlassen
2. Lüften
3. Keine Funken (Lichtschalter, Handy)
4. Fachpersonal rufen

## Checkliste vor Inbetriebnahme

- [ ] Alle Verkabelungen geprüft
- [ ] Isolationswiderstand gemessen
- [ ] Not-Aus getestet
- [ ] Rauchmelder funktionsfähig
- [ ] Feuerlöscher griffbereit
- [ ] Notfallplan ausgehängt
- [ ] Zweite Person anwesend
- [ ] Werkzeug griffbereit (spannungsfrei schalten)

## Wartung & Inspektion

### Regelmäßig (monatlich)
- [ ] Sichtprüfung (Beschädigungen, Korrosion)
- [ ] Rauchmelder testen
- [ ] Temperatur prüfen

### Halbjährlich
- [ ] Isolationswiderstand messen
- [ ] Verschraubungen nachziehen
- [ ] Software-Update prüfen

### Jährlich
- [ ] Vollständige Inspektion
- [ ] Batterie-Gesundheit analysieren (SoH)
- [ ] Feuerlöscher prüfen (durch Fachfirma)

---

## Weiterführende Informationen

- [VDE-Vorschriften](https://www.vde.com/)
- [Feuerwehr-Merkblatt Lithium-Batterien](https://www.feuerwehrverband.de/)

---

**Vorherige Phase:** ← [04-Software](../04-software/)  
**Nächste Phase:** → [06-Inbetriebnahme](../06-inbetriebnahme/)
