# Flaggenspiel: Flaggen nachbauen

Ein Browserspiel, in dem du Flaggen aus dem Gedächtnis nachbaust. Das Spiel vergleicht deinen Nachbau mit dem Original und gibt dir Punkte für die Übereinstimmung.

**[Jetzt spielen](https://otterstokstaartje.github.io/flaggenspiel-flaggen-nachbauen/)**

Dieses Projekt wurde mit [Claude](https://claude.com), der KI von Anthropic, gemacht.

![Startseite mit wehenden Flaggen](bilder/start.png)

## So wird gespielt

1. Du bekommst ein Land genannt.
2. Du wählst ein Muster, färbst die Flächen und setzt Symbole wie Stern, Halbmond oder Ahornblatt.
3. Das Spiel legt deinen Nachbau über das Original, zeigt die Abweichungen in Rot und berechnet die Übereinstimmung in Prozent.

Eine Runde besteht aus 5 Flaggen. Du kannst auch einzelne Flaggen üben.

![Editor mit der Flagge von Honduras](bilder/editor.png)

## Was drin ist

- 105 Flaggen in drei Stufen: Leicht, Mittel und Schwer
- Symbole zum Verschieben, Vergrössern, Drehen, Kopieren und Löschen
- Fertige Stern-Anordnungen, zum Beispiel für Honduras und China
- Bestenliste mit den 10 besten Runden pro Stufe
- Läuft auf Computer und Handy, mit hellem und dunklem Design

## Punkte

| | Punkte |
|---|---|
| Übereinstimmung | 10 pro Prozent, höchstens 1000 |
| Tempobonus ab 80 % Übereinstimmung | bis zu 100 |
| Original kurz zeigen | −100 pro Mal |

## Tastatur

| Taste | Wirkung |
|---|---|
| Ctrl+C, Ctrl+V, Ctrl+X | Symbol kopieren, einfügen, ausschneiden |
| Ctrl+Z, Ctrl+Y | Rückgängig, wiederholen |
| Pfeiltasten | Symbol verschieben, mit Shift in grösseren Schritten |
| Delete | Symbol löschen |

## Daten

Bestenliste und Rekorde werden nur im Browser auf deinem Gerät gespeichert. Es gibt keinen Server und kein Konto. Die Schriften werden von Google Fonts geladen.

## Technik

Das ganze Spiel steckt in `index.html`, ohne Build-Schritt. Zum lokalen Spielen genügt es, die Datei im Browser zu öffnen.

Die Flaggen sind auf das Format 3:2 vereinheitlicht und in Farben und Details leicht vereinfacht. Ahornblatt, Doppeladler, Zeder und Dreizack stammen aus [flag-icons](https://github.com/lipis/flag-icons) (MIT-Lizenz, siehe [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt)).
