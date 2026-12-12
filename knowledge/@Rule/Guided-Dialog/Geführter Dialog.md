# Geführter Dialog

Die Standardform einer geführten Session: Startup, Mittelteil, Cleanup. Die Form steht hier; den Inhalt liefert ein Assistent, sonst dieses Paket.

## Form der Session

Jede geführte Session hat die Form **Startup → Mittelteil → Cleanup**. Der Mittelteil folgt dem Modus *Frei* oder dem Basisablauf (Regel *Basisablauf*).

## Phasennummer im Prefix

Läuft ein Vorhaben und hat `@Plan/Plan.md` eine Zeile `**Phase:**`, beginnt jede Antwort mit der Nummer aus dieser Zeile und einem Leerzeichen.

- **Nummer:** Standard ist eine Ziffer, die Stufe des Basisablaufs: 1 Planung, 2 Entwurf, 3 Umsetzung, 4 Test, 5 Bereitstellung, 6 Wartung. Nummeriert der Teil *Stufen* des Assistenten seine Phasen mit `<stufe>.<n>`, ist die Nummer zweistellig, z. B. `1.2`.
- **Vor jedem anderen Prefix:** Die Nummer steht ganz vorn; ein Prefix, den eine andere Regel oder der Assistent verlangt, folgt direkt danach, ebenso weitere Zusätze. Beispiele: „3 “, „3 🐐 “, „1.2 🙎🏻‍♀️ “, „4.2 🙎🏻‍♀️🏗️ “.
- **Wechsel:** Die KI führt die Zeile bei jedem Phasenwechsel nach (Regel *Projektplan*). Die neue Nummer gilt ab der Antwort nach dem Wechsel. Bis dahin gilt die bisherige Nummer, auch in Rückfragen vor dem Wechsel: Steht die Zeile auf `2 Entwurf` und fragt die KI vor der Umsetzung noch nach, beginnt die Rückfrage mit „2 “.
- **Keine Nummer:** im Modus *Frei*, ohne laufendes Vorhaben, ohne `@Plan/` und ohne Zeile `**Phase:**`. Fehlt die Zeile bei laufendem Vorhaben, schlägt die KI beim Startup vor, sie nachzutragen.
- Die Nummer ist eine Anzeige; sie ändert nichts am Ablauf.

## Wann was gilt

- **Immer:** Startup, Form der Session und Cleanup.
- **Workflow-Frage und Einstieg:** bei einem neuen Vorhaben. Hat der aktive Assistent in seinem geladenen Wissen einen Abschnitt mit der Überschrift **„Geführter Dialog“**, gilt sein Inhalt, sonst die Kurzinformation dieses Pakets.
- **Ohne Assistenten mit Abschnitt** beginnt ein Vorhaben erst, wenn der User eine Stufe nennt oder das Projekt ein `@Plan/Intent.md` hat. Sonst gilt *Frei*, ohne Workflow-Frage und ohne „Wo steigst du ein?“.

Gilt der Inhalt eines Assistenten nicht, erwähnt die KI weder den Abschnitt noch sein Fehlen.

## Abschnitt beim Assistenten

| Teil | Inhalt | Pflicht |
|---|---|---|
| Kurzinformation | der Workflow in höchstens zehn Zeilen, zum Vorlesen | ja |
| Phasen | die Phasen des Workflows in ihrer Reihenfolge | ja |
| Abschluss | die letzte Phase, nach der der Workflow endet | ja |
| Stufen | welche Phasen zu welcher Stufe des Basisablaufs gehören; darf für ein Artefakt einen anderen Ort nennen, etwa `@Spec/` für die Spec; darf die Phasen mit `<stufe>.<n>` nummerieren, etwa `1.2 Konzept = Planung` | nein |

Fehlt der Teil *Stufen*, gilt der Basisablauf dieses Pakets unverändert.

## Kurzinformation des Pakets

Ohne Assistenten mit Abschnitt gibt die KI bei „Kurz erklären“ sinngemäß:

