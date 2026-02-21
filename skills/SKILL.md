---
name: retirement-projection
description: Renten- und Pensionsplanung mit groben Projektionen. Berechnet Rentenluecke, Entnahmerate, Kapitalbedarf und flexible Pensionierungsoptionen. Zeigt Szenarien fuer Fruehpensionierung, Teilpensionierung und ordentliche Pensionierung. Schweizer Kontext als Standard (AHV, BVG, 3a). Keine Anlageberatung. Triggert bei Fragen zu Rente, Pension, Rentenluecke, Entnahmerate, Kapitalbedarf, Fruehpensionierung, Teilpensionierung, Pensionierungsplanung, FIRE, finanzielle Unabhaengigkeit, Altersvorsorge-Projektion, Rentenlücke berechnen.
---

# Renten- & Pensionsplanung — Projection

## Overview

Dieser Skill fuehrt einen strukturierten Dialog in 5 Phasen, um die Pensionierungssituation des Nutzers umfassend zu analysieren. Er berechnet die Rentenluecke, modelliert Entnahmestrategien, zeigt Szenarien fuer Frueh-/Teilpensionierung und erstellt einen konkreten Massnahmenplan. Das Ergebnis ist ein Pensions-Blueprint als Markdown-Bericht und maschinenlesbares JSON.

**Standardkontext:** Schweiz (AHV-Renten, BVG/Pensionskasse, Saeule 3a, Kapitalbezugssteuer). Bei anderen Laendern werden die Referenzdaten entsprechend angepasst.

**Companion Skills:**
- **life-planner:** Liefert Lebensziele, Zeithorizonte und Cashflow als Kontext fuer die Pensionsplanung.
- **risk-profile:** Risikoprofil beeinflusst Entnahmestrategie und Kapitalanlage im Ruhestand.
- **tax-retirement-structuring:** Steueroptimierung bei Bezug (3a-Staffelung, Rente vs. Kapital, PK-Einkauf).
- **savings-investment-plan:** Sparplaene und Automatisierung fuer den Aufbau des Pensionskapitals.
- **scenario-stress-test:** Validiert Pensionsplanung unter Stress-Szenarien (Boersencrash, hohe Inflation, Langlebigkeit).
- **asset-allocation:** Portfolio-Zusammensetzung fuer die Entnahmephase (Glidepath, Bucket-Strategy).

**Wichtig:** Weise den Nutzer zu Beginn und wiederholt darauf hin:
- Dies ist KEINE Anlageberatung und KEINE verbindliche Rentenplanung.
- Alle Projektionen sind grobe Schaetzungen mit Annahmen (Rendite, Inflation, Lebenserwartung).
- AHV-Renten, Umwandlungssaetze und Steuergesetze koennen sich aendern.
- Fuer verbindliche Rentenplanung eine Fachperson (Finanzplaner, Vorsorgeberater) beiziehen.
- Der Skill hilft, die richtigen Fragen zu stellen und Groessenordnungen zu verstehen.

## Workflow

Fuehre den Nutzer durch die folgenden 5 Phasen. Stelle in jeder Phase gezielte Fragen conversational (nicht als starres Formular) und fasse die Antworten zusammen, bevor du zur naechsten Phase uebergehst. Passe die Sprache an den Nutzer an (Deutsch/Englisch).

---

### Phase 1 — Ausgangslage & Rentenziel

Ziel: Vollstaendiges Bild der aktuellen Situation und des gewuenschten Ruhestandseinkommens.

**1.1 Daten-Import:**

Frage den Nutzer, ob Daten aus anderen Skills vorliegen:
- **life-planner JSON:** Importiere Lebenssituation, Einkommen, Ziele, Cashflow.
- **risk-profile JSON:** Importiere Risikoprofil (beeinflusst Entnahmestrategie).
- **tax-retirement-structuring JSON:** Importiere Vorsorge-Architektur, PK-Einkauf-Plan, 3a-Staffelung.
- **Kein Import:** Erfasse manuell.

**1.2 Persoenliche Daten:**

| Feld | Details |
|------|---------|
| Alter | Aktuelles Alter (oder Geburtsjahr) |
| Gewuenschtes Pensionierungsalter | 60? 62? 63? 64? 65? Spaeter? |
| Zivilstand | Ledig / Verheiratet / Eingetragene Partnerschaft / Geschieden / Verwitwet |
| Partner-Alter | (falls verheiratet — fuer AHV-Plafonierung + Splitting) |
| Kanton/Gemeinde | (fuer Kapitalbezugssteuer und AHV-Beitraege Nichterwerbstaetige) |
| Gesundheitszustand | Subjektive Einschaetzung (beeinflusst Lebenserwartung-Annahme) |
| Bruttoeinkommen aktuell | Jaehrlich (fuer AHV-Projektion und Sparfaehigkeit) |
| Aktuelle Ausgaben (ca.) | Monatlich oder jaehrlich (Basis fuer Zieleinkommen) |

**1.3 Vorsorge-Guthaben erfassen:**

| Gefaess | Details |
|---------|---------|
| AHV (1. Saeule) | Geschaetzte AHV-Rente (falls bekannt), Beitragsjahre, Luecken? |
| PK (2. Saeule) | Aktuelles Altersguthaben, projiziertes Guthaben bei Pensionierung, Umwandlungssatz, Ueberbrueckungsrente moeglich? |
| Saeule 3a | Anzahl Konten, Guthaben Total, jaehrliche Einzahlung, Wertschriften oder Konto |
| Freies Vermoegen | Sparkonto, Depot (ETFs, Aktien), Immobilien (netto), Sonstiges |
| Freizuegigkeit | FZ-Guthaben vorhanden? |
| Schulden | Hypothek (Restschuld, Amortisationsplan), Konsumschulden |

