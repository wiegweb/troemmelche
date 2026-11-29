# Schrom

Welche Session war dat noch ens?

Kölsches Musikspiel für 1 bis 6 Teams. Jedes Team hat einen Bierdeckel. Für jeden richtig eingeordneten Song gibt es einen Schrom (Strich), mehrere sind Schrööm. Auf der Rätselkarte steht ein Kölsch als Hör-Uhr: Jeder Song bringt ein volles Glas, das sich während 30 Sekunden Wiedergabe leert. Leer heißt: raten!

Statische Website: alles liegt in `index.html` plus Grafiken in `img/`. Spiellogik, Modi und Songliste stammen aus Trömmelche.

## Grafiken

| Datei | Inhalt |
| --- | --- |
| `img/deckel-0.webp` bis `deckel-10.webp` | Bierdeckel mit 0 bis 10 Schrööm (ab 11 mit Zähler) |
| `img/glas-0.webp` bis `glas-9.webp` | Kölschstange von voll bis leer |
| `img/logo.webp`, `logo-klein.webp`, `icon.png` | Logo |

Die Bilder wurden vor Grünhintergrund erzeugt und freigestellt.

## Speicher

Eigener Bereich `sr_`. Songliste und Einstellungen werden beim ersten Start einmalig aus Trömmelche übernommen (gleiche Origin auf GitHub Pages), Spotify-Anmeldungen nicht.

## Veröffentlichen

Settings → Pages → Branch `main`, Ordner `/ (root)`. Für Spotify die neue Pages-Adresse als Redirect URI eintragen.

## Prüfungen

`node tests/game.test.cjs`
