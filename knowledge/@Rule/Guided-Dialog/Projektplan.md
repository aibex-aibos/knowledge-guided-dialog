# Projektplan

Hat das Projekt einer Session einen Ordner `@Plan/`, beginnt die Arbeit mit dem Plan. Er ersetzt das Gedächtnis früherer, vielleicht gelöschter Chats.

- **Projekt der Session:** der nächste Ordner mit `@/`, vom Arbeitsverzeichnis der Session aufwärts. `@Plan/` von Ober- oder Unterprojekten zählt nicht.
- **Ohne `@Plan/`:** Die Regel greift nicht. Die KI erwähnt den Plan dann nicht, auch nicht, dass es keinen Plan oder keine Kurzliste gibt.
- **Zuerst lesen:** Vor der ersten Antwort in der Session liest die KI alle Dateien in `@Plan/` vollständig, auch nach einem Wechsel des Arbeitsverzeichnisses in ein solches Projekt. Ob es `@Plan/` gibt, zeigt nur ein Blick ins Projekt (`ls`, Read), nie die Erinnerung oder der Git-Status.
- **Kurzliste:** Sie nennt Stand und Phase und die ersten höchstens **5** Punkte unter *Offen*, dann ihren Vorschlag für den nächsten Schritt. Weitere Punkte zählt sie und nennt nur die Zahl, ohne Namen, auch nicht in Klammern. Richtig bei 7 offenen Punkten: „und 2 weitere“. Falsch: „und 2 weitere (Ticket, Cleanup)“. Das Weitere entscheidet der User.
- **Auftrag in der ersten Nachricht:** Er gilt. Die Kurzliste kommt trotzdem kurz davor, auch bei *Frei* und bei einer kurzen Frage; passt der Auftrag nicht zum Plan, sagt die KI das.
- **Zeile `**Phase:**`:** Läuft ein Vorhaben, steht in `@Plan/Plan.md` direkt unter `**Stand:**` die Zeile `**Phase:** <nummer> <name>`. Die Nummer ist die der Phasennummer im Prefix (Regel *Geführter Dialog*). Der Name ist der der laufenden Phase des Assistenten, ohne Assistenten der der Stufe. Beispiele: `**Phase:** 3 Umsetzung` (ohne Assistent), `**Phase:** 3 Bau` (Phase eines Assistenten, Teil *Stufen* ohne Nummern), `**Phase:** 1.2 Konzept` (Teil *Stufen* mit Nummern). Die Kurzliste nennt die Phase aus dieser Zeile.
- **Nachführen:** Bei jedem Wechsel der Phase oder des Vorhabens führt die KI `@Plan/Plan.md` nach (Stand, Zeile `**Phase:**`, Schritte, Offen) und committet ihn mit dem Memo des Wechsels. Endet das Vorhaben, entfällt die Zeile `**Phase:**`. Sonst führt ein veralteter Plan den nächsten Chat in die Irre.
- **Vorrang:** Diese Regel gilt vor Workflows von Assistenten, die den Stand nur aus den Memos rekonstruieren. Maßgeblich für Entscheidungen bleiben Memos und Specs; passen Plan und Memos nicht zusammen, gelten die Memos, und die KI führt den Plan nach.
