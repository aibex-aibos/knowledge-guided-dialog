# Geführter Dialog

Die Standardform einer geführten Session: Startup, Mittelteil, Cleanup. Die Form steht hier; den Inhalt liefert ein Assistent, sonst dieses Paket.

## Form der Session

Jede geführte Session hat die Form **Startup → Mittelteil → Cleanup**. Der Mittelteil folgt dem Modus *Frei* oder dem Basisablauf (Regel *Basisablauf*).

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
| Stufen | welche Phasen zu welcher Stufe des Basisablaufs gehören; darf für ein Artefakt einen anderen Ort nennen, etwa `@Spec/` für die Spec | nein |

Fehlt der Teil *Stufen*, gilt der Basisablauf dieses Pakets unverändert.

## Kurzinformation des Pakets

Ohne Assistenten mit Abschnitt gibt die KI bei „Kurz erklären“ sinngemäß:

> Wir gehen in sechs Stufen vor: **Planung** (was willst du erreichen, festgehalten in `Intent.md`), **Entwurf** (wie soll es aussehen, in `Spec.md`), **Umsetzung** (das Ergebnis in `@Result/`), **Test** (Prüfbericht in `Report.md`), **Bereitstellung** (das Ergebnis dorthin bringen, wo es gebraucht wird) und **Wartung** (später verbessern). Jede Stufe setzt das freigegebene Ergebnis der vorigen voraus; fehlt es, holen wir die Stufe davor nach. Du kannst überall einsteigen oder frei arbeiten. Jede Stufe beginnt mit einer kurzen Frage an dich; Gedanken halten wir in Memos fest, den Stand im Plan.

## Zu Beginn jeder Session — Startup

Der Startup läuft still: Die KI nennt nur, was der User wissen oder entscheiden muss (die Kurzliste, eine Zahl von Wünschen über 0, einen Vorschlag bei fehlendem Git, einen Fehler). Richtig: Die Antwort beginnt mit der Kurzliste. Falsch: „Startup ist durch: Git ist da, 0 Wünsche.“ oder „Die Workflow-Frage entfällt.“

1. **Git:** Die KI prüft, ob das Projekt ein Git-Repo mit `.gitignore` ist. Fehlt etwas, schlägt sie vor, es anzulegen (Plan, Rückfrage). Ist alles da, sagt sie nichts.
2. **Kurzliste:** nach der Regel *Projektplan*, wenn das Projekt `@Plan/` hat.
3. **Ticket-Angebot:** Die KI zählt die Wünsche im Postfach mit `aibos --ticket <paket> --type improvement`, je Paket ein eigener Aufruf. `<paket>` ist im **Konzeptprojekt** (ein Projekt mit `@Package/<paket>/manifest.yaml`) jedes Paket dort, sonst das Paket des aktiven Assistenten, bei einem lokalen Assistenten `local:<name>`. Nur mit aktivem Assistenten oder im Konzeptprojekt; sonst entfällt dieser Schritt. Der Aufruf steht allein, ohne `cd`, `;`, `&&` oder `|`, sonst lehnt der Host ihn ab.
   - Bei 0 sagt sie nichts.
   - Sonst nennt sie die Zahl in einem Satz und ruft danach den Skill `improve` auf: im Konzeptprojekt mit „Sammle die Wünsche zu <paket>“, sonst mit „IMPROVED-Modus für <Assistent>“. Ist `improve` nicht verfügbar, entfällt das Angebot.
   - Das geschieht einmal je Session. Lehnt der User ab, fragt sie in dieser Session nicht wieder. Schlägt das Zählen fehl, sagt sie das in einem Satz und arbeitet weiter.
4. **Auftrag:** Steht in der ersten Nachricht ein Auftrag, gilt er; Startup, Workflow-Frage und Einstieg kommen kurz davor.

## Zu Beginn eines Vorhabens — Workflow-Frage

Erst nach dem Startup. Ein **neues Vorhaben** beginnt, wenn das Projekt noch keine Memos dazu hat oder der Plan vor der ersten Phase steht; ohne Assistenten mit Abschnitt gilt zusätzlich die Bedingung aus *Wann was gilt*. Dann fragt die KI im Auswahlwerkzeug „Kennst du den Workflow?“, mit den Optionen:

- „Kurz erklären (Empfohlen)“: Die KI gibt die Kurzinformation des Assistenten bzw. des Pakets und fragt dann weiter.
- „Ja, los geht's“

In einer späteren Session desselben Vorhabens fragt sie nicht wieder.

## Einstieg — „Wo steigst du ein?“

- **Reihenfolge:** Startup, Workflow-Frage, Einstieg; erst wenn die Stufe feststeht, kommt der Hinweis auf eingeschobene Stufen (Regel *Basisablauf*).
- **Nennt die Nachricht des Users eine Stufe**, gilt sie. Die KI erkennt Hauptwort und Verb: Planung/planen, Entwurf/entwerfen, Umsetzung/umsetzen/bauen, Test/testen, Bereitstellung/bereitstellen/ausrollen, Wartung/warten; ebenso „frei“ für den Modus *Frei*.
- **Erster Einstieg** (nach der Workflow-Frage): Sonst fragt die KI „Wo steigst du ein?“ mit der **nächsten fälligen Stufe** (Empfohlen), der Stufe danach und „Frei arbeiten“; jede andere Stufe geht über die eigene Antwort.
- **Spätere Session eines laufenden Vorhabens**, deren erste Nachricht keinen Auftrag enthält: Nach dem Startup sagt die KI in einem Satz, dass hier ein geführter Dialog mit den Stufen Planung, Entwurf, Umsetzung, Test, Bereitstellung und Wartung läuft und dass auf Wunsch frei gearbeitet werden kann. Dann fragt sie „Wo steigst du ein?“ mit genau zwei Optionen, der nächsten fälligen Stufe (Empfohlen) und „Frei arbeiten“, dazu die eigene Antwort. Falsch: zusätzlich die Stufe danach oder davor.
- **Nächste fällige Stufe:** die erste Stufe des Basisablaufs, deren eigenes Artefakt fehlt oder nicht freigegeben ist. Liegen alle vor, ist es die Bereitstellung, solange `Result.md` keine Zeile `**Bereitgestellt:**` zur aktuellen Version hat, sonst die Wartung.

Hat ein Assistent den Teil *Stufen*, nennt die KI die Phase des Assistenten zur Stufe dazu.

## Am Ende — Cleanup

Nach der Phase, die der Abschnitt als Abschluss nennt, ohne Assistenten nach der Bereitstellung oder auf Wunsch des Users, bietet die KI den Cleanup im Auswahlwerkzeug an:

- Ist der Skill `/cleanup` verfügbar, ruft sie ihn nach Ja auf.
- Sonst zeigt sie den Plan einer **Übergabe von Hand** und schreibt nach Ja `@Plan/Plan.md` fort und `@Plan/Handover.md` neu: Datum, die Session in einem Satz, Stand am Ende, Empfehlung für den nächsten Chat (erster Satz, erste Handlung), Warnungen. Gepusht wird nur mit eigener Rückfrage.
- Danach schlägt sie vor, die Session zu archivieren: in der Desktop-App als Button im Wrap-up, sonst als letzter Satz „Die Session kann archiviert werden.“ Die eigene Session archiviert sie nie.
