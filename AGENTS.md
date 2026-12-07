# AGENTS.md

## Projekt und Ziel

Dieses oeffentliche Repository enthaelt ein Firefox-Design aus `userChrome.css`
und `userContent.css`. Die Historie soll auch fuer Aussenstehende nachvollziehbar
sein. Eine optionale New-Tab-Erweiterung gehoert nicht mehr zum Projekt.

## Commits und Pull Requests

- Auf einem separaten Branch arbeiten, standardmaessig mit Praefix `codex/`.
  Keine direkten Pushes auf `master`.
- Zusammenhaengende Aenderungen in vernuenftigen, pruefbaren Arbeitspaketen
  buendeln. Keine einzelnen Commits fuer jeden kleinen Versuch, Tippfehler oder
  kosmetischen Zwischenschritt veroeffentlichen.
- Unabhaengige Themen nicht nur fuer einen groesseren Commit zusammenwerfen.
  Entscheidend ist ein abgeschlossener, nachvollziehbarer Zweck, kein Zeitplan
  oder eine kuenstlich grosse Versionsnummer.
- Lokale Zwischencommits sind erlaubt. Vor dem Push den Umfang pruefen und
  passende Aenderungen moeglichst gemeinsam committen. Eine bereits geteilte
  Historie nicht ohne ausdruecklichen Auftrag umschreiben oder per Force-Push
  ersetzen.
- Commit- und PR-Titel knapp und konkret auf Englisch formulieren. Die fertige
  Aenderung beschreiben, keine Nachrichten wie `WIP`, `fix again` oder `updates`.
- PR-Beschreibungen erklaeren das Problem, das resultierende Verhalten und die
  tatsaechlich ausgefuehrte Validierung. Veraltete Angaben nach Umfangsaenderungen
  aktualisieren. Ungepruefte sichtbare Effekte nicht als bestaetigt darstellen.
- Vor der Veroeffentlichung Diffs pruefen, `git diff --check` ausfuehren und die
  betroffenen Funktionen angemessen testen. Firefox-Oberflaechen nach Moeglichkeit
  in einer getrennten Instanz pruefen; persoenliche Profile nur im beauftragten
  Umfang und mit Sicherung der betroffenen Dateien veraendern.
- PRs ausschliesslich mit **Squash and merge** zusammenfuehren. So entsteht auf
  `master` ein aussagekraeftiger Commit pro abgeschlossenem PR. Den PR-Titel als
  Squash-Commit-Titel und eine kurze Beschreibung des Ergebnisses verwenden,
  keine Liste saemtlicher Zwischencommits.
- Ein Merge braucht einen ausdruecklichen Nutzerauftrag. Die Einrichtung von
  Regeln oder die Bearbeitung eines PRs ist kein Merge-Auftrag.
- Versionstags und Releases fuer sinnvolle, abgeschlossene Entwicklungsstaende
  verwenden und nur auf Auftrag anlegen.

## Schutz von master

Das aktive GitHub-Ruleset fuer `refs/heads/master` verlangt einen Pull Request,
blockiert Force-Pushes und Branch-Loeschung und erlaubt nur Squash-Merges.
Es gibt keine Bypass-Ausnahmen und keine Pflicht zur Freigabe durch eine zweite
Person. Schutzregeln nicht umgehen oder ohne Auftrag abschwaechen.
