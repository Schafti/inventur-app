# Hinweise für Änderungen

- Statische Web-App ohne Build: `index.html` (HTML, CSS, JS in einer Datei), `sw.js` (Offline-Cache), `manifest.json`, Icons, `xlsx.full.min.js` (SheetJS 0.18.5, wird erst bei Bedarf geladen).
- Läuft über GitHub Pages vom Branch `main`, Ordner `/`. Änderungen direkt auf `main` pushen.
- Bei jeder Änderung die Cache-Version `V` in `sw.js` hochzählen (z. B. `inventur-v3` → `inventur-v4`), sonst bekommen die Handys die neue Version nicht.
- Das Repository ist öffentlich: keine Firmendaten, keinen Firmennamen und kein Firmenlogo einchecken. Das Logo lädt jeder Nutzer unter „Material“ → „Firmenlogo“ selbst hoch; es bleibt im localStorage (`inv.logo`).
- Prüfen vor dem Commit: `grep -c 'A-1090\|BOH' index.html` muss 0 ergeben.
- Farben: `--y` (Petrol #008281) ist die Hauptfarbe, `--on-y` die Schrift darauf, `--y2` das helle Petrol in der dunklen Leiste unten.
- Der Nutzer hat keine Programmiererfahrung: Antworten auf Deutsch, einfach erklärt.