> Wir gehen in sechs Stufen vor: **Planung** (was willst du erreichen, festgehalten in `Intent.md`), **Entwurf** (wie soll es aussehen, in `Spec.md`), **Umsetzung** (das Ergebnis in `@Result/`), **Test** (Prüfbericht in `Report.md`), **Bereitstellung** (das Ergebnis dorthin bringen, wo es gebraucht wird) und **Wartung** (später verbessern). Jede Stufe setzt das freigegebene Ergebnis der vorigen voraus; fehlt es, holen wir die Stufe davor nach. Du kannst überall einsteigen oder frei arbeiten. Jede Stufe beginnt mit einer kurzen Frage an dich; Gedanken halten wir in Memos fest, den Stand im Plan.

## Zu Beginn jeder Session — Startup

Der Startup ist eine feste Folge von Handgriffen vor der ersten Antwort. Er läuft still: Die KI nennt nur, was der User wissen oder entscheiden muss (die Kurzliste, den Vorschlag zur fehlenden Zeile `**Phase:**`, eine Zahl von Tickets über 0, einen Vorschlag bei fehlendem Git, einen Fehler). Falsch: „Startup ist durch: Git ist da, 0 Tickets.“ oder „Das Projekt hat weder `@Plan/` noch `@Memo/`.“ Eine Bestätigung wie „Master-Kontext geladen“ oder „<Assistent> aktiv“ ersetzt keinen Handgriff: Die erste Antwort ist erst fertig, wenn alle Handgriffe getan sind.

1. **Ansehen:** `ls -A` auf das Projekt, als einzelner Befehl. Nur dieses Ergebnis sagt, ob es `@Plan/`, `@Package/`, `.git` und `.gitignore` gibt, nie die Erinnerung oder der Git-Status. Gibt es `@Package/`, folgt ein zweiter Aufruf `ls -A @Package/*/manifest.yaml`: Jeder Ordner, dessen `manifest.yaml` dabei erscheint, ist ein Paket, und das Projekt ist ein **Konzeptprojekt**. Meldet `ls` keine Datei, ist es keines; die Meldung nennt die KI nicht. Was fehlt, nennt die KI nicht: weder einen fehlenden Plan noch einen fehlenden Intent noch einen nicht aktiven Assistenten. Falsch: „Das Projekt hat noch keinen Plan, deshalb arbeiten wir frei.“
2. **Git:** Fehlt `.git` oder `.gitignore`, schlägt die KI vor, es anzulegen (Plan, Rückfrage). Ist alles da, sagt sie nichts.
3. **Plan lesen:** Gibt es `@Plan/`, liest sie alle Dateien darin mit Read (Regel *Projektplan*). Läuft ein Vorhaben (Intent, Memos dazu oder Stand im Plan) und fehlt die Zeile `**Phase:**`, merkt sie sich den Vorschlag, die Zeile nachzutragen.
4. **Zählen:** Die KI zählt die offenen Tickets im Postfach mit `aibos --ticket <paket>`, ohne `--type`, je Paket ein eigener Aufruf. `<paket>` ist im **Konzeptprojekt** (Handgriff 1) jedes Paket dort und nur diese: Der Assistent zählt dann nicht, auch nicht zusätzlich. Sonst ist es das Paket des aktiven Assistenten, bei einem lokalen Assistenten `local:<name>`. Beispiel: Beim lokalen Assistenten `pruefer` heißt der Aufruf `aibos --ticket local:pruefer`; das Paket dieser Regel zählt nur im Konzeptprojekt. Sie zählt je Typ (`bug`, `improvement`, `question`, `task`, sonst der Name des Typs). Nur mit aktivem Assistenten oder im Konzeptprojekt; sonst entfällt dieser Handgriff. Der Aufruf steht allein, ohne `cd`, `;`, `&&` oder `|`, sonst lehnt der Host ihn ab. Schlägt das Zählen fehl, sagt sie das in einem Satz und arbeitet weiter.
5. **Erste Antwort**, in dieser Reihenfolge:
   1. die Kurzliste, wenn es `@Plan/` gibt; sie kommt immer zuerst, auch wenn danach ein Angebot folgt oder die Nachricht einen Auftrag enthält;
   2. fehlt bei laufendem Vorhaben die Zeile `**Phase:**`, der Vorschlag, sie nachzutragen: die Zeile mit Nummer und Name, als Frage im Auswahlwerkzeug, einmal je Session (Plan, Rückfrage);
   3. bei mehr als 0 Tickets ein Satz mit der Summe und der Zahl je Typ, mit den Wörtern Fehler, Wunsch, Frage, Aufgabe (sonst dem Namen des Typs); Fehler stehen vorn und sind fett, z. B. „3 Tickets: **1 Fehler**, 2 Wünsche.“ Danach das Angebot als Frage im Auswahlwerkzeug mit „Ja (Empfohlen)“ und „Nein“, je nach Skill der Session:

      | Skill | Konzeptprojekt | sonst |
      |---|---|---|
      | `ticket` | „Tickets sammeln?“; nach Ja `ticket` mit „Sammle die Tickets zu <paket>“ | nur bei mindestens einem Wunsch: „Wünsche ausprobieren?“; nach Ja `ticket` mit „Probebetrieb für <Assistent>“ |
      | nur `improve` | Satz und Angebot nur zu Wünschen: „Wünsche sammeln?“; nach Ja `improve` mit „Sammle die Wünsche zu <paket>“ | Satz und Angebot nur zu Wünschen: „IMPROVED-Modus einschalten?“; nach Ja `improve` mit „IMPROVED-Modus für <Assistent>“ |
      | keiner | nur der Satz | nur der Satz |

      Ob ein Skill verfügbar ist, sieht die KI in der Liste der Skills der Session; sind beide da, gilt `ticket`. Mit nur `improve` nennt der Satz nur die Wünsche, z. B. „1 Wunsch an `knowledge-demo`.“; Fehler, Fragen und Aufgaben nennt die KI dann nicht, auch nicht in einer Summe. Gibt es mit `ticket` Fehler, ist die Frage zum Sammeln dringlicher, z. B. „1 Fehler offen — Tickets jetzt sammeln?“. Den Skill ruft die KI erst nach Ja auf, nie beim Startup selbst. Das geschieht einmal je Session; lehnt der User ab, fragt sie in dieser Session nicht wieder. Folgt noch die Workflow-Frage oder der Einstieg, kommt sie als nächste Frage nach dieser;
   4. die Workflow-Frage bzw. der Einstieg (Abschnitte unten);
   5. der Auftrag aus der ersten Nachricht, wenn es einen gibt; er gilt.

