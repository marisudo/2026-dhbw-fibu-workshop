# Mandat Muster zu Testzwecken GmbH — Buchführung 2026

**Workshop DHBW Villingen-Schwenningen · Bearbeitungszeit 90 Minuten · Gruppen à 4 Personen**

---

## 1. Die Ausgangslage

Sie arbeiten in einer Steuerkanzlei. Heute Morgen ist ein neues Mandat hereingekommen:

> **Muster zu Testzwecken GmbH**
> Musterhobelweg 5, 90451 Nürnberg
> USt-IdNr. DE 815000010 · Steuernummer 24112345678
> Bankverbindung: DE40 7607 0012 0320 9707 49 (Deutsche Bank)
> Geschäftszweig: Küchen- und Möbelschreinerei
> Rechtsform: GmbH · Geschäftsjahr = Kalenderjahr

Der Mandant hat bisher **nichts** gebucht. Er hat uns kommentarlos einen Ordner mit seinen Belegen des Jahres 2026 übergeben und erwartet bis heute Mittag eine erste Auswertung.

Der Mandant ist buchführungspflichtig (§ 238 HGB, Kapitalgesellschaft). Er versteuert nach vereinbarten Entgelten (**Soll-Versteuerung**) und ist zum vollen Vorsteuerabzug berechtigt.

### Was im Ordner liegt

| Ordner | Inhalt | Anzahl |
|---|---|---|
| `Belege/AR_XRechnung/` | Ausgangsrechnungen als XRechnung (UBL 2.1 / XML) | 118 |
| `Belege/ER_XRechnung/` | Eingangsrechnungen als XRechnung (UBL 2.1 / XML) | 151 |
| `Belege/ER_XRechnung/` | Zwei Dauerbelege als PDF | 2 |

**Zusammen 271 Belege.** Das ist bewusst mehr, als ein Mensch in 90 Minuten einzeln durchsehen kann. Genau darum geht es.

---

## 2. Ihr Auftrag

Sie erstellen für dieses Mandat mit Hilfe einer KI (Claude Code oder Codex):

1. **Ein vollständiges Buchungsjournal** — jeder Geschäftsvorfall kontiert, jede Buchung begründet.
2. **Eine Gewinn- und Verlustrechnung** für 2026.
3. **Eine grafische Auswertung** der Zahlen, die Sie einem Mandanten vorlegen können.
4. **Ein Mandantenschreiben** mit allen Auffälligkeiten, Beanstandungen und Rückfragen.
5. **Eine kurze Analyse der fertigen FIBU**, die Ihre Prüfungen, das vorläufige Ergebnis und seine Grenzen erläutert.

Am Ende präsentiert jede Gruppe **5 Minuten** ihre Zahlen.

> ### ⚠ Wichtiger Hinweis zum Belegbestand
> Der Mandant hat die Belege **unbearbeitet und ungeprüft** geliefert. Erfahrungsgemäß enthalten solche Bestände formelle und materielle Mängel — fehlerhafte Belege, zweifelhafte Sachverhalte, Vorgänge, die nicht so gebucht werden dürfen, wie sie auf den ersten Blick aussehen.
>
> **Wir haben in diesem Bestand mindestens sieben Auffälligkeiten identifiziert.** Wie viele finden Sie?
>
> Ein Beleg, den Sie ungeprüft durchbuchen, ist ein Fehler in Ihrer Buchführung — nicht im Beleg.

---

## 3. Die eigentliche Übung: Arbeitsteilung mit der KI

**Sie bauen keine Software.** Sie führen einen Dialog mit einer KI, die für Sie liest, rechnet, kontiert und auswertet. Dass dabei im Hintergrund Skripte entstehen, ist Werkzeug — nicht Ihr Produkt.

Ihr Produkt ist eine **verantwortete Buchführung**. Die Rollenverteilung, die Sie heute üben, ist die Rollenverteilung Ihres Berufsalltags in fünf Jahren:

