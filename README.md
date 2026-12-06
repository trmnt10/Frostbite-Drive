# Frostbite Drive – GitHub Pages

1. Neues Repository auf GitHub erstellen (public), z.B. `frostbite-drive`.
2. Den Inhalt DIESER ZIP ins Repository hochladen (Upload files):
   - `index.html` muss direkt in der obersten Ebene liegen
   - `src/`-Ordner daneben (Struktur beibehalten)
3. Settings → Pages → Build and deployment:
   - Source: "Deploy from a branch"
   - Branch: `main`, Ordner: `/(root)` → Save
4. Nach ~1 Minute ist das Spiel erreichbar unter:
   `https://DEINNAME.github.io/frostbite-drive/`

Hinweise:
- Internet noetig (three.js per CDN + Online-Bestenliste per Supabase).
  Offline faehrt das Spiel trotzdem, die Liste zeigt dann "Offline".
- Highscore-Tabelle: Supabase → Table Editor → `scores` (Zeilen bei Bedarf loeschen).
- Steuerung: WASD/Pfeile + Leertaste (Handbremse), R (Bergung/Rettung),
  C (Cockpit-Ansicht), T (Teleport 30 m vors Ziel).