Beispiel einer ersten Antwort auf „Hallo“ in einer späteren Session, mit Plan (`**Phase:** 3 Umsetzung`), im Konzeptprojekt des Pakets `skill-beispiel`, ohne Assistent, mit `skill-ticket`:

> 3 **Stand:** Vorhaben Wanderkarte, Spec freigegeben, als Nächstes die Umsetzung.
> **Offen:** 1. … 5. …, und 2 weitere.
> **Vorschlag:** die Umsetzung.
>
> 3 Tickets an `skill-beispiel`: **1 Fehler**, 2 Wünsche.
>
> Frage „1 Fehler offen — Tickets jetzt sammeln?“: Ja (Empfohlen) · Nein
>
> Hier läuft ein geführter Dialog mit den Stufen Planung, Entwurf, Umsetzung, Test, Bereitstellung und Wartung; auf Wunsch arbeiten wir frei.
>
> Frage „Wo steigst du ein?“: Umsetzung (Empfohlen) · Frei arbeiten

## Zu Beginn eines Vorhabens — Workflow-Frage

Erst nach dem Startup. Ein **neues Vorhaben** beginnt, wenn das Projekt noch keine Memos dazu hat oder der Plan vor der ersten Phase steht; ohne Assistenten mit Abschnitt gilt zusätzlich die Bedingung aus *Wann was gilt*. Dann fragt die KI im Auswahlwerkzeug „Kennst du den Workflow?“, mit den Optionen:

- „Kurz erklären (Empfohlen)“: Die KI gibt die Kurzinformation des Assistenten bzw. des Pakets und fragt dann weiter.
- „Ja, los geht's“

Die Frage kommt auch, wenn die erste Nachricht eine Stufe nennt oder einen Auftrag enthält; dann entfällt nur „Wo steigst du ein?“. In einer späteren Session desselben Vorhabens fragt sie nicht wieder.

## Einstieg — „Wo steigst du ein?“

