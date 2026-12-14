# Teleprompter – Installation über GitHub Pages

1. Auf github.com anmelden → oben rechts „+“ → **New repository**.
   Name z. B. `teleprompter`, Sichtbarkeit **Public** → *Create repository*.
2. Auf der Repo-Seite **„uploading an existing file“** klicken und alle Dateien
   aus diesem Ordner hineinziehen (index.html, manifest.webmanifest, sw.js,
   icon-192.png, icon-512.png) → *Commit changes*.
3. **Settings → Pages** → Source: *Deploy from a branch* → Branch `main`, Ordner `/ (root)` → *Save*.
4. Nach 1–2 Minuten ist die App erreichbar unter
   `https://DEIN-NAME.github.io/teleprompter/`

## Auf dem Gerät ablegen
- **Android (Chrome):** Link öffnen → Menü ⋮ → *Zum Startbildschirm hinzufügen* / *App installieren*.
- **iPad (Safari):** Link öffnen → Teilen-Symbol → *Zum Home-Bildschirm*.

Beim ersten Start mit „Mikro starten“ das Mikrofon erlauben.
Skripte werden lokal auf dem jeweiligen Gerät gespeichert.

## Update einspielen
Neue `index.html` im Repo hochladen (überschreibt die alte). Auf dem Gerät
die App einmal mit Internet öffnen und neu laden.
