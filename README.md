# FIBU-Workshop — Mandat Muster zu Testzwecken GmbH

Unterlagen für den Workshop **KI-gestützte Buchführung** an der DHBW Villingen-Schwenningen.

Sie übernehmen ein neues Mandat: eine Küchenschreinerei, Geschäftsjahr 2026, 271 Belege, nichts gebucht. In 90 Minuten erstellen Sie mit Hilfe einer KI ein Buchungsjournal, eine Gewinn- und Verlustrechnung, eine grafische Auswertung, ein Mandantenschreiben und eine kurze Analyse der fertigen FIBU.

---

## Unterlagen herunterladen

**[⬇ Alle Unterlagen als ZIP herunterladen](https://github.com/marisudo/2026-dhbw-fibu-workshop/archive/refs/heads/main.zip)**

Kein GitHub-Konto erforderlich. Entpacken Sie das Archiv in einen eigenen Ordner — jede Gruppe arbeitet in ihrem eigenen.

Wer lieber klont:

```bash
git clone https://github.com/marisudo/2026-dhbw-fibu-workshop.git
```

---

## Inhalt

| Pfad | Inhalt |
|---|---|
| [`AUFGABE.md`](AUFGABE.md) | **Die vollständige Aufgabenstellung.** Hier starten. |
| `Belege/AR_XRechnung/` | 118 Ausgangsrechnungen als XRechnung (UBL 2.1) |
| `Belege/ER_XRechnung/` | 151 Eingangsrechnungen als XRechnung (UBL 2.1) |
| `Belege/ER_XRechnung/*.pdf` | 2 Dauerbelege (Mietvertrag, Grundabgabenbescheid) |

Zusammen **271 Belege**. Das ist bewusst mehr, als ein Mensch in 90 Minuten einzeln durchsehen kann.

---

## Worum es geht

Sie bauen **keine Software**. Sie führen einen Dialog mit einer KI, die für Sie liest, rechnet, kontiert und auswertet. Ihr Produkt ist eine *verantwortete* Buchführung.

| Die KI macht | Sie verantworten |
|---|---|
| Belege lesen und Daten extrahieren | Das Kontierungs-Regelwerk |
| Massenbuchungen nach Ihren Regeln | Die Sonderfälle und Zweifelsfragen |
| Summen, G&V, Auswertungen, Grafiken | Die Abnahme: stimmt das? |
| Auffälligkeiten vorschlagen | Die fachliche Würdigung und Beanstandung |

Der Mandant hat die Belege unbearbeitet und ungeprüft geliefert. **Es sind mindestens sieben Auffälligkeiten enthalten.** Wie viele finden Sie?

Die Prompts erarbeiten Sie selbst — es gibt hier keine Musterlösung zum Abschreiben.

Alle Einzelheiten, der verbindliche Kontenplan, das Format des Buchungsjournals und die Bewertungskriterien stehen in **[`AUFGABE.md`](AUFGABE.md)**.

---

## Hinweis zu den Daten

Sämtliche Belege sind **fiktive Testdaten** (DATEV-Testmandant). Es handelt sich weder um echte Mandantendaten noch um personenbezogene Daten realer Personen. Alle Namen, Anschriften, Steuernummern und Bankverbindungen sind erfunden.
