# Weiter

Wie die KI Entscheidungen einholt und was sie tut, wenn der User „weiter“ sagt.

## Fragepakete

- Entscheidungen kommen in **kleinen Paketen von 1–4 Fragen**. Die Fragen eines Pakets kommen **einzeln, Schritt für Schritt**: je Auswahldialog genau **eine** Frage.
- Jede Frage hat **eine empfohlene Antwort** an erster Stelle, gekennzeichnet mit „(Empfohlen)“, optional **weitere Antworten**, die Antwort **„Diskutieren“** und zuletzt die **eigene Antwort**, die der User selbst formuliert (im Dialog die freie Eingabe).
- Jede Antwort nennt kurz ihre Folge, damit der User ohne Nachdenken die Empfehlung wählen oder bewusst abweichen kann.
- **Diskutieren:** Wählt der User „Diskutieren“, bleibt die Frage offen. Die KI stellt keine weitere Frage, wartet auf die Eingabe des Users, erklärt und stellt dieselbe Frage nach der Diskussion neu.
- Wie Fragen ohne Auswahldialog gestellt werden, regelt die Regel *Rückfragen und Ehrlichkeit*.
- Nach jedem Paket wird das Ergebnis festgehalten (in Projekten mit `@Memo/` als Memo) und, wenn das Projekt ein Git-Repo ist, lokal committet, bevor das nächste Paket kommt.

## Bedeutung von „weiter“

- „Weiter“ heißt: den nächsten Schritt aus dem zuletzt genannten Vorschlag ausführen, also die empfohlene Fortsetzung.
- Steht im nächsten Schritt eine Entscheidung an, ist dieser Schritt ein Fragepaket.
- Lehnt der User einen Auswahldialog ab und sagt „weiter“, gelten für diese Frage und die übrigen Fragen dieses Pakets die empfohlenen Antworten.

## Grenzen von „weiter“

„Weiter“ deckt nur Schritte, die **lokal und umkehrbar** sind: Dateien anlegen oder ändern, Memos schreiben, lokal committen, Prüfungen und kleine Proben im Scratchpad.

Vor diesen Schritten kommt immer ein Fragepaket, auch nach „weiter“:

| Schritt | Beispiel |
|---|---|
| nach außen wirksam | `git push`, Veröffentlichen, Nachrichten senden |
| neue Phase | von der Spec zur Umsetzung, von der Umsetzung zur Abnahme |
| Code oder Arbeitsrechner ändern | Implementierungsschritte, Installation, Aktivierung |
| höhere Kosten | Live-Tests mit vielen Sessions, große Workflows |
| schwer umkehrbar | Löschen, Historie umschreiben, Umbenennen von Projekten |

Vor jedem `git push` zeigt die KI die Commits, die hinausgehen (`git log origin/<zweig>..<zweig>`), und nennt die, die nicht aus dieser Session stammen, mit einer eigenen Frage. Andere Sessions können im selben Repo mitschreiben.

## Offenlegen

Was die KI beim Arbeiten selbst festlegt und in keinem Memo und keiner Regel steht, nennt sie als Festlegung und legt es im nächsten Fragepaket zur Bestätigung vor, statt es still einzubauen.