| Die KI macht | Sie verantworten |
|---|---|
| Belege lesen und Daten extrahieren | Das Kontierungs-Regelwerk |
| Massenbuchungen nach Ihren Regeln | Die Sonderfälle und Zweifelsfragen |
| Summen, G&V, Auswertungen, Grafiken | Die Abnahme: stimmt das? |
| Auffälligkeiten vorschlagen | Die fachliche Würdigung und Beanstandung |

### Was Sie dabei erwartet

Die KI wird **plausibel klingende Fehler** machen. Sie wird Konten erfinden, Sachverhalte übersehen, Zahlen behaupten, die sie nicht geprüft hat, und Ihnen bei Nachfrage selbstbewusst zustimmen. Das ist kein Defekt — das ist der Grund, warum es Sie noch gibt.

**Vier Arbeitsprinzipien, die sich bewährt haben:**

1. **Erst erkunden, dann buchen.** Lassen Sie sich den Bestand beschreiben, bevor Sie eine einzige Buchung erzeugen. Wie viele Belege? Welche Steuersätze? Welcher Zeitraum? Welche Beträge?
2. **Das Regelwerk zuerst — schriftlich.** Legen Sie fest, welcher Sachverhalt auf welches Konto geht, *bevor* Sie 271 Belege durchlaufen lassen. Sonst korrigieren Sie hinterher 271 Buchungen.
3. **Stichproben ziehen und selbst nachrechnen.** Nehmen Sie drei Belege, öffnen Sie sie, rechnen Sie die Buchung von Hand nach. Stimmt sie nicht, stimmt das Regelwerk nicht.
4. **Bei Widersprüchen: fragen, nicht raten.** Was Sie nicht klären können, gehört ins Mandantenschreiben — nicht in eine erfundene Buchung.

**Die Prompts erarbeiten Sie selbst.** Es gibt hier keine Musterlösung zum Abschreiben. Wie Sie mit der KI sprechen, ist Teil der Prüfungsleistung.

### Organisation in der Gruppe

