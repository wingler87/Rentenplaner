# Rentenplaner auf GitHub Pages

Diese Dateien sind der Rentenplaner als eigenständige Webseite. Sie läuft in jedem Browser, ohne Claude, lässt sich auf dem Handy wie eine App installieren und funktioniert nach dem ersten Öffnen auch offline.

Die Dateien enthalten keine persönlichen Zahlen. Deine Eingaben bleiben im Browser des jeweiligen Geräts.

## Einmalig einrichten (etwa 10 Minuten)

1. **GitHub-Konto anlegen** auf github.com, falls du noch keines hast. Das kostenlose Konto reicht.
2. **Neues Repository erstellen:** oben rechts auf „+“ → „New repository“.
   - Name: `rentenplaner`
   - Sichtbarkeit: **Public** (GitHub Pages ist im kostenlosen Konto nur für öffentliche Repositories verfügbar)
   - „Create repository“ klicken.
3. **Dateien hochladen:** im neuen Repository auf „uploading an existing file“ (oder „Add file“ → „Upload files“) klicken und alle Dateien aus diesem Ordner hineinziehen:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`, `apple-touch-icon.png` und `.nojekyll`.
   Die Datei `.nojekyll` ist auf dem Mac versteckt: im Finder mit Cmd + Shift + Punkt sichtbar machen. Fehlt sie, funktioniert die Seite trotzdem.
   Unten auf „Commit changes“ klicken.
4. **GitHub Pages einschalten:** im Repository „Settings“ → links „Pages“ → unter „Build and deployment“ bei „Source“ „Deploy from a branch“ wählen, Branch `main` und Ordner `/ (root)`, dann „Save“.
5. **Nach ein bis zwei Minuten** steht oben auf der Pages-Seite die Adresse, zum Beispiel
   `https://DEIN-NAME.github.io/rentenplaner/`

## Auf den Geräten einrichten

- **iPhone/iPad (Safari):** Adresse öffnen → Teilen-Symbol → „Zum Home-Bildschirm“.
- **Android (Chrome):** Adresse öffnen → Menü → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“.
- **Mac/PC:** Lesezeichen anlegen; in Chrome oder Edge geht auch „Installieren“ in der Adresszeile.

## Deine Zahlen übertragen

Jedes Gerät speichert seine Eingaben für sich.

1. Im bisherigen Planer (bei Claude oder auf einem anderen Gerät) oben bei „Szenarien“ auf **Exportieren** tippen. Es entsteht eine Datei wie `Rentenplaner 2026-12-19.json`.
2. Die Datei aufs andere Gerät bringen, etwa über iCloud Drive, AirDrop oder per Mail an dich selbst.
3. Dort im Planer auf **Importieren** tippen und die Datei wählen. Deine Angaben werden übernommen, die Szenarien kommen zu den vorhandenen dazu.

## Später aktualisieren

Wenn es eine neue Version gibt: im Repository die Datei `index.html` erneut hochladen (gleicher Name, überschreibt die alte) und in `sw.js` die Zeile `VERSION` ändern, zum Beispiel auf ein neues Datum. Die installierten Apps holen sich die neue Version beim nächsten Öffnen mit Internet.

## Gut zu wissen

- Das Repository ist öffentlich: Jeder, der die Adresse kennt, kann den leeren Planer öffnen. Deine Zahlen sieht niemand, sie liegen nur auf deinen Geräten.
- Wenn du Browserdaten löschst, sind die Eingaben auf diesem Gerät weg. Exportiere deshalb ab und zu eine Sicherung.
- Der automatische Abgleich zwischen Geräten und mit deiner Partnerin oder deinem Partner funktioniert nur in der Version bei Claude.