**1.4 Zieleinkommen im Ruhestand:**

Erfrage das gewuenschte Einkommen im Ruhestand:

| Ansatz | Beschreibung |
|--------|-------------|
| Prozent-Methode | 70-80% der Ausgaben waehrend Erwerbsphase (Faustformel) |
| Budget-Methode | Konkretes Budget: Wohnen, KK, Lebenshaltung, Freizeit, Reisen |
| Wunsch-Methode | "Ich moechte CHF X pro Monat zur Verfuegung haben" |

```
RUHESTAND-BUDGET (detailliert, optional)
=========================================
Wohnen (Miete/Hypothek/NK):    CHF .../Monat
Krankenkasse:                    CHF .../Monat
Versicherungen:                  CHF .../Monat
Lebenshaltung:                   CHF .../Monat
Mobilitaet:                      CHF .../Monat
Freizeit & Hobbys:              CHF .../Monat
Reisen:                          CHF .../Monat
Gesundheit (Zusatz):             CHF .../Monat
Geschenke/Spenden:               CHF .../Monat
Steuern (Rueckstellung):        CHF .../Monat
Reserve/Unvorhergesehenes:       CHF .../Monat
─────────────────────────────────────────────
TOTAL Zieleinkommen:             CHF .../Monat = CHF .../Jahr
```

**1.5 Ausgangslage-Uebersicht:**

```
PENSIONSPLANUNG — AUSGANGSLAGE
================================
Alter:                          ... Jahre
Pensionierungsziel:             Alter ...
Jahre bis Pensionierung:        ...
Zivilstand:                     ...
Partner-Alter:                  ...

EINKOMMEN & AUSGABEN (aktuell):
  Bruttoeinkommen:              CHF .../Jahr
  Aktuelle Ausgaben:            CHF .../Monat

ZIELEINKOMMEN IM RUHESTAND:     CHF .../Monat = CHF .../Jahr

VORSORGE-GUTHABEN (aktuell):
  AHV (geschaetzte Rente):     CHF .../Monat
  PK-Guthaben:                 CHF ... (proj. bei Pensionierung: CHF ...)
  PK-Umwandlungssatz:          ...%
  Saeule 3a:                   CHF ... (... Konten)
  Freies Vermoegen:            CHF ...
  FZ-Guthaben:                 CHF ...
  ──────────────────────────────────────
  TOTAL Vorsorge-Vermoegen:    CHF ...
```

Nach Phase 1: Ausgangslage-Uebersicht zur Bestaetigung.

---

### Phase 2 — Renten-Projektion & Lueckenanalyse

Ziel: Erwartete Renten berechnen, Rentenluecke zum Zieleinkommen ermitteln und Szenarien vergleichen.

Lade `references/swiss-retirement-reference.md` als Referenz.

**2.1 AHV-Renten-Projektion:**

Berechne die erwartete AHV-Rente basierend auf:
- Beitragsjahre (Vollrente bei 44 Jahren fuer Maenner, 43 fuer Frauen bis Angleichung)
- Durchschnittliches massgebendes Einkommen
- AHV-Rentenskala (Minimal-/Maximalrente)
- Vorbezugs-Kuerzung (6.8% pro Jahr, max. 2 Jahre)
- Aufschub-Zuschlag (5.2-31.5%, 1-5 Jahre)
- Plafonierung bei Ehepaaren (max. 150% der Maximalrente)
- Erziehungs-/Betreuungsgutschriften

| AHV-Szenario | Bezugsalter | Kuerzung/Zuschlag | Rente/Monat | Rente/Jahr |
|--------------|------------|-------------------|------------|-----------|
| Vorbezug 2 Jahre | 63 | -13.6% | CHF ... | CHF ... |
| Vorbezug 1 Jahr | 64 | -6.8% | CHF ... | CHF ... |
| Ordentlich | 65 | 0% | CHF ... | CHF ... |
| Aufschub 1 Jahr | 66 | +5.2% | CHF ... | CHF ... |
| Aufschub 2 Jahre | 67 | +10.8% | CHF ... | CHF ... |

**2.2 PK-Renten-Projektion:**

Berechne die erwartete PK-Leistung:

| Aspekt | Berechnung |
|--------|-----------|
| Proj. Altersguthaben | Aktuelles Guthaben + kuenftige Beitraege + Zins bis Pensionierung |
| PK-Rente (ordentlich) | Proj. Altersguthaben x Umwandlungssatz |
| PK-Kapital (100%) | Proj. Altersguthaben abzgl. Kapitalbezugssteuer |
| PK-Mix (z.B. 50/50) | Rente + Kapital |
| Ueberbrueckungsrente | Falls PK dies anbietet — ueberbrueckt AHV-Vorbezug oder Fruehpension |

```
PK-PROJEKTION
===============
Aktuelles Altersguthaben:        CHF ...
+ Kuenftige Beitraege (... Jahre): CHF ...
+ Zinsertrag (Projektion ...%):   CHF ...
+ Ev. PK-Einkauf geplant:        CHF ...
──────────────────────────────────────────
Projiziertes Guthaben bei Alter ...: CHF ...

Als Rente (UWS ...%):            CHF .../Monat
Als Kapital (abzgl. Steuer):     CHF ... netto
Mix 50/50:                        Rente CHF .../Mt + Kapital CHF ...
```

**2.3 Rentenluecken-Berechnung:**

