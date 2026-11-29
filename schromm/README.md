# Schrom

Welche Session war dat noch ens?

Kölsches Musikspiel für 1 bis 6 Teams. Jedes Team hat einen Bierdeckel: Team 1 rot, Team 2 lila, Team 3 grün (danach im Wechsel). Jeder Treffer ist ein Schrom (Strich), mehrere sind Schrööm. Wer zuerst 10 Schrööm hat, gewinnt.

Statische Website: alles liegt in `index.html` plus Grafiken in `img/`.

## Spielarten

| Spielart | Steht da | Raten | Schrööm pro Song |
| --- | --- | --- | --- |
| Klassisch | nichts | Jahr, Interpret, Titel | bis 3 |
| Song erkennen | nichts | Interpret, Titel | bis 2 |
| Titel raten | Interpret | Titel | 1 |
| Interpret raten | Titel | Interpret | 1 |
| Nur das Jahr | Interpret, Titel | Jahr | 1 |
| Mix | wechselt zwischen Klassisch, Titel raten, Interpret raten | | |

Den Zeitstrahl gibt es nur, wenn das Jahr geraten wird. Die Startkarte zählt nicht.

## Kamelle und Hör-Uhr

Neben den Play-Knöpfen steht ein Kölsch. Jeder Song bringt ein volles Glas, das sich während 30 Sekunden Wiedergabe leert; darunter laufen die Sekunden mit.

- Antwort rufen und **„Han ich jesaat!“** tippen. Der Song läuft weiter, Uhr und Knopf zeigen den Zeitpunkt. Bei „Nur das Jahr“ zählt das Tippen auf die Lücke.
- Gesagt, bevor das Kölsch unter die Kamelle links am Glas sinkt, und **alles** richtig: 1 Kamelle. Die Kamelle steht nur da, solange die Zeit läuft. Grenze: 8 Sekunden bei einer Sache, 15 Sekunden bei zwei oder drei.
- **2 Kamelle** überspringen einen Song.
- Beim ersten Spiel erklärt ein Hinweis das einmal.

## Grafiken

| Datei | Inhalt |
| --- | --- |
| `img/deckel-0.webp` bis `deckel-10.webp` | roter Deckel mit 0 bis 10 Schrööm |
| `img/deckel-lila-0.webp` bis `deckel-lila-10.webp` | lila Deckel mit 0 bis 10 Schrööm |
| `img/deckel-gruen-0.webp` bis `deckel-gruen-10.webp` | grüner Deckel, Striche aus dem roten Satz übertragen |
| `img/kamelle.webp` | Kamell |
| `img/glas-0.webp` bis `glas-9.webp` | Kölschstange von voll bis leer |
| `img/logo.webp`, `logo-klein.webp`, `icon.png` | Logo |

Die Bilder wurden vor Grünhintergrund erzeugt und freigestellt.

## Speicher

Eigener Bereich `sr_`. Songliste und Einstellungen werden beim ersten Start einmalig aus Trömmelche übernommen (gleiche Origin auf GitHub Pages), Spotify-Anmeldungen nicht.

## Veröffentlichen

Settings → Pages → Branch `main`, Ordner `/ (root)`. Für Spotify die neue Pages-Adresse als Redirect URI eintragen.

## Prüfungen

`node tests/game.test.cjs`
