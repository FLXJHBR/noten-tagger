# Noten-Tagger

Website zum Benennen und Taggen eingescannter Noten, mit Export für die Noten-App MobileSheets.

**Öffnen:** https://flxjhbr.github.io/noten-tagger/

## Funktionen

- PDFs und Bilder einzeln oder als ganzen Ordner laden
- Kapelle, Genre, Stimme, Komponist und eigene Attribute per Klick vergeben
- Attribute auf die nächsten Scans oder alle folgenden übertragen
- PDFs mit mehreren Stücken aufteilen
- Originaldateien direkt im Ordner umbenennen (nur Chrome oder Edge am PC)
- Export als einzelne PDFs oder als Sammel-PDF mit CSV für MobileSheets

## Ablauf

1. Scans über „Ordner öffnen“ oder „Scans hinzufügen“ laden.
2. Titel eingeben, Attribute anklicken und mit „Fertig, nächstes Stück“ bestätigen.
3. Über „Exportieren“ die gewünschte Ausgabe wählen und starten.

Für den Import mit allen Angaben das Paket entpacken und in MobileSheets „CSV or PDF Bookmarks“ wählen.

## Daten

Noten und Attribute bleiben im Browser und werden nicht hochgeladen. Über „Attribute sichern“ lassen sich die Attribute als Datei speichern und auf anderen Geräten laden.

## Technik

Die Anwendung besteht nur aus `index.html` und braucht keinen Build-Schritt. [PDF.js](https://mozilla.github.io/pdf.js/) und [pdf-lib](https://pdf-lib.js.org/) werden über jsDelivr geladen, daher ist eine Internetverbindung nötig. Änderungen am Zweig `main` veröffentlicht GitHub Pages automatisch.
