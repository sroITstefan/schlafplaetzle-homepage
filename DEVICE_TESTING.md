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
document.documentElement.scrollWidth <= document.documentElement.clientWidth
```

Bei `true` liegt horizontaler Überlauf vor und muss vor der Veröffentlichung behoben werden.

## Dokumentierte Prüfung vom 11.12.2026

- 1440 x 900: kein horizontaler Überlauf; Hero-Bild geladen
- 768 x 1024: kein horizontaler Überlauf; mobile Navigation reduziert
- 390 x 844: kein horizontaler Überlauf; einspaltiges Umgebungsraster
- 360 x 800: kein horizontaler Überlauf nach Korrektur des Umgebungs- und Einleitungsraster
