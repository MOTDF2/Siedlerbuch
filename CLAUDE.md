# Siedlerbuch – Projektgedächtnis

Private Offline-PWA für Siedler-Spielabende: Mitglieder, Gruppen, Partien, Statistik (Gruppe und Mitglied).
Ein Gerät, kein Login, kein Sync (Entscheid 14.12.2026). Zielgeräte: iPhone und Android.

- Hosting: GitHub Pages, `https://motdf2.github.io/siedlerbuch/` (Repo muss öffentlich sein)
- Erstellt nach Skill `app-handy-offline`

## Dateien
`index.html` (gesamte App), `sw.js`, `manifest.json`, `icon-192.png`, `icon-512.png`, `CLAUDE.md`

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
  players:[{memberId, color, points}], winnerId, longestRoadId, largestArmyId, notes, created, updated}]`
  – Reihenfolge von `players` = Sitzreihenfolge, Index 0 = Startspieler
- `settings`: `{lastBackup}`
Neue Felder immer optional (`Object.assign(createX(), alt)` in `normalize()`).

## Backup-Format
`{app:'siedlerbuch', version:1, exported, data:{members, groups, games, settings}}`. Import prüft `app` und `version`, zählt übersprungene Einträge, fragt vor Überschreiben.

## Fachregeln
- Grundspiel immer; Erweiterungen (Seefahrer, Städte & Ritter, Händler & Barbaren, Entdecker & Piraten, 5–6 Spieler) als Mehrfachauswahl.
- Spielfarben: Rot, Blau, Weiss, Orange, Grün, Braun.
- Sieger: automatisch höchste Punktzahl, bei Gleichstand manuell; manuelle Wahl hat Vorrang.
- Mitglied mit Partien nicht löschbar → archivieren. Gruppe mit Partien nicht löschbar.
- Gäste: Mitglieder ausserhalb der Gruppe können an einer Partie teilnehmen.
- Kopf an Kopf: «vorne» = gewonnen oder mehr Punkte (Sieger zählt immer als vorne).

## Statistik
Filter: Gruppe, Jahr, Variante (alle / nur Grundspiel / mit Erweiterung X).
Gruppe: Kennzahlen, Rangliste (Siegquote), Verlaufsdiagramm (SVG), Startspielervorteil, Sonderkarten → Sieg, knappste Partien, Rangliste als PNG teilen.
Mitglied: Kennzahlen, letzte 10, Serien, Startposition, Spielfarbe, Kopf an Kopf, Sonderkarten.

## Icon
v2 (15.12.2026): rote Siedlung auf Getreide-Hexfeld, blaues Meer. Selbst gezeichnet (Pillow-Skript, Entwürfe im Projektordner `siedlerbuch/icon-entwuerfe/`), kein offizielles Artwork.

## Offene Punkte / Ideen Version 2
- Live-Würfeltracker, Spielabend-Modus, Elo-Wertung, Abzeichen, Foto vom Brett (eigener Object Store, ArrayBuffer).
