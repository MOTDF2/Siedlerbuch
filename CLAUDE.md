# Siedlerbuch – Projektgedächtnis

Private Offline-PWA für Siedler-Spielabende: Mitglieder, Gruppen, Partien, Statistik (Gruppe und Mitglied).
Ein Gerät, kein Login, kein Sync (Entscheid 14.12.2026). Zielgeräte: iPhone und Android.

- Hosting: GitHub Pages, `https://motdf2.github.io/Siedlerbuch/` (grosses S, klein geschrieben = 404; Repo muss öffentlich sein)
- Erstellt nach Skill `app-handy-offline`

## Dateien
`index.html` (gesamte App), `sw.js`, `manifest.json`, `icon-192.png`, `icon-512.png`, `CLAUDE.md`
`.nojekyll` (leer): GitHub Pages liefert die Dateien direkt aus, ohne Jekyll-Build. Der Build ist am 22.12.2026 an einer GitHub-Störung gescheitert und wird nicht gebraucht.

## Pflichtschritte bei jeder Änderung
1. `CACHE_NAME` in `sw.js` hochzählen (`siedlerbuch-vN`); die App zeigt die Version daraus an.
2. Prüfskript (`check_app.py`) ohne Fehler, Browsertest 390 × 844.
3. Diese Datei nachführen.

## Git-Ablauf
Aktuellen `main` holen → Branch → Commit (deutsch, mit Version) → PR gegen `main` → selbst mergen, wenn Prüfung grün.
PR per REST: `gh api repos/MOTDF2/siedlerbuch/pulls ...`, Merge per `gh api -X PUT .../pulls/<nr>/merge`.

## Datenmodell (IndexedDB `siedlerbuch-db`, Store `kv` – Name und Keys NIE ändern)
- `members`: `[{id, name, color, archived, created}]` – `color` = Spielfarben-ID (Vorschlag)
- `groups`: `[{id, name, memberIds[], vpTarget, expansions[], created}]`
- `games`: `[{id, date 'YYYY-MM-DD', groupId, expansions[], vpTarget, durationMin|null,
  players:[{memberId, color, points, devPoints|null}], winnerId, longestRoadId, largestArmyId, notes, created, updated}]`
  – Reihenfolge von `players` = Sitzreihenfolge, Index 0 = Startspieler
- `settings`: `{lastBackup, backupReminderDays, eloEnabled}` – Erinnerung in Tagen, Standard 90, 0 = aus; Elo-Anzeige Standard an
Neue Felder immer optional (`Object.assign(createX(), alt)` in `normalize()`).

## Backup-Format
`{app:'siedlerbuch', version:1, exported, data:{members, groups, games, settings}}`. Import prüft `app` und `version`, zählt übersprungene Einträge, fragt vor Überschreiben.

## Fachregeln
- Grundspiel immer; Erweiterungen (Seefahrer, Städte & Ritter, Händler & Barbaren, Entdecker & Piraten, 5–6 Spieler) als Mehrfachauswahl.
- Spielfarben: Rot, Blau, Weiss, Orange, Grün, Braun.
- Sieger: automatisch höchste Punktzahl, bei Gleichstand manuell; manuelle Wahl hat Vorrang. Beim Bearbeiten folgt der Sieger den Punkten, solange er der Automatik entspricht (v9); sonst Warnhinweis, wenn jemand mehr Punkte hat.
- Mitglied mit Partien nicht löschbar → archivieren. Gruppe mit Partien nicht löschbar.
- Teilnehmer: bei neuer Partie nichts vorausgewählt; nur Gruppenmitglieder, in Sitzreihenfolge antippen (keine Gäste mehr, v3). Alte Partien mit Gästen bleiben gültig.
- Spielerzeile einzeilig: Platz · Name · Farbknopf (öffnet Farbwahl, belegte Farbe wird getauscht) · Punkte · ↑ ↓.
- Schlussrang: Sieger = 1, übrige nach Punkten (gleiche Punkte = gleicher Rang).
- Kopf an Kopf: «vorne» = besserer Schlussrang; in Prozent, grün wenn häufiger vorne, rot wenn häufiger hinten.

## Statistik
Filter: Gruppe, Jahr, Variante (alle / nur Grundspiel / mit Erweiterung X).
Gruppe: Kennzahlen, Rangliste (Siegquote; unter 5 Partien in der Auswahl am Schluss und ohne 🏆, `MIN_RANKED`, v9), Verlaufsdiagramm (SVG), Startposition → Schlussrang (alle Positionen), Sonderkarten und Sieg, Sonderkarten pro Spieler.
Mitglied: Kennzahlen (inkl. Ø Rang), Siegesserie (aktuell/beste), Form (letzte 10 als Punktreihe, Form- vs. Gesamtquote), Startposition, Kopf an Kopf, Sonderkarten.
Gruppe (v4): Form-Tabelle pro Spieler nach «Siege im Verlauf».
Kopf an Kopf (v4): sortiert nach «vorne» absteigend; vorne >50% grün, <50% rot; hinten <50% grün, >50% rot; Name in Farbe von «vorne»; genau 50% Standardfarbe.
Sonderkarten (Gruppe und Mitglied): nur Prozentangaben (v4).
Mitglied-Auswahl: Optgroups «Aktiv» / «Archiviert». Titel Gruppenbild/-PDF enthält den Gruppennamen.
Teilen: beide Ansichten als PNG oder PDF. Statistik wird als «Blöcke» beschrieben (`blocksHTML` für Bildschirm, `drawReport` für Canvas); PDF = eigener Mini-Writer mit JPEG (DCTDecode), vorab erzeugt.
Partienliste: Spieler auf zwei Zeilen (oben ceil(n/2)). Version nur unter «Mehr».

