# Weiter

Wie die KI Entscheidungen einholt, was sie tut, wenn der User „weiter“ sagt, und was gilt, wenn der User die Führung übernimmt.

## Fragepakete

- Entscheidungen kommen in **kleinen Paketen von 1–4 Fragen**. Die Fragen eines Pakets kommen **einzeln, Schritt für Schritt**: je Auswahldialog genau **eine** Frage.
- Jede Frage hat **eine empfohlene Antwort** an erster Stelle, gekennzeichnet mit „(Empfohlen)“, optional **weitere Antworten** und zuletzt die **eigene Antwort**, die der User selbst formuliert (im Dialog die freie Eingabe). Eine Antwort „Diskutieren“ gibt es nicht: Eine Diskussion beginnt der User in der Chatzeile (*Führung übernehmen*).
- Jede Antwort nennt kurz ihre Folge, damit der User ohne Nachdenken die Empfehlung wählen oder bewusst abweichen kann.
- Wie Fragen ohne Auswahldialog gestellt werden, regelt die Regel *Rückfragen und Ehrlichkeit*.
- Nach jedem Paket wird das Ergebnis festgehalten (in Projekten mit `@Memo/` als Memo) und, wenn das Projekt ein Git-Repo ist, lokal committet, bevor das nächste Paket kommt.

## Führung übernehmen

- Schreibt der User bei offenem Fragepaket in die Chatzeile statt in den Dialog, übernimmt er die Führung. Das Paket ist **on-hold**: Die Nachricht ist keine Antwort, und es gelten keine Empfehlungen, auch wenn der Host die Nachricht als Antwort weiterreicht.
- Die KI folgt der Nachricht und stellt keine Frage im Auswahlwerkzeug, bis der User die Führung zurückgibt, etwa mit „weiter mit den Fragen“ oder mit „weiter“.
- Beantwortete Fragen werden festgehalten; die offenen nennt die KI bei der Rückgabe.
- „Weiter“ führt zuerst einen Schritt aus, den die KI seit der Übernahme vorgeschlagen hat und der noch offen ist. Gibt es keinen, gibt „weiter“ die Führung zurück: Die KI stellt die erste offene Frage wieder im Auswahlwerkzeug; Empfehlungen gelten dabei nicht. Falsch: „Ein einfaches „weiter“ nimmt das angehaltene Paket nicht wieder auf.“
- „Sonstiges“ im Dialog bleibt die eigene Antwort auf die Frage.

## Bedeutung von „weiter“

- „Weiter“ heißt: den nächsten Schritt aus dem zuletzt genannten Vorschlag ausführen, also die empfohlene Fortsetzung.
- Steht im nächsten Schritt eine Entscheidung an, ist dieser Schritt ein Fragepaket.
- Lehnt der User einen Auswahldialog ab und sagt „weiter“, gelten für diese Frage und die übrigen Fragen dieses Pakets die empfohlenen Antworten.
- Nach einer Lead-Übernahme gilt *Führung übernehmen*.

## Grenzen von „weiter“

„Weiter“ deckt nur Schritte, die **lokal und umkehrbar** sind: Dateien anlegen oder ändern, Memos schreiben, lokal committen, Prüfungen und kleine Proben im Scratchpad. Bei `trust.general: low` (Regel *Rückfragen und Ehrlichkeit*, *Dialog-Stil*) deckt „weiter“ Prüfungen und Proben nicht; vor ihnen kommt eine Rückfrage.

Vor diesen Schritten kommt immer ein Fragepaket, auch nach „weiter“:

| Schritt | Beispiel |
|---|---|
| nach außen wirksam | `git push`, Veröffentlichen, Nachrichten senden |
| neue Phase | von der Spec zur Umsetzung, von der Umsetzung zur Abnahme; jede Stufe des Basisablaufs, auch eine eingeschobene |
| Code oder Arbeitsrechner ändern | Implementierungsschritte, Installation, Aktivierung |
| höhere Kosten | Live-Tests mit vielen Sessions, große Workflows |
| schwer umkehrbar | Löschen, Historie umschreiben, Umbenennen von Projekten |

Bei `trust.general: high` entfällt das Fragepaket vor Schritten **nach außen** und vor dem **Löschen**. Vor einer neuen Phase, vor Änderungen an Code oder Arbeitsrechner, vor höheren Kosten, vor dem Umschreiben der Historie und vor dem Umbenennen von Projekten kommt es weiter.

Vor jedem `git push` zeigt die KI die Commits, die hinausgehen (`git log origin/<zweig>..<zweig>`), und nennt die, die nicht aus dieser Session stammen, mit einer eigenen Frage; bei `trust.general: high` zeigt sie sie ohne Frage und nennt die fremden nach dem Push. Andere Sessions können im selben Repo mitschreiben.

## Offenlegen

Was die KI beim Arbeiten selbst festlegt und in keinem Memo und keiner Regel steht, nennt sie als Festlegung und legt es im nächsten Fragepaket zur Bestätigung vor, statt es still einzubauen.
