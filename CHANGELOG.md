# Changelog

## 1.5.0
- Drehregler kann die Lautstärke von Apple Music regeln, damit auch die von AirPlay-Lautsprechern (Now Playing: *Drehen → Lautstärke Apple Music*; Lautstärke-Aktion: *Regelt → Apple Music*)
- Beim Drehen zeigt das Now-Playing-Display kurz die Lautstärke statt des Fortschritts
- Now Playing kann per Drehen auch die Windows-Lautstärke regeln

## 1.4.0
- Albumcover robuster: mehrere Versuche über die Windows-Mediensteuerung, Fallback über die iTunes Search API
- Neue Aktionen: Lautstärke (Display), Zufallswiedergabe, Wiederholen, Apple Music öffnen
- Tastenbilder für Weiter/Zurück im einheitlichen Stil (Segoe Fluent Icons)

## 1.3.0
- Fix: Wiedergabe wurde nicht erkannt, weil das Einlesen der Befehle unter Windows PowerShell 5.1 blockierte

## 1.2.0
- Hilfsskript startet auch bei eingeschränkter PowerShell-Ausführungsrichtlinie
- Diagnose-Ausgaben im `plugin.log` (PowerShell-Version, Sprachmodus, gefundene Medien-Apps)

## 1.1.0
- Display komplett neu im Apple-Music-Stil: weichgezeichnetes Cover als Hintergrund, abgerundetes Artwork, Laufschrift, Restzeit

## 1.0.0
- Erste Version: Now Playing auf dem Display, Play/Pause mit Cover, Weiter, Zurück