Arbeiten Sie an **einem** Rechner mit **einem** gemeinsamen Arbeitsordner. Eine Person sitzt am Steuer („Pilot"), die anderen lesen mit, widersprechen und prüfen.

**Wechseln Sie den Piloten alle 15 Minuten.** Jede Person soll heute selbst mit der KI gesprochen haben.

Bewährte Rollen für die vier Plätze:

| Rolle | Verantwortung |
|---|---|
| **Kontierer** | Regelwerk, Kontenzuordnung, Buchungssätze |
| **Prüfer** | Stichproben, Abstimmung, Soll = Haben, Plausibilität |
| **Auswerter** | G&V, Kennzahlen, grafische Darstellung und FIBU-Analyse |
| **Berater** | Auffälligkeiten, Mandantenschreiben, Präsentation |

---

## 4. Verbindliche Vorgaben

Damit die drei Gruppen am Ende vergleichbare Zahlen präsentieren, gelten folgende Vorgaben für alle.

### 4.1 Kontenplan (verbindlich)

Angelehnt an SKR03. Weicht im Detail möglicherweise von Ihrer Kanzleipraxis ab — das ist gewollt, damit alle Gruppen identisch buchen.

| Konto | Bezeichnung |
|---|---|
| **Bestandskonten** | |
| 0480 | Geringwertige Wirtschaftsgüter |
| 0490 | Sonstige Betriebs- und Geschäftsausstattung |
| 0800 | Gezeichnetes Kapital |
| 1000 | Kasse |
| 1200 | Bank |
| 1400 | Forderungen aus Lieferungen und Leistungen |
| 1500 | Sonstige Vermögensgegenstände |
| 1576 | Abziehbare Vorsteuer 19 % |
| 1600 | Verbindlichkeiten aus Lieferungen und Leistungen |
| 1776 | Umsatzsteuer 19 % |
| **Aufwand** | |
| 3400 | Wareneingang / Fertigungsmaterial 19 % Vorsteuer |
| 4210 | Miete (unbewegliche Wirtschaftsgüter) |
| 4340 | Sonstige Betriebssteuern |
| 4530 | Laufende Kfz-Betriebskosten |
| 4830 | Abschreibungen auf Sachanlagen |
| 4930 | Bürobedarf |
| 4980 | Sonstige betriebliche Aufwendungen |
| **Ertrag** | |
| 8400 | Erlöse 19 % USt |

Brauchen Sie ein weiteres Konto, legen Sie es an — und **dokumentieren Sie im Mandantenschreiben, welches und warum**.

### 4.2 Format des Buchungsjournals (verbindlich)

Datei `journal.csv`, Semikolon-getrennt, UTF-8. **Eine Zeile je Kontobewegung**, mehrere Zeilen bilden über die `buchung_id` einen Buchungssatz:

```
buchung_id;datum;belegnr;belegdatei;konto;kontobezeichnung;soll;haben;buchungstext;regel_id;begruendung;status
```

| Feld | Bedeutung |
|---|---|
| `buchung_id` | Fortlaufend, gruppiert die Zeilen eines Buchungssatzes |
| `datum` | Belegdatum, `JJJJ-MM-TT` |
| `belegnr` | Rechnungsnummer laut Beleg |
| `belegdatei` | Dateiname — **die Brücke zum Beleg, Pflichtfeld** |
| `konto` / `kontobezeichnung` | Aus dem Kontenplan oben |
| `soll` / `haben` | Betrag in EUR, jeweils nur eines der beiden Felder gefüllt |
| `buchungstext` | Aussagekräftig, nicht „Rechnung" |
| `regel_id` | Verweis auf Ihr Regelwerk, z. B. `AR-19` |
| `begruendung` | **Warum genau so?** Bei Standardfällen kurz, bei Sonderfällen mit Rechtsnorm |
| `status` | `gebucht` · `geklaert` · `offen` · `beanstandet` |

Beispiel für einen Buchungssatz aus drei Zeilen:

```
buchung_id;datum;belegnr;belegdatei;konto;kontobezeichnung;soll;haben;buchungstext;regel_id;begruendung;status
1;2026-01-03;20JJ03046;Invoice_549060_UBL.xml;1400;Forderungen aLuL;375,50;;Rg 20JJ03046 Laubangermuster;AR-19;Ausgangsrechnung 19% USt, Soll-Versteuerung;gebucht
1;2026-01-03;20JJ03046;Invoice_549060_UBL.xml;8400;Erlöse 19% USt;;315,55;Rg 20JJ03046 Laubangermuster;AR-19;Nettoentgelt lt. Beleg;gebucht
1;2026-01-03;20JJ03046;Invoice_549060_UBL.xml;1776;Umsatzsteuer 19%;;59,95;Rg 20JJ03046 Laubangermuster;AR-19;USt lt. Beleg;gebucht
```

**Jede Buchung muss auf ihren Beleg zurückführbar sein.** Das ist keine Formalie, das ist § 145 ff. AO und GoBD: Belegprinzip, Nachvollziehbarkeit, Journalfunktion. Eine Buchung ohne Beleg und ohne Begründung ist in einer Betriebsprüfung wertlos.

### 4.3 Diese acht Zahlen meldet jede Gruppe

Legen Sie diese Werte in einer Datei `kennzahlen.md` ab und nennen Sie sie in der Präsentation:

| # | Größe |
|---|---|
| 1 | Anzahl verarbeiteter Belege / davon gebucht / davon beanstandet |
| 2 | Umsatzerlöse (Konto 8400) |
| 3 | Wareneingang / Fertigungsmaterial (Konto 3400) |
| 4 | Summe abziehbare Vorsteuer (Konto 1576) |
| 5 | Summe Umsatzsteuer (Konto 1776) |
| 6 | Umsatzsteuer-Zahllast 2026 |
| 7 | Vorläufiges Ergebnis (Erträge ./. Aufwendungen) |
| 8 | Anzahl gefundener Auffälligkeiten |

### 4.4 Technische Leitplanken

- **Keine Installation von Paketen, kein Build-Prozess.** Sie haben 90 Minuten.
- **Die grafische Auswertung ist eine einzelne HTML-Datei** (`auswertung.html`), die per Doppelklick im Browser aufgeht. Diagramme als reines SVG/CSS — **keine externen Bibliotheken, keine CDN-Links**. Das WLAN ist nicht Ihr Freund.
- Alle Ergebnisdateien liegen flach in Ihrem Gruppenordner.

---

## 5. Ihre Abgabe

Sechs Pflichtdateien und eine empfohlene Datei im Gruppenordner.

| Datei | Inhalt | Priorität |
|---|---|---|
| `journal.csv` | Buchungsjournal im Format aus 4.2 | **Pflicht** |
| `gewinn-und-verlust.md` | G&V 2026, gegliedert nach § 275 Abs. 2 HGB (Gesamtkostenverfahren) | **Pflicht** |
| `auswertung.html` | Grafische Aufbereitung für den Mandanten | **Pflicht** |
| `mandantenschreiben.md` | Auffälligkeiten, Beanstandungen, Rückfragen | **Pflicht** |
| `kennzahlen.md` | Die acht Zahlen aus 4.3 | **Pflicht** |
| `fibu-analyse.md` | Abstimmung der fertigen FIBU, Ergebnistreiber und offene Punkte | **Pflicht** |
| `regelwerk.md` | Ihre Kontierungsregeln mit `regel_id` | Empfohlen |

### Zum Mandantenschreiben

Schreiben Sie es so, wie Sie es einem echten Mandanten schicken würden. Kein Fachjargon ohne Erklärung, keine Vorwürfe, aber auch keine Beschönigung. Für jede Auffälligkeit:

- **Was ist uns aufgefallen?** (Beleg konkret benennen)
- **Warum ist das ein Problem?** (Rechtsnorm, wenn einschlägig)
- **Was bedeutet das in Euro?** (Auswirkung beziffern, wenn möglich)
- **Was brauchen wir von Ihnen?** (konkrete Handlungsaufforderung)

### Zur FIBU-Analyse

Analysieren Sie Ihre fertige Buchführung auf etwa einer halben Seite. Belegen Sie Ihre Aussagen mit Zahlen aus dem Journal, der GuV oder den Kennzahlen.

- **Vollständigkeit und Abstimmung.** Gleichen Sie den Belegbestand mit den bearbeiteten, offenen und beanstandeten Belegen ab. Halten Sie fest, ob Soll und Haben je Buchungssatz übereinstimmen und ob GuV und Umsatzsteuer-Zahllast mit dem Journal übereinstimmen.
- **Ergebnis und Ursachen.** Erläutern Sie, welche Erlös- und Aufwandspositionen das vorläufige Ergebnis am stärksten beeinflussen und was daran auffällt.
- **Offene Punkte und Auswirkungen.** Benennen Sie fehlende Informationen oder ungeklärte Sachverhalte. Beziffern Sie deren mögliche Auswirkungen auf Ergebnis, Umsatzsteuer oder offene Posten, soweit die Belege das zulassen. Halten Sie fest, welche Angaben Sie für eine belastbarere Aussage noch brauchen.

### Zur grafischen Auswertung

Der Mandant ist Schreiner, kein Bilanzbuchhalter. Er will auf einen Blick sehen, wie sein Jahr gelaufen ist. Überlegen Sie, was **ihn** interessiert — nicht, was technisch leicht zu zeichnen ist.

---

## 6. Zeitplan

| Zeit | Phase |
|---|---|
| **0:00 – 0:10** | Briefing durch den Dozenten |
| **0:10 – 0:20** | **Sichtung.** Bestand erkunden, Regelwerk festlegen. Noch nicht buchen. |
| **0:20 – 0:50** | **Buchen.** Journal erzeugen, Stichproben prüfen, Sonderfälle klären. |
| **0:50 – 1:05** | **Auswerten.** G&V, Kennzahlen, Grafik und FIBU-Analyse. |
| **1:05 – 1:10** | **Mandantenschreiben** finalisieren, Präsentation abstimmen. |
| **1:10 – 1:30** | **Präsentationen** — 3 × 5 Minuten + Diskussion |

Ab 0:50 laufen Auswertung und Mandantenschreiben **parallel** — Sie sind zu viert.

---

## 7. Die Präsentation (5 Minuten)

Bringen Sie mit:

1. **Ihre acht Zahlen** (Abschnitt 4.3) und eine zentrale Erkenntnis aus Ihrer FIBU-Analyse
2. **Ihre Grafik** — eine Ansicht, die Sie erklären können
3. **Ihre drei wichtigsten Auffälligkeiten** — mit Auswirkung in Euro
4. **Eine Sache, bei der die KI Sie in die Irre geführt hat** — und wie Sie es gemerkt haben

### Und die Rückfrage

Der Dozent greift sich **drei beliebige Zeilen** aus Ihrem `journal.csv` und fragt: *Warum haben Sie das so gebucht?*

Wer den eigenen Buchungssatz nicht erklären kann, hat nicht gebucht, sondern zugesehen. Das ist der eigentliche Unterschied zwischen einem Steuerberater und einem Prompt.

---

## 8. Kür — nur wenn Sie früh fertig sind

Wer vor 1:05 durch ist, kann die **Bilanz zum 31.12.2026** aufstellen. Verwenden Sie diese vorgegebene Eröffnungsbilanz zum 01.01.2026:

| Aktiva | EUR | | Passiva | EUR |
|---|---:|---|---|---:|
| Bank (1200) | 40.000,00 | | Gezeichnetes Kapital (0800) | 25.000,00 |
| | | | Gewinnvortrag | 15.000,00 |
| **Summe** | **40.000,00** | | **Summe** | **40.000,00** |

Beachten Sie: Es liegen **keine Bankauszüge** vor. Sie können also nicht wissen, welche Rechnungen bezahlt wurden. Treffen Sie eine Annahme, **schreiben Sie sie auf**, und weisen Sie den Mandanten darauf hin, dass Kontoauszüge fehlen.

Eine zweite Kür-Frage, falls Sie sie sich stellen: Ihr vorläufiges Ergebnis wird deutlich negativ sein. Ist die GmbH wirklich so tief in den roten Zahlen — oder fehlt in Ihrer Rechnung etwas Wesentliches? Ein Schreiner, der Holz einkauft, hat es am 31.12. nicht zwangsläufig verbraucht.

---

## 9. Bewertung

| Kriterium | Gewicht |
|---|---|
| **Nachvollziehbarkeit** — ist jede Buchung belegt und begründet? | 30 % |
| **Fachliche Richtigkeit** — stimmen Kontierung, USt-Behandlung, G&V? | 25 % |
| **Auffälligkeiten** — wie viele gefunden, wie sauber gewürdigt? | 25 % |
| **Aufbereitung** — sind Grafik, FIBU-Analyse und Mandantenschreiben verständlich und brauchbar? | 10 % |
| **Umgang mit der KI** — geprüft und widersprochen oder durchgewinkt? | 10 % |

**Nicht bewertet wird:** wie hübsch Ihr Code ist, wie viele Belege Sie geschafft haben, wie schnell Sie waren.

**Zum Scheitern führt:** ein Journal, das Sie nicht erklären können.

---

*Viel Erfolg. Und denken Sie daran: Am Ende unterschreibt kein Sprachmodell den Jahresabschluss.*
