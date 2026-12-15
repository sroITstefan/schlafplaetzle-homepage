# Geräte- und Responsive-Test

## Pflicht vor Veröffentlichung

Die Homepage vor jedem größeren Layout- oder CSS-Update auf verschiedenen Gerätebreiten testen:

- 360 x 800 px: kleines Smartphone
- 390 x 844 px: modernes Smartphone
- 768 x 1024 px: Tablet
- 1440 x 900 px: Desktop

## Prüfkriterien

- Keine horizontale Seitenscrollleiste
- Überschriften und Text passen in ihre Container
- Navigation und Buttons sind vollständig bedienbar
- Zimmer-, Preis-, Umgebungs- und Ausflugskarten werden als ein- oder zweispaltiges Raster dargestellt
- Bilder laden vollständig
- Karte und Kontaktbereich sind erreichbar
- Keine überlappenden Elemente

## Wiederholbare Browserprüfung

Mit den Browser-Entwicklerwerkzeugen zunächst die Breite auf die Gerätewerte setzen und bei jeder Ansicht prüfen:

```text
document.documentElement.scrollWidth > document.documentElement.clientWidth
```

Bei `true` liegt horizontaler Überlauf vor und muss vor der Veröffentlichung behoben werden.

## Dokumentierte Prüfung vom 11.12.2026

- 1440 x 900: kein horizontaler Überlauf; Hero-Bild geladen
- 768 x 1024: kein horizontaler Überlauf; mobile Navigation reduziert
- 390 x 844: kein horizontaler Überlauf; einspaltiges Umgebungsraster
- 360 x 800: kein horizontaler Überlauf nach Korrektur des Umgebungs- und Einleitungsraster

## Automatisierte Prüfung vom 15.12.2026

- Startseite, Impressum und Datenschutz in Chrome bei 360 x 800, 390 x 844, 768 x 1024 und 1440 x 900 geprüft.
- Kein horizontaler Überlauf oder erkennbarer Textüberlauf; lokale Bilder und interne Sprungziele vorhanden.
- Die OpenStreetMap-Adresse antwortete mit HTTP 200. Die externe Karte wurde im Layouttest blockiert und nicht auf vollständige Darstellung geprüft.
- Die Prüfung emuliert Bildschirmgrößen; sie ersetzt keine Prüfung auf echten Geräten oder die Prüfung externer Buchungs- und Kontaktabläufe.
