# Konzeptvergleich: V2H vs. Stationär vs. Hybrid

## Ausgangssituation

**Energiebedarf:** 2.500 kWh/Jahr (~7 kWh/Tag)  
**PV-Anlage:** 13 kWp (geplant)  
**Ziel:** Maximale Autarkie, Inselfähigkeit, Notstrom

## Option 1: Reines V2H (Nissan Leaf 40 kWh)

### Systemaufbau
```
[PV 13kWp] → [Hybrid-WR] → [V2H CHAdeMO] ↔ [Nissan Leaf 40kWh]
                    ↓
            [Hausverbrauch]
```

### Komponenten
| Komponente | Kosten |
|------------|--------|
| Nissan Leaf 40kWh (gebraucht) | ~15.000-20.000€ |
| V2H CHAdeMO-Wandler | 5.000-8.000€ |
| Hybrid-WR (Victron/SMA) | 2.000-3.000€ |
| Installation/EMS | 1.500-3.000€ |
| **TOTAL** | **23.500-34.000€** |

### Pro/Contra
✅ Riesige Kapazität (40 kWh)  
✅ Auto bleibt mobil  
✅ Etablierte Technik (CHAdeMO)  
✅ Garantie auf Komponenten  

❌ Sehr teuer  
❌ Auto muss permanent da sein (sonst kein Speicher)  
❌ Doppelte Alterung (Fahren + Speicher)  
❌ Versicherungsfragen  

### Dimensionierung für 2.500 kWh/Jahr
- **Tagesbedarf:** ~7 kWh
- **Leaf-Kapazität nutzbar (30-80%):** ~20 kWh
- **Autarkie-Potential:** 2-3 Tage ohne PV

---

## Option 2: Stationärer Second-Life Speicher (Battery-Emulator)

### Systemaufbau
```
[PV 13kWp] → [Hybrid-WR] ↔ [Battery-Emulator ESP32] → [Leaf-Pack 24-40kWh]
                    ↓
            [Hausverbrauch]
```

### Komponenten
| Komponente | Kosten |
|------------|--------|
| Second-Life Leaf Battery Pack | 1.500-3.000€ |
| Hybrid-WR (Victron MultiPlus II) | 1.500-2.000€ |
| ESP32 + Battery-Emulator | 50-100€ |
| Sicherheit & Gehäuse | 500-800€ |
| Installation (DIY) | 0-1.000€ |
| **TOTAL** | **3.550-6.900€** |

### Pro/Contra
✅ Sehr günstig (~200€/kWh)  
✅ Immer verfügbar  
✅ Unabhängig vom Auto  
✅ Second-Life = nachhaltig  
✅ Community-Support (Battery-Emulator)  

❌ DIY-Aufwand  
❌ Sicherheitsverantwortung  
❌ Keine Garantie  
❌ Platz für Batterie nötig  

### Dimensionierung für 2.500 kWh/Jahr
- **Tagesbedarf:** ~7 kWh
- **Empfohlene Kapazität:** 15-20 kWh (nutzbar 10-14 kWh bei 30-80% SOC)
- **Autarkie-Potential:** 1-2 Tage ohne PV

---

## Option 3: 🌟 HYBRID-ANSATZ (Empfehlung!)

### Systemaufbau
```
                    [PV 13kWp]
                         |
                         v
                 +---------------+
                 | Hybrid-WR     |
                 +---------------+
                    /         \
                   /           \
                  v             v
    [Stationär 15-20kWh]   [V2H Leaf 40kWh]
         (Alltag)           (Backup/Sommer)
                  \           /
                   \         /
                    v       v
                [Hausverbrauch]
```

### Stufenplan

#### Phase 1: Stationärer Speicher (Start günstig)
**Sofort:** Battery-Emulator mit Second-Life Batterie
- Kosten: ~4.000-7.000€
- Autarkie: 70-80% (mit 13kWp PV + 15kWh Speicher)
- Erfahrung sammeln, System optimieren

#### Phase 2: V2H als Ergänzung (später)
**Optional (1-2 Jahre später):** Nissan Leaf + V2H
- Zusatzkosten: ~20.000€ (Auto + V2H-Wandler)
- Auto für Alltag, stationärer Speicher bleibt Basis
- V2H nur bei:
  - Längeren Stromausfällen
  - Sommer (viel PV-Überschuss)
  - Auto steht eh da

### Strategie-Beispiel
```
Normal (Auto weg):
PV → Stationär (15kWh) → Haus
  
Sommer (Auto da, viel PV):
PV → Stationär voll → Leaf laden → Haus

Winter/Notfall (Auto da):
PV → Beide Speicher → Haus
```

---

## Empfehlung für deinen Fall

### Variante A: Konservativ / Langfristig
1. **Jetzt:** Nissan Leaf + V2H komplett
   - Höhere Investition (~25.000€)
   - Maximale Flexibilität
   - Kommerziell abgesichert

### Variante B: Pragmatisch / Günstig (⭐ EMPFOHLEN)
1. **Phase 1 (jetzt):** Stationärer Second-Life Speicher
   - 15-20 kWh (z.B. Nissan Leaf Gen1 24kWh Pack)
   - Mit Battery-Emulator + Victron
   - Kosten: ~5.000€
   - Autarkie: 70-80%

2. **Phase 2 (später):** Auto anschaffen
   - Nissan Leaf nur zum Fahren
   - Optional: V2H nachrüsten wenn sinnvoll

### Variante C: Minimalist
1. **Erstmal:** Nur PV + Eigenverbrauch optimieren
2. **Später:** Second-Life Speicher nachrüsten
3. **Optional:** Auto irgendwann

---

## Konkrete Rechnung für deinen Fall

### Szenario: 2.500 kWh/Jahr + 13 kWp PV

**Ohne Speicher:**
- Eigenverbrauch: ~30% (750 kWh)
- Netzbezug: ~1.750 kWh × 0,35€ = **613€/Jahr**
- Einspeisung: ~12.250 kWh × 0,08€ = **980€/Jahr**
- Saldo: **-387€/Jahr** (du zahlst drauf)

**Mit 15 kWh Speicher (stationär):**
- Eigenverbrauch: ~75% (1.875 kWh)
- Netzbezug: ~625 kWh × 0,35€ = **219€/Jahr**
- Einspeisung: ~11.125 kWh × 0,08€ = **890€/Jahr**
- Saldo: **+671€/Jahr** (du verdienst)
- **Amortisation:** ~7-10 Jahre (bei 5.000€ Invest)

**Mit Leaf V2H (40 kWh):**
- Eigenverbrauch: ~85-90% (2.125-2.250 kWh)
- Netzbezug: ~250-375 kWh × 0,35€ = **88-131€/Jahr**
- Einspeisung: ~10.750-10.875 kWh × 0,08€ = **860-870€/Jahr**
- Saldo: **+729-782€/Jahr**
- **Amortisation:** ~30-45 Jahre (bei 25.000€ Invest) ❌

### Fazit: Stationärer Speicher macht mehr Sinn!

---

## Nächste Schritte

### Sofort:
- [ ] Entscheidung: Welche Variante?
- [ ] Falls stationär: Second-Life Batterie recherchieren
- [ ] Wechselrichter vergleichen (Victron/SMA)
- [ ] Standort für Batterie planen

### In 1-2 Wochen:
- [ ] Angebote einholen
- [ ] Community kontaktieren (Battery-Emulator Discord)
- [ ] Detailplanung Elektroinstallation

Soll ich das Konzept weiter ausarbeiten?
