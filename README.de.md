# Tiefenlicht

[English](README.md) · **Deutsch**

Eine Demo von Hans Schnorrenberger, geschrieben in
[Drachenhauch](https://github.com/HasoSchno70/Drachenhauch): viereinhalb
Minuten Trance zum Träumen. Die Reise beginnt auf dem Mondmeer, taucht hinab
zu den Quallen, führt durch einen Schwarm aus fünftausend Fischen zu einem
singenden Wal, mit ihm durch die Oberfläche in den Sternenhimmel und über
eine leuchtende Wiese bis ins Morgenlicht. Jeder Ton und jedes Bild wird
gerechnet: Im Programm steckt keine Tonaufnahme und keine Bilddatei.

**▶ Im Browser ansehen: https://hasoschno70.github.io/Tiefenlicht/**

Einmal klicken zum Starten (Browser spielen Ton erst nach einem Klick),
Kopfhörer aufsetzen, ⛶ für Vollbild. Beim ersten Mal lädt die Seite etwa
20 MB.

![Der Wal zwischen den Sternen](bilder/08_sterne.jpg)

## Die Reise

| | |
|---|---|
| ![Mondmeer](bilder/01_mondmeer.jpg) | ![Abtauchen](bilder/02_abtauchen.jpg) |
| **Das Mondmeer** -- Klavier und Flächen, weit weg | **Abtauchen** -- durch Licht und Blasen, der erste Walruf, dumpf die Bassdrum |
| ![Quallen](bilder/03_quallen.jpg) | ![Der Schwarm](bilder/04_schwarm.jpg) |
| **Quallen** -- sie schwimmen mit dem Schlag, der Bass setzt ein | **Der Schwarm** -- das Thema; fünftausend Fische werden Strudel, Kugel, Doppelhelix ... |
| ![Ein Wal aus Fischen](bilder/05_fischwal.jpg) | ![Der Wal](bilder/06_wal.jpg) |
| ... **und ein Wal** | **Der Wal** -- die Ruhe: Klavier, Chor und Walgesang, dann der Aufstieg |
| ![Der Sprung](bilder/07_sprung.jpg) | ![Die Wiese](bilder/09_wiese.jpg) |
| **Der Sprung** -- er bricht aus dem Meer, dass es spritzt, und schwimmt weiter in den Himmel | **Die Wiese** -- schwerelos, eine Wiese aus Licht |
| ![Morgen](bilder/10_morgen.jpg) | ![Abspann](bilder/11_abspann.jpg) |
| **Der Morgen** -- das Thema über hellen Akkorden, drei Wale über den Wolken | **Der Schluss** -- das Klavier allein, ein letzter Gruß mit der Fluke im Mondlicht |

## Wie sie gemacht ist

* **Musik:** fis-Moll, 130 Schläge je Minute. Das Programm rechnet jeden
  einzelnen Abtastwert selbst: Sägezahn-Schwärme ohne Nebenfrequenzen,
  gleitende Filter, ein Chor aus Formanten, Klavier und Glas aus Teiltönen,
  Ping-Pong-Echo, ein Hall aus acht verkoppelten Verzögerungen, Kompressor
  und Limiter -- ein ganzes Studio in Drachenhauch.
* **Bilder:** Jede Szene ist ein Fragment-Shader. Der Wal ist eine Formel:
  ein Abstandsfeld mit Schwimmwelle, biegsamem Rücken, schlagenden Flossen
  und leuchtender Zeichnung. Die Fische sind echte 3D-Körper in nur zwei
  Zeichenaufrufen; wo jeder schwimmt, wird in jedem Bild neu gerechnet.
* **Alles liest die Noten:** Die Bilder hören der Musik nicht zu, sie lesen
  dieselbe Partitur wie die Instrumente -- wann die Bassdrum schlägt, welcher
  Ton des Themas klingt, wann ein Wal ruft.

## Browser und PC

Am PC rechnet die Demo ihre Musik beim ersten Start, auf allen
Prozessorkernen nebeneinander. Im Browser gibt es weder die Kerne noch den
Maschinencode dafür, darum bringt diese Seite die fertige Musik mit
(`tiefenlicht.mp3`), geschrieben von demselben Programm. Die Bilder werden
auch hier live gerechnet; der Schwarm hat im Browser dreitausend Fische
statt fünftausend, und Szenen, die zu langsam laufen, stellen ihre Güte von
selbst zurück. Vor dem ersten Bild übersetzt der Browser alle Szenen, das
dauert ein paar Sekunden.

Das Original für den PC gehört zu Drachenhauch:
[examples/tiefenlicht](https://github.com/HasoSchno70/Drachenhauch/tree/main/examples/tiefenlicht).

## Was in diesem Repository liegt

Die Browser-Fassung: die Drachenhauch-Laufzeit `dhrt` als WebAssembly
(`dhrt.wasm`, `dhrt.js`, `dhrt.data` mit den Shadern), die Musik und der
Quelltext `program.dh`, den die Seite beim Start im Browser übersetzt. Zum
Ausprobieren am eigenen Rechner den Ordner mit einem beliebigen Webserver
ausliefern, zum Beispiel `python -m http.server`, und die Seite öffnen.

Die Lizenzen der Bibliotheken in `dhrt.wasm` stehen in
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

## Lizenz

Wahlweise [MIT](LICENSE-MIT) oder [Apache 2.0](LICENSE-APACHE). Die
Bibliotheken in `dhrt.wasm` behalten ihre eigenen Lizenzen, siehe oben.