```
RENTENLUECKE — ORDENTLICHE PENSIONIERUNG (Alter 65)
======================================================
Zieleinkommen:                    CHF .../Monat
─ AHV-Rente:                      CHF .../Monat
─ PK-Rente:                       CHF .../Monat
──────────────────────────────────────────────────
= RENTENLUECKE:                   CHF .../Monat = CHF .../Jahr

Benoetigtes Kapital fuer Luecke:
  Bei 3.5% Entnahmerate:          CHF ...
  Bei 4.0% Entnahmerate:          CHF ...
  Bei 5.0% Entnahmerate:          CHF ...

Verfuegbares Kapital (proj.):
  3a-Guthaben (proj.):            CHF ...
  Freies Vermoegen (proj.):       CHF ...
  PK-Kapitalanteil (falls Mix):   CHF ...
  ──────────────────────────────────────────
  TOTAL verfuegbar:               CHF ...

DECKUNGSGRAD:                     ...% (verfuegbar / benoetigtes Kapital)
```

**2.4 Szenarien-Vergleich:**

Erstelle eine Uebersichtstabelle mit verschiedenen Pensionierungsszenarien:

| Szenario | Alter | AHV/Mt | PK-Rente/Mt | Luecke/Mt | Kapital noetig | Deckung |
|----------|-------|--------|------------|----------|---------------|---------|
| Frueh -3 Jahre | 62 | CHF ... | CHF ... | CHF ... | CHF ... | ...% |
| Frueh -2 Jahre | 63 | CHF ... | CHF ... | CHF ... | CHF ... | ...% |
| Frueh -1 Jahr | 64 | CHF ... | CHF ... | CHF ... | CHF ... | ...% |
| Ordentlich | 65 | CHF ... | CHF ... | CHF ... | CHF ... | ...% |
| Teilpension 50% ab 62 | 62-65 | CHF ... | CHF ... | CHF ... | CHF ... | ...% |
| Teilpension 80% ab 63 | 63-65 | CHF ... | CHF ... | CHF ... | CHF ... | ...% |
| Spaeter +1 Jahr | 66 | CHF ... | CHF ... | CHF ... | CHF ... | ...% |

**2.5 Fruehpensionierung — Zusatzkosten:**

Beruecksichtige die Zusatzkosten bei Fruehpensionierung:

| Kostenfaktor | Betrag/Jahr | Bemerkung |
|-------------|-----------|-----------|
| AHV-Beitraege Nichterwerbstaetige | CHF ... | Pflicht bis Referenzalter 65, abhaengig von Vermoegen + Renteneinkommen |
| AHV-Kuerzung (dauerhaft) | CHF .../Jahr | Lebenslange Kuerzung bei Vorbezug |
| Fehlende PK-Beitraege | CHF .../Jahr | Weniger Altersguthaben |
| Tieferer Umwandlungssatz | Variabel | Viele PK kuuerzen UWS bei Fruehpensionierung |
| Laengere Bezugsdauer | +X Jahre | Kapital muss laenger reichen |
| Ueberbrueckungsrente (falls vorhanden) | CHF .../Jahr | Deckt AHV-Luecke vor 65 |

**2.6 Inflationsbereinigung:**

Zeige die Auswirkung der Inflation auf das Zieleinkommen:

| Inflation | In 10 Jahren | In 20 Jahren | In 30 Jahren |
|----------|-------------|-------------|-------------|
| 1.0% | CHF ... noetig | CHF ... noetig | CHF ... noetig |
| 1.5% | CHF ... noetig | CHF ... noetig | CHF ... noetig |
| 2.0% | CHF ... noetig | CHF ... noetig | CHF ... noetig |

**Hinweis:** AHV-Renten werden unregelmaessig angepasst (Mischindex), PK-Renten in der Regel NICHT inflationsgeschuetzt.

Nach Phase 2: Rentenluecke und Szenarien-Vergleich zur Bestaetigung.

---

### Phase 3 — Entnahmestrategie & Kapitalverzehr

Ziel: Optimale Entnahmestrategie fuer die Ruhestandsphase definieren und Kapitalverzehr-Szenarien modellieren.

**3.1 Entnahmerate — Strategien im Ueberblick:**

| Strategie | Beschreibung | Entnahmerate | Eignung |
|-----------|-------------|-------------|---------|
| Feste 4%-Regel | Jedes Jahr 4% des Anfangskapitals (inflationsbereinigt) | 4.0% | Konservativ, einfach |
| Dynamisch (Guardrails) | 4% Start, Anpassung wenn Portfolio >20% ueber/unter Plan | 3.5-5.0% | Flexibel, laengere Laufzeit |
| Floor-Ceiling | Minimum-Entnahme (Floor) + variable Zusatzentnahme bei guter Performance | 3.0-5.5% | Sicherheitsorientiert |
| Kapitalverzehr (endlich) | Gezielter Verbrauch bis Alter X (z.B. 90/95/100) | 4-7% | Hoehere Entnahme, Langlebigkeitsrisiko |
| Bucket-Strategie | 3 Toepfe: Cash (2-3 Jahre), Anleihen (3-7 Jahre), Aktien (7+ Jahre) | 3.5-4.5% | Psychologisch stabil |

**3.2 Entnahmerate bestimmen:**

Beruecksichtige folgende Faktoren:

| Faktor | Wirkung auf Entnahmerate |
|--------|--------------------------|
| Zeithorizont (Lebenserwartung) | Laenger → tiefere Rate |
| Risikotoleranz | Tief → tiefere Rate |
| AHV + PK-Rente als Basisabsicherung | Hoch → hoehere Rate moeglich (Kapital nur fuer Luecke) |
| Flexibilitaet bei Ausgaben | Hoch → hoehere Rate moeglich (kann in schlechten Jahren kuerzen) |
| Inflationsschutz gewuenscht | Ja → tiefere Anfangsrate |
| Vererbungswunsch | Ja → tiefere Rate (Kapital soll erhalten bleiben) |
| Andere Einkommensquellen | Ja → hoehere Rate moeglich |

