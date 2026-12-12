# knowledge-guided-dialog

Wissenspaket von AIbex AIBOS, Version 0.5.0: **Geführter Dialog**, die Standardform einer geführten Session: Startup → Mittelteil → Cleanup. Im Mittelteil gilt entweder der Modus *Frei* oder der **Basisablauf**: Planung → Entwurf → Umsetzung → Test → Bereitstellung → Wartung. Jeder Assistent kann die Form mit seinem Inhalt füllen; ohne Assistenten gilt der Inhalt des Pakets.

## Inhalt

Fünf Regeln in `knowledge/@Rule/Guided-Dialog/`. Sie werden nach dem Holen geladen, als lägen sie in `@/@Rule/` des Masterspace (Spec 06, K6). Liegt das Paket in der Kette mehrfach, gilt das nächstgelegene.

| Regel | gilt | Inhalt |
|---|---|---|
| *Geführter Dialog* | immer; Workflow-Frage und Einstieg bei einem neuen Vorhaben | Startup mit Git, Plan und Tickets (Fehler zuerst); Phasennummer im Prefix; Workflow-Frage; „Wo steigst du ein?“; Cleanup am Ende |
| *Basisablauf* | wenn der Mittelteil dem Basisablauf folgt | sechs Stufen, vorausgesetzte Artefakte, Einschieben, ein Vorhaben je Projekt |
| *Weiter* | immer | Fragepakete Frage für Frage, Führung übernehmen über die Chatzeile, Bedeutung und Grenzen von „weiter“ |
| *Projektplan* | in Projekten mit `@Plan/` | Plan zuerst lesen, Kurzliste mit höchstens 5 Punkten, Zeile `**Phase:**`, Plan nachführen |
| *Rückfragen und Ehrlichkeit* | immer | Plan zeigen und fragen, Auswahlwerkzeug, Dialog-Stil aus `<aibos-style>` (`output`, `trust.general`, `trust.<name>`), nichts erfinden, Quelle nennen |

## Voraussetzung

AIBOS ≥ 0.9 (Dialog-Stil im Block `<aibos-style>`), Vault an AIBOS gebunden. Für Tickets nutzt der Startup den Skill `ticket` (Paket `skill-ticket`, ab 0.2), sonst `improve` (Paket `skill-improve`); ohne beide nennt er nur die Zahl. Am Ende nutzt er `cleanup` (Paket `skill-cleanup`), sonst folgt eine Übergabe von Hand. Alle drei sind optional.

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

## Dialog-Stil

Wie ausführlich die KI berichtet und wie viel sie fragt, stellt `@/@Style/style.md` eines Masterspace ein (AIBOS ≥ 0.9). Gelesen wird nur `settings:` im Frontmatter; je Schlüssel gilt der Wert, der dem Projekt am nächsten liegt. Der Master-Kontext nennt die geltenden Werte im Block `<aibos-style>`, und die Regel *Rückfragen und Ehrlichkeit* richtet sich danach:

```yaml
---
settings:
  output: standard        # brief | standard | detailed
  trust.general: standard # low | standard | high
  trust.sync: ask         # auto | ask
---
```

- `output` (Default `standard`): `brief` meldet lokale Schritte kurz, `standard` zeigt Pläne und Einzelheiten, `detailed` dazu Befehle und Zwischenstände.
- `trust.general` (Default `standard`): `low` fragt auch vor Prüfungen und Proben, `standard` vor jeder schreibenden Handlung, `high` gar nicht, auch nicht vor Push, Veröffentlichen und Löschen; nach einem Push nennt die KI die Commits anderer Sessions, die mit hinausgingen. Entscheidungen wie eine neue Phase bleiben Fragen.
- `trust.<name>` (`auto` oder `ask`) gilt nur für den Skill, der ihn liest, z. B. `trust.sync` für `/aibos-sync`.

Fragen, Befunde, Fehler und alles vor einem Schritt nach außen zeigt die KI immer. Die Regel `Geführter Dialog — Schalter.md` (`verbose`, `yes`) aus 0.4 und früher liest AIBOS bis v0.10 noch und meldet einen Hinweis; ihre Werte gehören nach `@/@Style/style.md`.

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