## Spontane Partien (v8)
- Partie mit `groupId: ''` = spontan (kein Datenumbau). Tipp auf + öffnet Auswahlfenster: «Spontane Partie» zuoberst, darunter Gruppen nach zuletzt gespielt.
- Gruppe ist in der Maske nur Text, nicht änderbar. Ausnahme: spontane Partie beim Bearbeiten «Einer Gruppe zuweisen» (nicht umkehrbar; Nicht-Mitglieder bleiben als Gast).
- Spontan: alle aktiven Mitglieder wählbar + «+ Neues Mitglied» (nur Name) direkt in der Maske.
- Filter Partien/Statistik: Option «Spontane Partien» (`__spontan`); «Alle Gruppen» enthält sie.
- Elo spontaner Partien: über alle Partien (Formular und ▲/▼ in der Liste).

## Datensicherheit (v9)
- `Storage` reicht Fehler weiter. Lesefehler beim Start → Sperrbildschirm `loadError`, `save()` schreibt nichts (sonst würde der Bestand mit leeren Daten überschrieben).
- `save()` schreibt alle Keys in einer Transaktion und liefert true/false; bei Fehler Meldung und Rückkehr zum gespeicherten Stand. Aufrufer schliessen das Formular nur bei true.
- Sichern/Löschen laufen über `once()` (Schutz vor Doppeltipp). «Abbrechen» im Partie-Formular fragt nach, wenn etwas geändert wurde.
- `sw.js`: `install` ohne `catch`, damit ein abgebrochenes Update den alten Cache nicht löscht.
- Dauer: Minuten oder `1:30` / `1h30` (`parseDuration`).

## Punkte aus Entwicklungskarten (v10)
- `players[].devPoints` = Anteil von `points` («davon»), nie dazuzählen. Sieger, Schlussrang und Elo rechnen unverändert mit `points`. Sichern verweigert `devPoints > points`.
- Neue Partien: alle Felder mit 0 vorausgefüllt (v11, Wunsch Gregi), immer erfasst. 0 verschwindet beim Antippen und kommt zurück, wenn das Feld leer bleibt.
- `null` = nicht erfasst (alle Partien vor v10), nie als 0 werten, auch nicht beim Bearbeiten aus anderem Grund (`devOpen`). Sobald ein Feld einer Partie ausgefüllt ist, werden leere Felder beim Sichern zu 0.
- Eingabe als eigener Block unter den Spielerzeilen (diese bleiben einzeilig). Partienliste: 🃏n ab 1 Punkt. CSV-Spalte «davon Entwicklungskarten».
- Statistik nur über erfasste Partien, Blöcke ausgeblendet, wenn keine erfasst: Gruppe «Entwicklungskarten und Sieg» und «… pro Spieler», Mitglied «Entwicklungskarten».
- `sw.js` löscht seit v10 nur noch Caches mit Präfix `siedlerbuch-v` (andere Apps teilen dieselbe Herkunft).

## Elo (v5)
Immer berechnet (`computeElo`, nicht gespeichert), über die gefilterten Partien chronologisch. Start 1000, K = 32, pro Duell K/(n-1); paarweise Duelle nach Schlussrang, gleicher Rang = Remis. Schalter unter «Mehr» blendet nur die Anzeige ein/aus. Gruppe: Elo-Rangliste mit ▲/▼ letzte Partie + Elo-Verlauf. Mitglied: aktuelle Elo, Veränderung, Rang, Höchst-/Tiefstwert, Verlauf.
v6: Info-Erklärung (details) unter «Mehr». Mitgliederliste: Elo über alle Partien in Klammern. Partie-Formular: Elo über alle Partien der Gruppe (Entwurf an Datumsposition, `draftElo`); neu = Elo vorher beim Namen, bearbeiten = Elo nachher; aufklappbare Tabelle vorher/Veränderung/nachher (erst wenn alle Punkte + Sieger). Partienliste: ▲/▼ pro Spieler (pro Gruppe gerechnet, `computeElo().byGame`). Elo-Tabellen sind Blöcke und daher im Bild/PDF; `eloEnabled` liegt in `settings` und ist im Backup.

## Bewusst entfernt (nicht wieder einbauen)
- v3: Knappste Partien (Gruppe), Statistik nach Spielfarbe (Mitglied), «Letzte Partien»-Leiste, Version in der Kopfzeile, Gäste bei neuen Partien.

## Icon
v7 (15.12.2026): Rohstoffrad (5 Rohstoffe um rote Siedlung, blauer Hintergrund), mit Higgsfield (GPT Image 2.6) erzeugt, von Gregi gewählt (Quelle: Siedlerbuch.png, 1024 px).
Früher v2: rote Siedlung auf Getreide-Hexfeld, blaues Meer. Selbst gezeichnet (Pillow-Skript, Entwürfe im Projektordner `siedlerbuch/icon-entwuerfe/`), kein offizielles Artwork.

## Offene Punkte / Ideen
- Gruppenstatistik-Vorschläge (v3 genannt, nicht gebaut): Saison-/Jahressieger, Nemesis/Lieblingsgegner, Ø Siegerpunkte und Vorsprung, Partien pro Monat, Dauer nach Spieleranzahl, Variantenvergleich.
- Live-Würfeltracker, Spielabend-Modus, Elo-Wertung, Abzeichen, Foto vom Brett (eigener Object Store, ArrayBuffer).
