# Neuzcore's Gaming Bibliothek – Aufbau & Updates

Stand: v1.10.0 (Dezember 2026)

## Aufbau

- **App:** eine einzelne Datei `game-backlog.html` auf GitHub Pages
  (`https://neuzcore.github.io/Backlog/game-backlog.html`), als PWA installierbar.
- **Daten & Suche:** ein Cloudflare Worker (`https://kv-store.neuzcore.workers.dev`)
  - speichert die Bibliothek in Workers KV (`/gamingbacklog/library`)
  - sucht Spiele in IGDB (`/igdb/search`, `/igdb/artwork`, `/igdb/game`)
  - wird von allen Vibe-Coding-Apps gemeinsam genutzt
- **Zugang:** Worker-Secret (`APP_SECRET`). Es steht nicht im Code, sondern wird
  einmal pro Gerät in der App eingegeben und bleibt lokal gespeichert.

## Dateien im Repository

| Datei | Zweck |
|---|---|
| `game-backlog.html` | die App |
| `sw.js` | Service Worker (Offline, Installierbarkeit) |
| `manifest.json` | App-Beschreibung für die Installation |
| `icon-192.png`, `icon-512.png` | App-Icons |

`worker.js` gehört **nicht** ins Repository, sondern wird mit Wrangler zu
Cloudflare hochgeladen.

## Neues Gerät einrichten

1. App-Adresse öffnen.
2. Oben rechts auf die Wolke tippen und das Worker-Secret eintragen.
3. Die Bibliothek wird aus der Cloud geladen.
4. Installieren: Android/Chrome über das Menü „App installieren“,
   iPhone/Safari über Teilen → „Zum Home-Bildschirm“.

## Updates einspielen

**App (`game-backlog.html`, `sw.js`):**
1. Im Repository über **Add file → Upload files** hochladen, **Commit changes**.
2. Nach 1–2 Minuten ist die neue Version live; die Versionsnummer steht unten
   im Menü (☰ oben rechts).
3. Die App lädt das Update beim nächsten Öffnen selbst. Falls nicht: App
   komplett schließen und neu öffnen.

Bei jeder Änderung werden drei Stellen gemeinsam hochgezählt: die Versionsnummer
im Menü und `APP_VERSION` in `game-backlog.html` sowie `CACHE` in `sw.js`.

**Worker (`worker.js`):**
```
wrangler deploy
```

Secrets des Workers (Namen sind case-sensitiv):
```
wrangler secret put APP_SECRET
wrangler secret put IGDB_CLIENT_ID
wrangler secret put IGDB_CLIENT_SECRET
```

## Sync

- Änderungen werden sofort lokal gespeichert und nach 0,8 s in die Cloud
  hochgeladen, beim Verlassen der App sofort.
- Offline-Änderungen bleiben erhalten und werden beim nächsten Online-Abgleich
  hochgeladen.
- Haben zwei Geräte geändert, wird pro Spiel und Feld zusammengeführt. Nur wenn
  dasselbe Feld auf beiden Geräten unterschiedlich geändert wurde, gewinnt das
  Gerät, das gerade abgleicht (mit Hinweis).
- Ein laufendes Turnier wird nur lokal gespeichert, nicht in der Cloud.

## Bei Problemen

- **Wolke mit rotem Punkt / „⚠ Offline (nur lokal)“ im Menü:** Netz prüfen; Änderungen gehen nicht verloren.
- **Suche findet nichts:** Cloud-Verbindung prüfen (die Suche läuft über den Worker).
- **Alte Version wird angezeigt:** App schließen und neu öffnen; Versionsnummer
  im Menü vergleichen.
- **Notfall:** Menü (☰) → „⬇ Backup exportieren“ (JSON) bzw. „⬆ Backup importieren“.
