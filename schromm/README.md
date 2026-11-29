# Schrom

Welche Session war dat noch ens?

Kölsches Musikspiel für 1 bis 6 Teams. Jedes Team hat einen Bierdeckel, Team 1 mit rotem, Team 2 mit lila Rand (danach im Wechsel). Je nach Modus gibt es einen Schrom (Strich) für das richtig eingeordnete Jahr sowie für den richtig genannten Interpreten und Titel. Wer zuerst 10 Schrööm hat, gewinnt. Auf der Rätselkarte steht ein Kölsch als Hör-Uhr: Jeder Song bringt ein volles Glas, das sich während 30 Sekunden Wiedergabe leert. Leer heißt: raten!

Statische Website: alles liegt in `index.html` plus Grafiken in `img/`. Spiellogik, Modi und Songliste stammen aus Trömmelche.

## Wertung

| Modus | Schrööm pro Song |
| --- | --- |
| Klassisch | Jahr, Interpret, Titel (bis 3) |
| Nur Titel raten | Jahr, Titel (bis 2) |
| Nur Interpret raten | Jahr, Interpret (bis 2) |
| Mix | wechselt |
| Nur das Jahr | Jahr (1) |
| Ohne Zeitstrahl | Interpret, Titel (bis 2) |

Die Startkarte zählt nicht. Jeder Treffer bei Interpret oder Titel gibt zusätzlich 1 Kamelle; 3 Kamelle überspringen einen Song.

## Grafiken

| Datei | Inhalt |
| --- | --- |
| `img/deckel-0.webp` bis `deckel-10.webp` | roter Deckel mit 0 bis 10 Schrööm |
| `img/deckel-lila-0.webp` bis `deckel-lila-10.webp` | lila Deckel mit 0 bis 10 Schrööm |
| `img/glas-0.webp` bis `glas-9.webp` | Kölschstange von voll bis leer |
| `img/logo.webp`, `logo-klein.webp`, `icon.png` | Logo |

Die Bilder wurden vor Grünhintergrund erzeugt und freigestellt.

## Speicher

Eigener Bereich `sr_`. Songliste und Einstellungen werden beim ersten Start einmalig aus Trömmelche übernommen (gleiche Origin auf GitHub Pages), Spotify-Anmeldungen nicht.

## Veröffentlichen

Settings → Pages → Branch `main`, Ordner `/ (root)`. Für Spotify die neue Pages-Adresse als Redirect URI eintragen.

## Prüfungen

`node tests/game.test.cjs`
