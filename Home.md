# PkgDash

Web-Dashboard für Termux (Android, ohne Root) – nur Python-Standardbibliothek, keine weiteren Abhängigkeiten.

## Module

Pakete · Katalog · Terminal · Server · System · Dateien · Backup · Git · Auto · Übersicht · Einstellungen

Der Tab **Katalog** zeigt apt-Pakete als Shop-Kacheln (Suche, Filter, Detail, Favoriten). Manuelle Einträge aus `katalog.json` (z. B. yt-dlp, httpie, speedtest-cli) erscheinen ebenfalls im Katalog, PyPI- und npm-Pakete lassen sich direkt installieren.

## Start

```bash
pkg install python
cd ~/pkgdash
python pkgdash.py --terminal
```

URL aus der Ausgabe im Browser öffnen oder auf der Anmeldeseite den Zugangsschlüssel eingeben. Der Schlüssel steht in `~/.pkgdash/access_key` und bleibt über Neustarts gleich, in den Einstellungen lässt er sich neu erzeugen.

Im Hintergrund laufen lassen:

```bash
cd ~/pkgdash
nohup python pkgdash.py --terminal > ~/pkgdash.log 2>&1 &
echo $! > ~/pkgdash.pid
```

Stoppen: `kill $(cat ~/pkgdash.pid)`. Optional `termux-wake-lock`, damit Android den Prozess seltener beendet.

## Sicherheit

Das Dashboard hört nur auf 127.0.0.1 und ist damit nur auf dem Gerät selbst erreichbar. Zugang nur mit Schlüssel (Login-Seite + HttpOnly-Cookie), Rate-Limit bei Fehlversuchen, strenge Host- und Origin-Prüfung. Das Terminal gibt es nur mit `--terminal`.

## Dateien

- `pkgdash.py` – Dashboard
- `sources.py` – Katalog / apt-Quelle
- `katalog.json` – manuelle Katalog-Einträge