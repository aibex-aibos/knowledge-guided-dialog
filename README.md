# knowledge-guided-dialog

Wissenspaket von AIbex AIBOS, Version 0.1.0: **Geführter Dialog**, die Standardform einer geführten Session. Jeder Assistent kann diese Form nutzen und liefert nur seinen Inhalt dazu.

## Inhalt

Vier Regeln in `knowledge/@Rule/Guided-Dialog/`. Sie werden nach dem Holen geladen, als lägen sie in `@/@Rule/` des Masterspace (Spec 06, K6).

| Regel | gilt | Inhalt |
|---|---|---|
| *Geführter Dialog* | wenn der Assistent einen Abschnitt „Geführter Dialog“ hat | Workflow-Frage zu Beginn eines Vorhabens, Startup mit Ticket-Angebot, Cleanup am Ende |
| *Weiter* | immer | Fragepakete Frage für Frage, „Diskutieren“ wartet, Bedeutung und Grenzen von „weiter“ |
| *Projektplan* | in Projekten mit `@Plan/` | Plan zuerst lesen, Kurzliste mit höchstens 5 Punkten, Plan nachführen |
| *Rückfragen und Ehrlichkeit* | immer | Plan zeigen und fragen, Auswahlwerkzeug, nichts erfinden, Quelle nennen |

## Voraussetzung

AIBOS ≥ 0.7.1 (für `aibos --ticket`), Vault an AIBOS gebunden. Die Skills `improve` (Paket `skill-improve`) und `cleanup` (Paket `skill-cleanup`) werden genutzt, wenn sie verfügbar sind; ohne sie entfällt das Ticket-Angebot, und am Ende folgt eine Übergabe von Hand.

## Holen

```bash
aibos --fetch knowledge-guided-dialog
```

## Für Assistenten: der Abschnitt „Geführter Dialog“

Ein Assistent mit Workflow legt in seinem geladenen Wissen einen Abschnitt an, zum Beispiel:

```markdown
## Geführter Dialog

**Kurzinformation:** Zuerst sammeln wir deine Ideen, dann prüfe ich sie,
wir klären offene Fragen, ich schreibe eine Spezifikation, und nach deiner
Freigabe baue und prüfe ich das Ergebnis.

**Phasen:** Einstieg, Konzept, Bewertung, Spezifikation, Freigabe,
Umsetzung, Abnahme, Rückblick, Abschluss

**Abschluss:** Abschluss
```

Ohne diesen Abschnitt gelten nur *Weiter*, *Projektplan* und *Rückfragen und Ehrlichkeit*.

## Herkunft

Entstanden aus der Arbeit an AIbex AIBOS und der Assistentin Anja; die Regeln haben sich dort in vielen geführten Sessions bewährt.

## Lizenz

Apache-2.0, siehe `LICENSE` und `NOTICE`.
