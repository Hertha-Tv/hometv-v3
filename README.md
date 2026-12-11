# German4K Ultra

Komplett neu aufgebaute TV-App für Android TV / Fire TV – als eigenständiges Projekt nach der Architektur der Referenz-App (German4K Ultra), mit Fokus auf **schnelle Ladezeiten auf normalen Fire-TV-Sticks**.

## Architektur

- `tv.own.owntv` – Paket wie die Vorlage, eigene `OwnTVApp` (Application) mit schlankem Start
- `core/` – `theme`, `model`, `database` (Room, Indexe, Migrationen), `content` (M3U/Xtream/EPG-Import, Spracherkennung/Kategorien, Wetter, Hertha, YouTube), `settings` (DataStore), `sync` (Updates), `recording` (Aufnahme-Service, Alarme, Erinnerungen)
- `features/` – `shell` (Navigation + ViewModel), `home`, `live`, `media`, `sport` (Hertha), `recordings`, `settings`, `setup`
- `player/` – zweigleisig: ExoPlayer und MPV (FFmpeg, wie Vorlage) mit automatischem Fallback, Schlaf-Timer, Zoom-Modi, Sprach-Defaults aus dem Profil

## Was die App bietet

- Live-TV, Filme & Serien aus M3U/Xtream/Stalker (mit XMLTV-EPG), **nach Sprache getrennt** (Deutsch/Polnisch/Alle, Profil-Standardsprache)
- Kategorien aus den Playlists werden **normalisiert** (Trennzeichen vereinheitlicht, Duplikate entfernt) und **deutsch zuerst sortiert**; in den Einstellungen ausblendbar/umbenennbar
- Profile mit PIN-Schutz (Fernbedienungs-Ziffernfeld), **Favoriten & Fortschritt pro Profil**
- Startseite: Hero-Spotlight, Streamingdienste (Netflix, Prime, Disney …), Anbieter-Zeilen mit Filmen & Serien, „Weiter schauen“, „Weil du sahst“, Live-Favoriten mit Vorschau, YouTube mit Verlauf & Empfehlungen, Hertha-Spielplan
- Programmguide, Sendungs-Erinnerungen, echte Zeitaufnahmen per Alarm, Serien-Aufnahme
- Filme/Serien: Detailseite mit Trailer, Downloads zum Offline-Schauen, Poster-/IMDb-Filter, Sortierung, schrittweises Laden
- Einrichtung per **QR-Code vom Handy** (lokaler Server im LAN), **Backup/Restore**, Datenbank-Sicherung vor Updates
- Jugendschutz: Erwachseneninhalte werden erkannt und per Kindersicherungs-PIN gesperrt
- Overscan-Testbild für alte TVs, „Weniger Animationen“ für schwache Sticks

## Performance für Fire TV Sticks

- Kein Splash-Delay, verwaiste/offene Arbeiten laufen im Hintergrund nach dem ersten Frame
- Begrenzte Bild-Caches (Coil), Datenbank-Indexe, begrenzte Listen (LIMIT-Abfragen + Fensterung), R8-Minifizierung
- Getrennte APKs pro Prozessor (arm64-v8a / armeabi-v7a) → kleine Downloads (~30 MB statt ~130 MB universal)
- MPV/ExoPlayer-Fallback: startet ein Stream mit einer Engine nicht, wechselt die App automatisch

## Build & Release

- Debug: `gradle :app:assembleDebug`
- Release wird in GitHub Actions gebaut (JDK 21) und im Bereich **Releases** dieses Repositories als signierte APKs pro ABI veröffentlicht (dafür sind die Secrets `KEYSTORE_BASE64`, `STORE_PASSWORD`, `KEY_PASSWORD` nötig).

## Hinweise

- Der EPG-TV-Guide von Android (`WRITE_EPG_DATA`) wird von Fire OS nicht ausgewertet – deshalb zeigt die App stattdessen den eigenen Programmguide.
- Die Kinder-Variante läuft als separates Projekt (`Hertha-Tv/herthaaigoogle-kids`) mit eigener, reduzierter Oberfläche.
