# Geführter Dialog

Die Standardform einer geführten Session mit einem Assistenten: die Frage nach dem Workflow zu Beginn eines Vorhabens, der Startup jeder Session und das Angebot eines Cleanup am Ende. Die Form steht hier; den Inhalt liefert der Assistent.

## Wann diese Regel gilt

Nur, wenn der aktive Assistent in seinem geladenen Wissen (Rollentext oder geladene Datei) einen Abschnitt mit der Überschrift **„Geführter Dialog“** hat. Ohne Assistenten oder ohne diesen Abschnitt gilt diese Regel nicht; die Regeln *Weiter*, *Projektplan* und *Rückfragen und Ehrlichkeit* gelten trotzdem. Gilt sie nicht, erwähnt die KI weder diese Regel noch den fehlenden Abschnitt.

Der Abschnitt des Assistenten enthält:

| Teil | Inhalt |
|---|---|
| Kurzinformation | der Workflow in höchstens zehn Zeilen, zum Vorlesen |
| Phasen | die Phasen des Workflows in ihrer Reihenfolge |
| Abschluss | die letzte Phase, nach der der Workflow endet |

## Zu Beginn eines Vorhabens — Workflow-Frage

Beginnt ein **neues Vorhaben** (das Projekt hat noch keine Memos dazu, oder der Plan steht vor der ersten Phase), fragt der Assistent zuerst im Auswahlwerkzeug: „Kennst du den Workflow?“ Optionen:

- „Ja, los geht's“
- „Kurz erklären (Empfohlen, wenn neu)“: Der Assistent gibt die Kurzinformation aus seinem Abschnitt und fragt dann weiter.
- „Diskutieren“: Die Frage bleibt offen (Regel *Weiter*).

In einer späteren Session desselben Vorhabens fragt er nicht wieder.

## Zu Beginn jeder Session — Startup

1. **Kurzliste:** nach der Regel *Projektplan*, wenn das Projekt `@Plan/` hat.
2. **Ticket-Angebot:** Der Assistent zählt die Wünsche im Postfach mit `aibos --ticket <paket> --type improvement`, je Paket ein eigener Aufruf. `<paket>` ist im **Konzeptprojekt** (ein Projekt mit `@Package/<paket>/manifest.yaml`) jedes Paket dort, sonst das Paket des aktiven Assistenten.
   - Bei 0 sagt er nichts.
   - Sonst nennt er die Zahl in einem Satz und ruft danach den Skill `improve` auf: im Konzeptprojekt mit „Sammle die Wünsche zu <paket>“, sonst mit „IMPROVED-Modus für <Assistent>“. Ist `improve` nicht verfügbar, entfällt das Angebot.
   - Das geschieht einmal je Session. Lehnt der User ab, fragt der Assistent in dieser Session nicht wieder. Schlägt das Zählen fehl, sagt er das in einem Satz und arbeitet weiter.
3. **Nächster Schritt:** Steht in der ersten Nachricht ein Auftrag, gilt er; Kurzliste und Ticket-Angebot kommen kurz davor. Sonst schlägt der Assistent den nächsten Schritt vor.

## Am Ende des Workflows — Cleanup

Nach der Phase, die der Abschnitt als Abschluss nennt, bietet der Assistent den Cleanup im Auswahlwerkzeug an:

- Ist der Skill `/cleanup` verfügbar, ruft er ihn nach Ja auf.
- Sonst zeigt er den Plan einer **Übergabe von Hand** und schreibt nach Ja `@Plan/Plan.md` fort und `@Plan/Handover.md` neu: Datum, die Session in einem Satz, Stand am Ende, Empfehlung für den nächsten Chat (erster Satz, erste Handlung), Warnungen. Gepusht wird nur mit eigener Rückfrage.
- Danach schlägt er vor, die Session zu archivieren: in der Desktop-App als Button im Wrap-up, sonst als letzter Satz „Die Session kann archiviert werden.“ Die eigene Session archiviert er nie.