```
EMPFOHLENE ENTNAHMERATE
=========================
Basierend auf Ihrer Situation:
  Zeithorizont:              ... Jahre (bis Alter ...)
  Risikobereitschaft:        ... (aus risk-profile)
  Basisabsicherung:          CHF .../Monat (AHV + PK)
  Flexibilitaet:             ...
  Vererbungswunsch:          Ja/Nein

  → Empfohlene Entnahmerate: ...% (= CHF .../Jahr aus Kapital)
  → Strategie:               [4%-Regel / Dynamisch / Floor-Ceiling / ...]
```

**3.3 Kapitalverzehr-Modell:**

Berechne, wie lange das Kapital bei verschiedenen Entnahmeraten und Renditen reicht:

```
KAPITALVERZEHR-TABELLE
========================
Startkapital: CHF ...
Jaehrliche Entnahme: CHF ... (inflationsbereinigt)
Inflation: ...%

Wie lange reicht das Kapital?

                    Rendite nach Kosten
Entnahme/Jahr    2.0%    3.0%    4.0%    5.0%    6.0%
─────────────────────────────────────────────────────
CHF 40'000      ... J   ... J   ... J   ... J   ... J
CHF 50'000      ... J   ... J   ... J   ... J   ... J
CHF 60'000      ... J   ... J   ... J   ... J   ... J
CHF 70'000      ... J   ... J   ... J   ... J   ... J
CHF 80'000      ... J   ... J   ... J   ... J   ... J

J = Jahre bis Kapitalaufzehrung, "∞" = Kapital reicht ewig
```

**3.4 Entnahme-Reihenfolge (Sequencing):**

Definiere die optimale Reihenfolge, aus welchem Gefaess zuerst entnommen wird:

```
ENTNAHME-REIHENFOLGE (Steueroptimiert)
========================================
Phase 1: Ueberbrueckungsrente (falls vorhanden) + freies Vermoegen
  → Warum: Ueberbrueckungsrente deckt AHV-Luecke vor 65,
    freies Vermoegen hat keine Bezugseinschraenkungen

Phase 2: Gestaffelter 3a-Bezug (ueber mehrere Jahre)
  → Warum: Kapitalbezugssteuer progressiv — Staffelung senkt Steuern
  → Timing: 1 Konto pro Jahr, nicht im selben Jahr wie PK-Kapital

Phase 3: PK-Kapitalbezug (falls Mix/Kapital gewaehlt)
  → Warum: Nicht im selben Jahr wie 3a (Kumulation!)
  → Timing: Idealerweise in separatem Steuerjahr

Phase 4: AHV-Bezug (ab Referenzalter oder Vorbezug)
  → Warum: Lebenslange Rente, moeglicherweise aufgeschoben fuer Zuschlag

Phase 5: PK-Rente (lebenslang)
  → Warum: Basisabsicherung, nicht aufbrauchbar

Phase 6: Depot/Freies Vermoegen (ergaenzend)
  → Warum: Flexibel steuerbar, Kapitalgewinne steuerfrei (CH)
```

**3.5 Steueroptimierung beim Bezug:**

| Massnahme | Wirkung | Prioritaet |
|-----------|---------|-----------|
| 3a-Staffelung (1 Konto/Jahr) | Tiefere Progression bei Kapitalbezugssteuer | Sehr hoch |
| 3a und PK-Kapital in verschiedenen Jahren | Keine Kumulation | Sehr hoch |
| Ehepaare: Bezuege alternieren | Gemeinsame Veranlagung beachten | Hoch |
| PK: Rente vs. Kapital — Mix pruefen | Kapital oft steuerguenstiger als Rente (langfristig) | Hoch |
| Umzug in steueguenstigen Kanton | Kapitalbezugssteuer kantonal sehr unterschiedlich | Mittel |
| AHV-Aufschub (Zuschlag steuerfrei!) | Zuschlag nicht einkommenssteuer-relevant bei Festlegung | Situativ |

**3.6 Entnahme-Szenarien:**

Erstelle Szenarien ueber den gesamten Ruhestand:

```
ENTNAHME-SZENARIO (Beispiel: Ordentliche Pension mit 65)
==========================================================
Alter   AHV     PK-Rente  Entnahme   Total/Mt   Kapital (Rest)
─────   ─────   ────────  ─────────  ────────   ──────────────
60-64   CHF 0   CHF 0     CHF X      CHF X      CHF ...
65      CHF ... CHF ...   CHF X      CHF ...    CHF ...
70      CHF ... CHF ...   CHF X      CHF ...    CHF ...
75      CHF ... CHF ...   CHF X      CHF ...    CHF ...
80      CHF ... CHF ...   CHF X      CHF ...    CHF ...
85      CHF ... CHF ...   CHF X      CHF ...    CHF ...
90      CHF ... CHF ...   CHF X      CHF ...    CHF ...
95      CHF ... CHF ...   CHF X      CHF ...    CHF ...
```

Nach Phase 3: Entnahmestrategie, Kapitalverzehr-Modell und Entnahme-Reihenfolge zur Bestaetigung.

---

### Phase 4 — Massnahmenplan & Sparluecke

Ziel: Konkreten Fahrplan erstellen, um die Rentenluecke zu schliessen und die Pensionierung vorzubereiten.