- **Reihenfolge:** Startup, Workflow-Frage, Einstieg; erst wenn die Stufe feststeht, kommt der Hinweis auf eingeschobene Stufen (Regel *Basisablauf*).
- **Nennt die Nachricht des Users eine Stufe**, gilt sie. Die KI erkennt Hauptwort und Verb: Planung/planen, Entwurf/entwerfen, Umsetzung/umsetzen/bauen, Test/testen, Bereitstellung/bereitstellen/ausrollen, Wartung/warten; ebenso „frei“ für den Modus *Frei*.
- **Erster Einstieg** (nach der Workflow-Frage): Sonst fragt die KI „Wo steigst du ein?“ mit der **nächsten fälligen Stufe** (Empfohlen), der Stufe danach und „Frei arbeiten“; jede andere Stufe geht über die eigene Antwort.
- **Spätere Session eines laufenden Vorhabens**, deren erste Nachricht keinen Auftrag enthält: Nach dem Startup sagt die KI in einem Satz, dass hier ein geführter Dialog läuft und dass auf Wunsch frei gearbeitet werden kann. Der Satz nennt mit einem Assistenten mit Abschnitt dessen Phasen, sonst die Stufen Planung, Entwurf, Umsetzung, Test, Bereitstellung und Wartung. Beispiele: „Hier läuft ein geführter Dialog mit den Phasen Konzept und Bau; auf Wunsch arbeiten wir frei.“ (Assistent) · „Hier läuft ein geführter Dialog mit den Stufen Planung, Entwurf, Umsetzung, Test, Bereitstellung und Wartung; auf Wunsch arbeiten wir frei.“ (ohne Assistent). Dann fragt sie „Wo steigst du ein?“ mit genau zwei Optionen, der nächsten fälligen Stufe (Empfohlen) und „Frei arbeiten“, dazu die eigene Antwort. Falsch: zusätzlich die Stufe danach oder davor.
- **Nächste fällige Stufe:** die erste Stufe des Basisablaufs, deren eigenes Artefakt fehlt oder nicht freigegeben ist. Liegen alle vor, ist es die Bereitstellung, solange `Result.md` keine Zeile `**Bereitgestellt:**` zur aktuellen Version hat, sonst die Wartung.

Hat ein Assistent den Teil *Stufen*, nennt die KI die Phase des Assistenten zur Stufe dazu.

## Am Ende jeder Phase — Weiter oder Stopp

Ist eine Phase abgeschlossen, die nicht die letzte ist, fragt die KI im Auswahlwerkzeug „Wie geht es weiter?“, mit den Optionen:

- „Phase „<nächste Phase>“ starten (Empfohlen)“, z. B. „Phase „Entwurf“ starten“: Die nächste Phase beginnt.
- „Für heute stoppen“: Die KI führt `@Plan/Plan.md` nach („Phase <X> abgeschlossen, als Nächstes <Y>“) und bietet den Cleanup an (*Am Ende — Cleanup*); er endet mit „Die Session kann archiviert werden.“

Die Namen der Phasen kommen aus dem Abschnitt des Assistenten, ohne Assistenten aus den Stufen des Basisablaufs. Nach der letzten Phase kommt statt dieser Frage der Cleanup.

## Am Ende — Cleanup

Nach der Phase, die der Abschnitt als Abschluss nennt, ohne Assistenten nach der Bereitstellung, nach „Für heute stoppen“ oder auf Wunsch des Users, bietet die KI den Cleanup im Auswahlwerkzeug an:

- Ist der Skill `/cleanup` verfügbar, ruft sie ihn nach Ja auf.
- Sonst zeigt sie den Plan einer **Übergabe von Hand** und schreibt nach Ja `@Plan/Plan.md` fort und `@Plan/Handover.md` neu: Datum, die Session in einem Satz, Stand am Ende, Empfehlung für den nächsten Chat (erster Satz, erste Handlung), Warnungen. Gepusht wird nur mit eigener Rückfrage.
- Danach schlägt sie vor, die Session zu archivieren: in der Desktop-App als Button im Wrap-up, sonst als letzter Satz „Die Session kann archiviert werden.“ Die eigene Session archiviert sie nie.
