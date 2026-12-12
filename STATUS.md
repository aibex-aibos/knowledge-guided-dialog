# STATUS — knowledge-guided-dialog 0.5.0

Umsetzungsplan: KRG-Guided-Dialog, Memo 119, freigegeben mit Memo 120.

| # | Schritt | Stand | Ergebnis |
|---|---|---|---|
| 1 | `STATUS.md`; `manifest.yaml` auf 0.5.0, `requires.aibos: ">=0.9,<1.0"`, `description` | ☑ | Commit „0.5.0: Start, STATUS.md“ |
| 2 | Regeln *Rückfragen und Ehrlichkeit*, *Weiter*, *Basisablauf* nach Spec 05 | ☑ | *Dialog-Stil* statt *Schalter*; *Grenzen von „weiter“* mit `low`/`high`; *Ordner* mit `trust.general: high`; kein `yes: an`, `verbose`, „Schalter“ in `knowledge/` |
| 3 | `README.md` nach Spec 05 | ☑ | Kopf 0.5.0, Tabelle, Voraussetzung AIBOS ≥ 0.9, Abschnitt *Dialog-Stil*; `verbose`/`yes` nur im Satz zum Übergang |
| 4 | Prüfung mit `anja-pruefen` | ☑ | ohne Befund: Manifest, Namen, `contents`, Versionen (letzter Tag `v0.4.0`), Lizenz, Inhalt, Abgleich mit Spec 05; keine Vault-Pfade, keine Assistenten-Namen in den Regeln |
| 5 | Release-Kandidat `v0.5.0-rc1` (lokal) | ☑ | `version: 0.5.0-rc1`, annotierter Tag `v0.5.0-rc1`, nicht gepusht |
| 6 | B82 (AA, Memo 22): *Dialog-Stil* schärfen, Kandidat `v0.5.0-rc2` (KRG-Guided-Dialog, Memo 122) | ☑ | Punkte zu `low` (Rückfrage auch bei verlangter Prüfung, Beispiel) und zu Schritten aus Regeln des Kontexts (Sync ohne Auftrag im Prompt); `version: 0.5.0-rc2`, annotierter Tag `v0.5.0-rc2`, nicht gepusht |