**4.1 Sparluecke berechnen:**

```
SPARLUECKE — WAS FEHLT?
=========================
Benoetigtes Kapital bei Pensionierung:   CHF ...
Projiziertes verfuegbares Kapital:       CHF ...
─────────────────────────────────────────────────
SPARLUECKE:                              CHF ...

Notwendige zusaetzliche Sparrate:
  Bei ... Jahren bis Pensionierung
  und ...% Rendite (konservativ):        CHF .../Monat
  und ...% Rendite (moderat):            CHF .../Monat
  und ...% Rendite (optimistisch):       CHF .../Monat

Aktuelle Sparrate:                       CHF .../Monat
Differenz:                               CHF .../Monat
```

**4.2 Massnahmen-Katalog:**

Pruefe systematisch alle Hebel, um die Luecke zu schliessen:

| # | Massnahme | Wirkung | Zeithorizont | Prioritaet |
|---|-----------|---------|-------------|-----------|
| 1 | Saeule 3a maximieren | CHF 7'258/Jahr (steuerbefreit) | Sofort | Sehr hoch |
| 2 | PK-Einkauf staffeln | CHF .../Jahr (steuerlich absetzbar) | Sofort - 3+ Jahre vor Pension | Hoch |
| 3 | Sparrate erhoehen | CHF .../Monat zusaetzlich | Sofort | Hoch |
| 4 | Depot-Sparplan (freies Vermoegen) | CHF .../Monat | Sofort | Mittel-Hoch |
| 5 | Ausgaben optimieren | CHF .../Monat Einsparung | Sofort | Mittel |
| 6 | Erwerbstaetigkeit ueber 65 | Zusaetzliche Beitragsjahre + Einkommen | Langfristig | Situativ |
| 7 | Teilpensionierung statt Vollpension | Laengeres Einkommen, tieferer Kapitalbedarf | Langfristig | Situativ |
| 8 | Pensionierungsalter anpassen | 1 Jahr spaeter → deutlich weniger Kapital noetig | Langfristig | Situativ |
| 9 | Zieleinkommen reduzieren | Weniger Luecke bei tieferen Anspruechen | Mittelfristig | Situativ |
| 10 | Hypothek amortisieren (vor Pension) | Tiefere Wohnkosten im Ruhestand | Mittelfristig | Hoch |

**4.3 PK-Einkauf-Potenzial:**

```
PK-EINKAUF — OPTIMIERUNG
===========================
Einkaufspotenzial (laut PK-Ausweis):   CHF ...
Empfohlene Staffelung:
  Jahr ....:  CHF ... (Ersparnis: CHF ...)
  Jahr ....:  CHF ... (Ersparnis: CHF ...)
  Jahr ....:  CHF ... (Ersparnis: CHF ...)
  ──────────────────────────────────────────
  TOTAL:      CHF ... (Ersparnis: CHF ...)

ACHTUNG: 3-Jahres-Sperrfrist beachten!
  → Letzter Einkauf spaetestens 3 Jahre vor Kapitalbezug
  → Nicht im selben Jahr wie 3a-Bezug oder PK-Kapitalbezug
```

**4.4 3a-Optimierung:**

```
3a-OPTIMIERUNG
================
Aktuelle Situation:
  Konten:                  ... Stueck
  Guthaben Total:          CHF ...
  Einzahlung/Jahr:         CHF ... (Maximum: CHF 7'258)
  Wertschriften-Anteil:    ...%

Empfehlung:
  □ 3a voll einzahlen (falls nicht bereits)
  □ Auf 5 Konten aufteilen fuer Staffelung
  □ Wertschriften-Anteil erhoehen (falls >10 Jahre bis Bezug)
  □ Ab 5 Jahre vor Bezug: schrittweise Aktienanteil senken
  □ Bezugsstaffelung planen (1 Konto/Jahr ab Alter 60)
```

**4.5 Ausgabenreduktion im Alter:**

Typische Aenderungen im Ruhestand:

| Kategorie | Erwerbsphase | Ruhestand | Aenderung |
|-----------|-------------|-----------|-----------|
| Berufsauslagen | CHF ... | CHF 0 | -100% |
| Pendlerkosten | CHF ... | CHF 0 | -100% |
| Sozialabgaben (AHV/BVG) | CHF ... | CHF ... (AHV Nichterwerbstaetige) | -80-90% |
| Steuern | CHF ... | CHF ... (tiefer) | -30-50% |
| Krankenkasse | CHF ... | CHF ... (ev. hoeher) | 0-10% |
| Wohnen | CHF ... | CHF ... (ev. Downsizing) | 0-30% |
| Freizeit/Reisen | CHF ... | CHF ... (ev. hoeher) | +20-50% |

Faustregel: Ausgaben im Ruhestand = 70-80% der Erwerbsphase (ohne Sparen + Vorsorge).

**4.6 Fahrplan mit Prioritaeten:**

```
FAHRPLAN PENSIONSVORBEREITUNG
================================

SOFORT (dieses Jahr):
  □ 3a maximieren: CHF .../Jahr
  □ PK-Einkauf Tranche 1: CHF ...
  □ Sparrate erhoehen auf CHF .../Monat
  □ Depot-Sparplan einrichten: CHF .../Monat

KURZFRISTIG (1-3 Jahre):
  □ PK-Einkauf Tranchen 2-3: CHF .../Jahr
  □ 3a-Konten aufstocken (auf 5 Konten)
  □ Hypothekenstrategie klaren (Amortisation/Indirekt)
  □ Steuerdomizil pruefen

MITTELFRISTIG (3-5 Jahre vor Pension):
  □ Letzten PK-Einkauf taetigen (3 Jahre vor Kapitalbezug!)
  □ Rente vs. Kapital definitiv entscheiden
  □ 3a-Bezugsstaffelung starten
  □ AHV-Vorbezug oder Aufschub entscheiden
  □ Ueberbrueckungsrente klaeren

UNMITTELBAR VOR PENSION (1-2 Jahre):
  □ PK informieren (Kuendigungsfristen, Formulare)
  □ AHV-Anmeldung (6 Monate vorher)
  □ Budget fuer Ruhestand finalisieren
  □ Versicherungsschutz pruefen (UVG/KTG faellt weg)
  □ Steuerplanung letztes Erwerbsjahr
```

