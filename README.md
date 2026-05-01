# Davos 2026 · Packliste

Deine persönliche Packlisten-App für 3 Monate Innere Medizin in Davos.

## Was ist drin?

- `index.html` – die ganze App
- `manifest.json` – damit du sie als App installieren kannst
- `sw.js` – Service Worker, damit sie auch offline läuft
- `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` – Icons

Daten werden lokal in deinem Browser gespeichert (`localStorage`). Deine Häkchen bleiben also erhalten – auch wenn du die App neu öffnest oder als App installierst.

---

## So bringst du sie auf Vercel

Du hast zwei Wege. **Methode A** ist am schnellsten, **Methode B** läuft komplett im Browser ohne Terminal.

### Methode A: Mit Vercel CLI (empfohlen, ca. 3 Minuten)

Brauchst: einen Mac/PC mit Node.js. Falls du das nicht hast, einmal von [nodejs.org](https://nodejs.org) den LTS-Download installieren – dauert 2 Minuten.

1. Diesen Ordner irgendwohin entpacken (z. B. nach `~/Downloads/davos-vercel`)
2. Terminal öffnen (Mac: ⌘+Space → "Terminal" eingeben)
3. In den Ordner wechseln:
   ```
   cd ~/Downloads/davos-vercel
   ```
4. Folgendes eingeben und Enter drücken:
   ```
   npx vercel
   ```
5. Beim ersten Mal: mit "y" bestätigen, dass `vercel` installiert wird
6. Vercel-Login: Browser öffnet sich, du klickst dich durch
7. Fragen einfach mit Enter beantworten (Defaults sind richtig):
   - Set up and deploy? → **Y**
   - Which scope? → **dein Account**
   - Link to existing project? → **N**
   - Project name? → **davos-2026** (oder Enter für den Vorschlag)
   - In which directory is your code? → **./** (Enter)
   - Override settings? → **N**
8. Fertig! Die URL erscheint im Terminal, etwa: `https://davos-2026-xxx.vercel.app`

Für ein finales Deployment (statt Preview):
```
npx vercel --prod
```

### Methode B: Mit GitHub (kein Terminal nötig)

1. **GitHub-Account** erstellen falls noch keiner: [github.com/signup](https://github.com/signup) (kostenlos, 1 Minute)
2. Auf GitHub: oben rechts auf **+** → **New repository**
   - Name: `davos-2026` (oder was du willst)
   - Public oder Private – egal
   - Häkchen bei "Add a README" weglassen
   - **Create repository**
3. Auf der nächsten Seite: **uploading an existing file** klicken
4. Alle Dateien aus diesem Ordner per Drag & Drop reinziehen (alle 8 Dateien!)
5. Unten **Commit changes** klicken
6. Auf [vercel.com/new](https://vercel.com/new) gehen
7. Falls noch nicht verbunden: GitHub mit Vercel verbinden
8. Dein neues Repo auswählen → **Import**
9. Alle Defaults so lassen → **Deploy**
10. Fertig! Nach ~30 Sekunden hast du deine URL

---

## Auf Handy als App installieren

Sobald die App auf einer Vercel-URL läuft:

**iPhone (Safari):**
1. URL in Safari öffnen
2. Teilen-Button (📤) unten antippen
3. **Zum Home-Bildschirm** wählen
4. Bestätigen → App-Icon erscheint auf dem Home-Bildschirm

**Android (Chrome):**
1. URL in Chrome öffnen
2. Drei-Punkte-Menü oben rechts
3. **Zum Startbildschirm hinzufügen** wählen
4. Bestätigen

Ab jetzt öffnet sich die App wie eine richtige App – ohne Browser-Leiste – und funktioniert auch offline (z. B. im Zug nach Davos).

---

## Updates später

Du kannst die App jederzeit anpassen – Items hinzufügen, Design ändern, Kategorien umbenennen, was du willst.

**Live in der App** (kein Code nötig):
- Häkchen setzen / entfernen
- Eigene Items hinzufügen (mit dem Plus-Button)
- Sub-Items anlegen (Pfeil-Button bei jedem Item → Eingabefeld)
- Items löschen (Mülleimer)

**Im Code** (für tiefere Änderungen wie Kategorien, Standard-Items, Farben):

Du brauchst einen einfachen Texteditor – z. B. **VS Code** ([code.visualstudio.com](https://code.visualstudio.com), kostenlos) oder direkt den Texteditor deines Systems. Öffne die `index.html`, scroll zum Bereich `DEFAULT_CATEGORIES` (ungefähr Zeile 80) und ändere was du willst. Speichern.

Dann bei **Methode A:** im Terminal nochmal `npx vercel --prod` im Ordner – fertig.
Bei **Methode B:** auf GitHub die `index.html` ersetzen → Vercel deployt automatisch neu.

Falls du zwischendurch nicht klarkommst, schreib mir einfach – ich kann dir den Code für eine spezifische Änderung schicken, du musst nur copy-paste machen.

---

Viel Spaß in Davos! 🌷🏔️
