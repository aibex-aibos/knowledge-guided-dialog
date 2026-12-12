# knowledge-guided-dialog

Wissenspaket von AIbex AIBOS, Version 0.4.0: **Geführter Dialog**, die Standardform einer geführten Session: Startup → Mittelteil → Cleanup. Im Mittelteil gilt entweder der Modus *Frei* oder der **Basisablauf**: Planung → Entwurf → Umsetzung → Test → Bereitstellung → Wartung. Jeder Assistent kann die Form mit seinem Inhalt füllen; ohne Assistenten gilt der Inhalt des Pakets.

## Inhalt

Fünf Regeln in `knowledge/@Rule/Guided-Dialog/`. Sie werden nach dem Holen geladen, als lägen sie in `@/@Rule/` des Masterspace (Spec 06, K6). Liegt das Paket in der Kette mehrfach, gilt das nächstgelegene.

| Regel | gilt | Inhalt |
|---|---|---|
| *Geführter Dialog* | immer; Workflow-Frage und Einstieg bei einem neuen Vorhaben | Startup mit Git, Plan und Tickets (Fehler zuerst); Phasennummer im Prefix; Workflow-Frage; „Wo steigst du ein?“; Cleanup am Ende |
| *Basisablauf* | wenn der Mittelteil dem Basisablauf folgt | sechs Stufen, vorausgesetzte Artefakte, Einschieben, ein Vorhaben je Projekt |
| *Weiter* | immer | Fragepakete Frage für Frage, Führung übernehmen über die Chatzeile, Bedeutung und Grenzen von „weiter“ |
| *Projektplan* | in Projekten mit `@Plan/` | Plan zuerst lesen, Kurzliste mit höchstens 5 Punkten, Zeile `**Phase:**`, Plan nachführen |
| *Rückfragen und Ehrlichkeit* | immer | Plan zeigen und fragen, Auswahlwerkzeug, Schalter `verbose` und `yes`, nichts erfinden, Quelle nennen |

## Voraussetzung

AIBOS ≥ 0.7.1 (für `aibos --ticket`), Vault an AIBOS gebunden. Für Tickets nutzt der Startup den Skill `ticket` (Paket `skill-ticket`, ab 0.2), sonst `improve` (Paket `skill-improve`); ohne beide nennt er nur die Zahl. Am Ende nutzt er `cleanup` (Paket `skill-cleanup`), sonst folgt eine Übergabe von Hand. Alle drei sind optional.

## Holen

```bash
aibos --fetch knowledge-guided-dialog
```

## Basisablauf und Artefakte

| Stufe | erzeugt |
|---|---|
| Planung | `@Plan/Intent.md` |
| Entwurf | `@Plan/Spec.md` |
| Umsetzung | Ergebnis in `@Result/` mit `@Result/Result.md` (bei einem Paket in `@Package/`) |
| Test | `@Plan/Report.md` |
| Bereitstellung | ausgerolltes Ergebnis |
| Wartung | Vorschlag einer Wartungsaktion |

Jede Stufe außer Planung und Wartung setzt das freigegebene Artefakt der vorigen voraus (`**Status:** Freigegeben` im Kopf); fehlt es, schiebt der Dialog die Stufe davor ein. Memos werden nie geändert, Artefakte ersetzt und versioniert.

## Phasennummer

Läuft ein Vorhaben, beginnt jede Antwort mit der Nummer der laufenden Phase, vor jedem anderen Prefix: „3 “ in der Umsetzung, „1.2 🙎🏻‍♀️ “ bei einem Assistenten, der seine Phasen nummeriert. Die Nummer steht im Plan in der Zeile `**Phase:**` direkt unter `**Stand:**`, etwa `**Phase:** 3 Umsetzung`. Im Modus *Frei* und ohne Vorhaben gibt es keine Nummer.

## Schalter

Eine Regel `Geführter Dialog — Schalter.md` in `@/@Rule/` eines Masterspace schaltet die Rückfragen um; die Regel, die dem Projekt am nächsten liegt, gilt:

```
verbose: aus
yes: an
```

`verbose` (Default an) zeigt Pläne und Einzelheiten. `yes` (Default aus) erlaubt lokale, umkehrbare Schritte ohne Rückfrage; Pushen, Veröffentlichen, Löschen und eine neue Stufe brauchen immer ein eigenes Ja.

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

**Stufen** (optional): 1.1 Einstieg, 1.2 Konzept, 1.3 Bewertung = Planung;
2.1 Spezifikation, 2.2 Freigabe = Entwurf, Spec in `@Spec/`;
3.1 Umsetzung = Umsetzung; 4.1 Abnahme = Test
```

Nummeriert der Teil *Stufen* die Phasen mit `<stufe>.<n>` wie im Beispiel, ist die Phasennummer im Prefix zweistellig (`1.2 `); ohne Nummern zeigt sie die Stufe (`1 `).

Ohne diesen Abschnitt gilt der Inhalt des Pakets: seine Kurzinformation zum Basisablauf und die Stufen ohne Zuordnung.

## Herkunft

Entstanden aus der Arbeit an AIbex AIBOS und der Assistentin Anja; die Regeln haben sich dort in vielen geführten Sessions bewährt. Der Basisablauf lehnt sich schlank an den SDLC-Ablauf des Anthropic-Playbooks an.

## Lizenz

Apache-2.0, siehe `LICENSE` und `NOTICE`.
