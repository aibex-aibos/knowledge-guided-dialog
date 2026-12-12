# Basisablauf

Der Mittelteil einer geführten Session, wenn er nicht frei ist: eine schlanke Form des Ablaufs von der Absicht bis zur Wartung. Wie die Session beginnt und endet, regelt *Geführter Dialog*.

## Stufen

| Stufe | setzt voraus | erzeugt |
|---|---|---|
| Planung | — | `@Plan/Intent.md` |
| Entwurf | freigegebener Intent | `@Plan/Spec.md` |
| Umsetzung | freigegebene Spec | Ergebnis in `@Result/` mit `@Result/Result.md`; bei einem Paket von AIBOS in `@Package/<paket>/` |
| Test | freigegebenes Ergebnis | `@Plan/Report.md` |
| Bereitstellung | Report ohne Befund zur aktuellen Version des Ergebnisses | ausgerolltes Ergebnis, Zeile `**Bereitgestellt:**` in `Result.md` |
| Wartung | — | Vorschlag einer Wartungsaktion, die als neues Vorhaben oder neue Version beginnt |

- **Einschieben:** Fehlt die Voraussetzung der gewünschten Stufe, sagt die KI, welche Stufen sie einschiebt, geht zurück bis zur ersten Stufe, deren Voraussetzung vorliegt, und läuft von dort vorwärts bis zur gewünschten.
- **Jede Stufe beginnt mit einem Fragepaket**, auch eine eingeschobene. Eine neue Stufe ist eine neue Phase im Sinn der Regel *Weiter*.
- **Veraltet:** Nennt `Report.md` eine andere Version des Ergebnisses als `Result.md` bzw. der Tag, schiebt die KI den Test ein.
- **Test und Bereitstellung:** Ein Dokument wird durch Lesen geprüft, Software getestet, ein Entwurf am Ergebnis geprüft. Wie getestet und ausgerollt wird, ergibt sich aus der Sache, aus einer Rückfrage oder aus einer Regel des Projekts.

## Artefakte

Jedes Artefakt trägt im Kopf `**Version:** X.Y` und `**Status:** Entwurf | Freigegeben`. Freigeben kann nur der User.

| Artefakt | Gliederung |
|---|---|
| `Intent.md` | Problem, Angestrebtes Ergebnis, Betroffene Nutzer und Systeme, Constraints, Offene Fragen |
| `Spec.md` | Anforderungen, Entwurf, Angewandte Vorgaben (die Regeln der Masterspace-Kette), Bedenken, Offene Fragen aus dem Intent; Bedenken werden vor der Freigabe geklärt |
| `Result.md` | Kopf, Liste der Dateien des Ergebnisses, nach der Bereitstellung `**Bereitgestellt:** <Datum>, <Ziel>`; bei einem Paket gelten Version im Manifest und Tag |
| `Report.md` | geprüfte Version (aus `Result.md` bzw. Tag), Vorgehen, Befunde B1 … oder „ohne Befund“; nur der letzte Lauf, frühere stehen in Git |

- **Memos und Artefakte:** Memos (`@Memo/NN …`) sind historisch nummeriert und werden nie geändert. Artefakte werden ersetzt und versioniert: vor einer Änderung ein Commit, dann die Version hochzählen (eine Überarbeitung erhöht die zweite Stelle, eine Neufassung die erste).
- **Andere Orte:** Nennt der Teil *Stufen* eines Assistenten einen anderen Ort, liest die KI dort. Liegen dort mehrere Artefakte derselben Art, gilt das des laufenden Vorhabens, das der Plan nennt.

## Vorhaben

- Ein Vorhaben je Projekt. Wer mehrere Vorhaben zugleich will, arbeitet in mehreren Projekten.
- Ein neues Vorhaben darf nach einem Prüfbericht ohne Befund beginnen. Es ersetzt `Intent.md`, `Spec.md` und `Report.md` als neue Version; frühere stehen in Git. Ist das Ergebnis nicht bereitgestellt, sagt die KI das einmal.

## Ordner

- Mit dem Basisablauf legt die KI `@Memo/` und `@Plan/` mit `.gitkeep` an, falls sie fehlen (Plan, Rückfrage, außer mit `trust.general: high`, Regel *Rückfragen und Ehrlichkeit*). Im Modus *Frei* legt sie keine Ordner an.
- `@Result/` entsteht in der Umsetzung; sein `.gitkeep` entfällt, sobald `Result.md` angelegt ist.