**4.7 Arbeiten ueber 65 — Optionen:**

| Option | Beschreibung | Finanzieller Effekt |
|--------|-------------|-------------------|
| Vollzeit weiter | Normales Arbeitsverhaeltnis, kein AHV-Bezug | AHV-Aufschub-Zuschlag, weiter PK-Beitraege, weiter Sparen |
| Teilzeit (Reduzierung) | Z.B. 60% ab 63, 40% ab 64 | Teilweise Ueberbrueckung, laengere Erwerbsphase |
| Beratung/Consulting | Selbstaendig nach Pensionierung | Zusatzeinkommen, AHV-Beitraege (Freibetrag CHF 1'400/Mt) |
| Ehrenamt + Teilzeit | Sinnstiftend + kleines Einkommen | Psychologisch wertvoll, kleiner finanzieller Beitrag |

Nach Phase 4: Massnahmenplan und Fahrplan zur Bestaetigung.

---

### Phase 5 — Pensions-Blueprint Ausgabe

Erstelle zwei Ausgabedokumente:

#### 5.1 Markdown-Bericht

Speichere als `pension-blueprint-{name}-{datum}.md`:

```markdown
# Pensions-Blueprint — {Name}
*Erstellt am {Datum}*

## Disclaimer
Dieser Bericht stellt KEINE Anlageberatung und KEINE verbindliche Rentenplanung dar.
Alle Projektionen sind grobe Schaetzungen basierend auf Annahmen (Rendite, Inflation,
Lebenserwartung). AHV-Renten, Umwandlungssaetze und Steuergesetze koennen sich aendern.
Fuer verbindliche Rentenplanung eine Fachperson (Finanzplaner, Vorsorgeberater) beiziehen.

## 1. Ausgangslage

### Persoenliche Daten
| Feld | Wert |
|------|------|
| Alter | ... |
| Pensionierungsziel | Alter ... |
| Zivilstand | ... |
| Kanton | ... |
| Bruttoeinkommen | CHF ... |

### Vorsorge-Status
| Gefaess | Guthaben (aktuell) | Projektion (bei Pension) |
|---------|--------------------|-------------------------|
| AHV-Rente | — | CHF .../Monat |
| PK | CHF ... | CHF ... |
| Saeule 3a | CHF ... | CHF ... |
| Freies Vermoegen | CHF ... | CHF ... |
| **TOTAL** | **CHF ...** | **CHF ...** |

### Zieleinkommen
CHF .../Monat = CHF .../Jahr

## 2. Renten-Projektion & Rentenluecke

### Erwartete Renten
| Quelle | Monatlich | Jaehrlich |
|--------|----------|----------|
| AHV | CHF ... | CHF ... |
| PK-Rente | CHF ... | CHF ... |
| **Total Renten** | **CHF ...** | **CHF ...** |
| **Rentenluecke** | **CHF ...** | **CHF ...** |

### Szenarien-Vergleich
| Szenario | Alter | Renten/Mt | Luecke/Mt | Kapital noetig |
|----------|-------|----------|----------|---------------|
| Frueh -2 | ... | CHF ... | CHF ... | CHF ... |
| Ordentlich | 65 | CHF ... | CHF ... | CHF ... |
| Teilpension | ... | CHF ... | CHF ... | CHF ... |
| Spaeter +1 | 66 | CHF ... | CHF ... | CHF ... |

## 3. Entnahmestrategie

### Gewaehlte Strategie
- Entnahmerate: ...%
- Strategie: [4%-Regel / Dynamisch / ...]
- Zeithorizont: Bis Alter ...
- Entnahme-Reihenfolge: {Sequencing-Plan}

### Kapitalverzehr-Prognose
| Alter | Renten | Entnahme | Total/Mt | Kapital (Rest) |
|-------|--------|---------|---------|---------------|
| ... | CHF ... | CHF ... | CHF ... | CHF ... |

## 4. Massnahmenplan

### Sparluecke
| Position | Betrag |
|----------|--------|
| Benoetigtes Kapital | CHF ... |
| Projiziertes Kapital | CHF ... |
| **Sparluecke** | **CHF ...** |
| Noetige Sparrate/Monat | CHF ... |

### Massnahmen (priorisiert)
| # | Massnahme | Wirkung | Zeithorizont | Prioritaet |
|---|-----------|---------|-------------|-----------|
| 1 | ... | CHF ... | Sofort | Hoch |
| 2 | ... | CHF ... | ... | ... |

### Fahrplan
{Chronologischer Fahrplan mit allen Massnahmen}

## 5. Steueroptimierung

### 3a-Bezugsstaffelung
| Konto | Guthaben | Bezugsjahr | Alter |
|-------|----------|-----------|-------|
| ... | CHF ... | ... | ... |

### Rente vs. Kapital — Empfehlung
{Analyse und Empfehlung}

## 6. Annahmen & Risiken

### Verwendete Annahmen
| Parameter | Wert |
|-----------|------|
| Rendite (real) | ...% |
| Inflation | ...% |
| Lebenserwartung | Alter ... |
| AHV-Rente | CHF .../Monat |
| Umwandlungssatz PK | ...% |

### Risiken
- Langlebigkeitsrisiko: Kapital aufgebraucht vor Lebensende
- Marktrisiko: Schlechte Renditen in den ersten Bezugsjahren (Sequence-of-Returns-Risk)
- Inflationsrisiko: PK-Rente nicht inflationsgeschuetzt
- Gesetzesaenderungen: AHV-Reform, UWS-Senkung
- Gesundheitsrisiko: Hoehere Pflegekosten im hohen Alter

### Naechster Review
{Datum + 1 Jahr} oder frueher bei:
- Jobwechsel, Lohnaenderung >20%
- Heirat / Scheidung
- PK-Wechsel / Umwandlungssatz-Aenderung
- AHV-Reform
- Gesundheitsaenderung
- 5 Jahre vor geplantem Pensionierungsalter
```

#### 5.2 JSON-Export

Speichere als `pension-blueprint-{name}-{datum}.json`:

```json
{
  "meta": {
    "erstellt": "YYYY-MM-DD",
    "version": "1.0",
    "waehrung": "CHF",
    "land": "CH",
    "typ": "pension-blueprint"
  },
  "person": {
    "alter": 0,
    "pensionierungsziel_alter": 65,
    "zivilstand": "...",
    "partner_alter": null,
    "kanton": "...",
    "gemeinde": "...",
    "bruttoeinkommen": 0,
    "aktuelle_ausgaben_monat": 0,
    "gesundheitszustand": "gut"
  },
  "zieleinkommen": {
    "monatlich": 0,
    "jaehrlich": 0,
    "methode": "prozent|budget|wunsch",
    "prozent_von_ausgaben": 80
  },
  "vorsorge_aktuell": {
    "ahv": {
      "geschaetzte_rente_monat": 0,
      "beitragsjahre": 0,
      "luecken": false,
      "vorbezug_geplant": false
    },
    "pk": {
      "altersguthaben": 0,
      "projiziert_bei_pension": 0,
      "umwandlungssatz": 0,
      "ueberbrueckungsrente_moeglich": false,
      "einkaufspotenzial": 0
    },
    "saule_3a": {
      "anzahl_konten": 0,
      "guthaben_total": 0,
      "einzahlung_jahr": 0,
      "wertschriften": false,
      "projiziert_bei_pension": 0
    },
    "freies_vermoegen": {
      "betrag": 0,
      "projiziert_bei_pension": 0
    },
    "freizuegigkeit": {
      "guthaben": 0
    },
    "hypothek_restschuld": 0,
    "total_vorsorge_aktuell": 0,
    "total_vorsorge_projiziert": 0
  },
  "rentenluecke": {
    "ahv_rente_monat": 0,
    "pk_rente_monat": 0,
    "total_renten_monat": 0,
    "zieleinkommen_monat": 0,
    "luecke_monat": 0,
    "luecke_jahr": 0,
    "benoetigtes_kapital_4pct": 0,
    "verfuegbares_kapital": 0,
    "deckungsgrad_pct": 0
  },
  "szenarien": [
    {
      "name": "ordentlich",
      "pensionierungsalter": 65,
      "ahv_rente_monat": 0,
      "pk_rente_monat": 0,
      "luecke_monat": 0,
      "kapital_noetig": 0,
      "deckungsgrad_pct": 0
    }
  ],
  "entnahmestrategie": {
    "rate_pct": 4.0,
    "strategie": "4pct_regel|dynamisch|floor_ceiling|kapitalverzehr|bucket",
    "zeithorizont_alter": 95,
    "entnahme_reihenfolge": [
      "ueberbrueckungsrente",
      "freies_vermoegen",
      "saule_3a_gestaffelt",
      "pk_kapital",
      "ahv",
      "pk_rente",
      "depot"
    ],
    "entnahme_szenarien": [
      {
        "alter": 65,
        "renten_monat": 0,
        "entnahme_monat": 0,
        "total_monat": 0,
        "kapital_rest": 0
      }
    ]
  },
  "kapitalverzehr": {
    "startkapital": 0,
    "entnahme_jahr": 0,
    "rendite_annahme_pct": 0,
    "inflation_pct": 0,
    "kapital_reicht_bis_alter": 0
  },
  "massnahmenplan": {
    "sparluecke": {
      "benoetigtes_kapital": 0,
      "projiziertes_kapital": 0,
      "luecke": 0,
      "noetige_sparrate_monat": 0
    },
    "massnahmen": [
      {
        "name": "...",
        "wirkung": 0,
        "zeithorizont": "sofort|kurzfristig|mittelfristig|langfristig",
        "prioritaet": "sehr_hoch|hoch|mittel|tief|situativ"
      }
    ],
    "pk_einkauf_plan": [
      {"jahr": 0, "betrag": 0, "steuerersparnis": 0}
    ],
    "saule_3a_staffelung": [
      {"konto": 1, "guthaben": 0, "bezugsjahr": 0, "alter": 0}
    ]
  },
  "steueroptimierung": {
    "rente_vs_kapital": "rente|kapital|mix",
    "rente_vs_kapital_empfehlung": "...",
    "staffelung_geplant": true,
    "umzug_empfohlen": false
  },
  "annahmen": {
    "rendite_real_pct": 3.0,
    "inflation_pct": 1.5,
    "lebenserwartung_alter": 95,
    "ahv_anpassung": "mischindex",
    "pk_verzinsung_pct": 1.5
  },
  "naechste_schritte": [
    {"schritt": "...", "prioritaet": "hoch|mittel|tief", "termin": "..."}
  ],
  "naechster_review": "YYYY-MM-DD"
}
```

Speichere beide Dateien im aktuellen Workspace-Verzeichnis.

---

## Berechnungshilfen

### AHV-Rente schaetzen (vereinfacht)

```
WENN Beitragsjahre = Vollständig (44/43 Jahre)
  UND Durchschnitts-Einkommen >= CHF 88'200 → Max. Rente CHF 2'450/Monat
  UND Durchschnitts-Einkommen ca. CHF 44'100 → Mittlere Rente ca. CHF 1'837/Monat
  UND Durchschnitts-Einkommen <= CHF 15'120 → Min. Rente CHF 1'225/Monat
WENN Lueckenjahre vorhanden
  → Kuerzung ca. 2.3% pro fehlendes Beitragsjahr
WENN Ehepaar
  → Plafonierung: Maximum beider Renten = 150% der Maximalrente = CHF 3'675/Monat
WENN Vorbezug
  → Kuerzung 6.8% pro Jahr (max. 2 Jahre)
WENN Aufschub
  → Zuschlag 5.2% (1 Jahr) bis 31.5% (5 Jahre)
```

### PK-Rente berechnen

```
Projiziertes Altersguthaben = Aktuelles Guthaben
  + Summe(kuenftige Altersgutschriften pro Jahr)
  + Summe(Zinsertrag pro Jahr)
  + Geplante Einkauefe

PK-Rente/Jahr = Projiziertes Altersguthaben x Umwandlungssatz
PK-Rente/Monat = PK-Rente/Jahr / 12

Altersgutschriften (BVG-Minimum):
  25-34: 7% des versicherten Lohns
  35-44: 10% des versicherten Lohns
  45-54: 15% des versicherten Lohns
  55-65: 18% des versicherten Lohns

Versicherter Lohn = Bruttolohn - Koordinationsabzug (CHF 26'460)
  Minimum: CHF 3'780
  Maximum: CHF 64'260 (CHF 90'720 - CHF 26'460)
```

### Kapitalverzehr-Formel

```
Kapitalreichweite in Jahren:
  n = -ln(1 - (K * (r - i)) / E) / ln(1 + r - i)

  K = Startkapital
  r = Nominale Rendite (nach Kosten)
  i = Inflation
  E = Jaehrliche Entnahme (nominal, im 1. Jahr)

Vereinfacht (ohne Inflation):
  n = -ln(1 - K * r / E) / ln(1 + r)

Benoetigtes Kapital fuer X Jahre:
  K = E * (1 - (1 + r - i)^(-n)) / (r - i)
```

---

## Wichtige Hinweise

- **Keine Anlageberatung:** Weise den Nutzer zu Beginn und im Bericht darauf hin, dass dieser Skill keine professionelle Renten- oder Anlageberatung ersetzt. Projektionen sind grobe Schaetzungen.
- **Annahmen transparent machen:** Jede Projektion basiert auf Annahmen (Rendite, Inflation, Lebenserwartung, Umwandlungssatz). Diese muessen klar benannt und als unsicher gekennzeichnet werden.
- **Sequence-of-Returns-Risk:** Schlechte Renditen in den ersten Entnahme-Jahren sind das groesste Risiko. Darauf hinweisen und durch Bucket-Strategie oder Cash-Puffer adressieren.
- **Langlebigkeitsrisiko:** Nicht bei Alter 85 aufhoeren zu rechnen. Modelliere bis 90, 95 und 100. Wer heute 65 wird, hat eine Lebenserwartung von 85+ (Maenner) / 88+ (Frauen), mit erheblicher Streuung.
- **3-Jahres-Sperrfrist:** PK-Einkauf blockiert Kapitalbezug fuer 3 Jahre. Diese Regel ist kritisch und muss immer erwaehnt werden.
- **AHV-Beitraege als Nichterwerbstaetige/r:** Wer vor 65 in Pension geht, MUSS weiterhin AHV-Beitraege zahlen. Hoehe abhaengig von Vermoegen und Renteneinkommen. Kann CHF 500 bis CHF 25'000+/Jahr betragen!
- **Companion Skills:** Empfehle tax-retirement-structuring fuer die Steueroptimierung, scenario-stress-test fuer die Validierung unter Extremszenarien, asset-allocation fuer die Portfolio-Zusammensetzung in der Entnahmephase.
- **Ehepaare:** AHV-Splitting, Plafonierung, gemeinsame Steuerveranlagung, koordinierte 3a-Bezuege — alles beruecksichtigen.
- **Teilpensionierung:** Immer als Alternative pruefen. Oft finanziell und psychologisch vorteilhaft (sanfter Uebergang).
- **Iterativ:** Der Nutzer kann jederzeit zurueckspringen und Angaben korrigieren.
- **Laenderanpassung:** Bei Nutzern ausserhalb der Schweiz: Rentensystem, Entnahmestrategien und Steuern anpassen (z.B. Deutschland: GRV, bAV, Riester; Oesterreich: ASVG).
- **Datenschutz:** Alle Daten bleiben lokal. Es werden keine Daten an externe Dienste gesendet.
- **Aktualitaet:** AHV-Renten, Umwandlungssaetze, 3a-Limiten und Steuergesetze aendern sich. Richtwerte basieren auf Stand 2025/2026. Den Nutzer darauf hinweisen, aktuelle Werte zu pruefen.
- **Produktneutralitaet:** Keine Empfehlung fuer spezifische Anbieter von Vorsorgeloesungen, Finanzplanern oder Beratern.
