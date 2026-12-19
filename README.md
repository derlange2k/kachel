# kachel – skindesigner-Skin im Stil von Windows 10 Mobile

Flache Kacheln in einer Akzentfarbe auf schwarzem Grund, Listen als „Pivot“ mit großer, leichter Überschrift, unten eine App-Leiste mit runden Farbtasten-Knöpfen. Alle Symbole sind selbst gezeichnet, es werden keine Microsoft-Grafiken verwendet.

- **Startseite:** links die Menüpunkte als breite Akzent-Kacheln (Auswahl mit weißem Rahmen), rechts Live-Kacheln für „jetzt läuft“, Uhr, Speicher, Timer, zuletzt aufgenommen und Auslastung.
- **Programm, Kanäle, Timer, Aufnahmen:** links eine große Live-Kachel mit Logo, Titel, Zeit und Beschreibung zur Auswahl, rechts bis zu acht breite Kacheln untereinander. Hoch/Runter geht von Kachel zu Kachel, Links/Rechts blättert seitenweise.
  - Programm: Fortschrittsbalken, rotes Quadrat für einen Timer, oranges für einen teilweise passenden.
  - Kanäle: laufende Sendung und Kanalnummer, in der großen Kachel zusätzlich „als nächstes“.
  - Timer: Kennzeichen REC bei laufender Aufnahme, inaktive Timer sind grau.
  - Aufnahmen: Ordner mit Anzahl, Aufnahmen mit Datum, Länge, „neu“ und Balken für den gesehenen Teil.
- **Kanalinfo und Wiedergabe:** flacher Balken unten mit quadratischer Akzent-Kachel (Logo bzw. Wiedergabesymbol), Kennzeichen REC, TXT, Dolby, 16:9, HD und Schloss.
- **Lautstärke** als Flyout oben links, **Meldungen** als Banner am oberen Rand.
- **Themen:** Kobalt (Standard), Rot, Grün, Orange und Hell.

Schrift: **Selawik** (Microsofts freier Segoe-Ersatz, SIL Open Font License), Schnitte Light, Semilight, Regular, Semibold und Bold. Sie liegt im Ordner `fonts/selawik` bei (Release 1.01 von github.com/microsoft/Selawik, Lizenz in `LICENSE.txt`).

## Screenshots

**Startseite**

![Startseite](screenshots/hauptmenue.jpg)

**Kanalinfo**

![Kanalinfo](screenshots/kanalinfo.jpg)

**Programm – Jetzt**

![Programm – Jetzt](screenshots/programm_jetzt.jpg)

**Kanäle**

![Kanäle](screenshots/kanaele.jpg)

**Aufzeichnungen**

![Aufzeichnungen](screenshots/aufzeichnungen.jpg)

**Einstellungen**

![Einstellungen](screenshots/einstellungen.jpg)

## Installation

```
cp -r kachel  /usr/share/vdr/plugins/skindesigner/skins/
cp themes/*   /var/lib/vdr/themes/
mkdir -p /usr/local/share/fonts/selawik
cp fonts/selawik/*.ttf /usr/local/share/fonts/selawik/
fc-cache -f
```

Nach dem Installieren der Schrift VDR neu starten.

Danach im skindesigner-Setup den Skin „kachel“ wählen.

## Lizenz und Hinweise

- **Lizenz:** GPL-2.0-or-later (Text in `COPYING`). Die Schrift Selawik steht unter der SIL Open Font License (`fonts/selawik/LICENSE.txt`).
- **Gestaltung:** Der Skin ist eine eigenständige Nachempfindung des Stils von Windows 10 Mobile. Er stammt nicht von Microsoft und enthält keine Microsoft-Grafiken. Alle Symbole und das XML sind neu geschrieben. „Windows“ ist eine Marke der Microsoft Corporation.
