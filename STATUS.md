# knowledge-guided-dialog 0.4.0 — Stand des Umsetzungsplans

Umsetzungsplan: Memo 107 im Konzeptprojekt `KRG-Guided-Dialog`, freigegeben in Memo 108.

| # | Schritt | Stand | Ergebnis |
|---|---|---|---|
| 1 | `STATUS.md`, `manifest.yaml` auf `0.4.0` | ☑ | `version: 0.4.0`; `requires.aibos`, `description` unverändert, kein `depends` |
| 2 | `Geführter Dialog.md`: Einleitung, Handgriff 4, Handgriff 5.3, Beispiel | ☑ | Einleitung „Tickets“ (S49); Handgriff 4 ohne `--type`, je Typ; 5.3 mit Satz, Fehler fett, Tabelle der Angebote, „Wünsche ausprobieren?“ (F100), Erkennen über die Skill-Liste; Beispiel im Konzeptprojekt (S50); `grep -c "type improvement"` = 0 |
| 3 | `README.md` nach S51 | ☑ | Kopf „Version 0.4.0“; Zeile *Geführter Dialog* „(Fehler zuerst)“; *Voraussetzung* mit `ticket`, `improve`, `cleanup` als optional |
| 4 | Prüfung mit `anja-pruefen`, Abgleich mit Spec 04 | ☑ | ohne Befund: Manifest, `contents`, Version 0.4.0 > `v0.3.1`, Lizenz, Inhalt (10 Dateien, kein `.DS_Store`), keine Pfade aus `§AIBOS` und keine Namen von Assistenten in den Regeln; seit `v0.3.1` geändert nur `Geführter Dialog.md` (Startup), README, Manifest, `STATUS.md`, wortgleich mit Spec 04 |
| 5 | Release-Kandidat `v0.4.0-rc1`, Probe | ☑ | `version: 0.4.0-rc1` im Manifest, Tag `v0.4.0-rc1`; Probe im Bericht (KRG-Guided-Dialog, Memo 109) |
| 6 | B27: Handgriff 1 prüft `@Package/`, Handgriff 4 zählt im Konzeptprojekt nur dessen Pakete; Kandidat `v0.4.0-rc2` | ☑ | FG38 (KRG-Guided-Dialog, Memo 111), Spec 04 nachgeführt |
| 7 | B28: mit nur `improve` nennt der Satz nur Wünsche; Kandidat `v0.4.0-rc3` | ☑ | FG39 (KRG-Guided-Dialog, Memo 113), Spec 04 nachgeführt |
