# Lift – Gym Tracker

Klickbarer Prototyp einer Fitnessstudio-App im dunklen „Glow“-Look mit Neon-Lime-Akzenten.
Alles steckt in einer einzigen Datei: `index.html` (HTML, CSS und JavaScript, ohne Build-Schritt).

## Funktionen

- **Workout** – wählt je nach Trainingssplit (Push/Pull/Legs, Ober-/Unterkörper, Ganzkörper A/B, 5er-Split)
  den nächsten Trainingstag aus, schlägt passende Übungen vor und berücksichtigt die Muskel-Erholung.
- **Training loggen** – Gewicht und Wiederholungen pro Satz, Werte vom letzten Mal, automatische
  Steigerung (+2,5 kg, wenn alle Wiederholungen geschafft wurden), Satzpausen-Timer.
- **Übungen** – 31 Übungen mit Muskelgrafik, Suche, Filter nach Muskelgruppe und Ausführungstipps.
- **Progress** – Trainingskalender, Volumen pro Woche, Bestleistungen (geschätztes 1RM), Sätze pro Muskel.

## Starten

`index.html` im Browser öffnen, oder lokal servieren:

```bash
python3 -m http.server 5173
```

Daten werden im `localStorage` des Browsers gespeichert. Beim ersten Start werden Demo-Daten geladen;
unter *Progress → Daten zurücksetzen* lassen sie sich neu laden.
