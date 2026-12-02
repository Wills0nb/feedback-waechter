# Feedback-Wächter

Hilft beim Finden von Rückkopplungs-Frequenzen bei Sprachbeschallung. Läuft als Windows-App (.exe) und im Browser, auch auf dem Handy.

## Zwei Modi

**Live-Wächter:** analysiert das Pultsignal während der Rede und warnt bei Frequenzen, die stehen bleiben, nachklingen oder anwachsen. Ausgelegt auf „lieber eine Warnung zu viel“. Zu jeder kritischen Frequenz gibt es einen EQ-Vorschlag (Frequenz, Q, Absenkung) und das passende Terzband für den Grafik-EQ.

**Soundcheck:** spielt rosa Rauschen über das Interface ins Pult und misst die Schleifenverstärkung zwischen PA und Rednermikro. Ergebnis: Reserve bis zur Rückkopplung in dB, Engstellen mit EQ-Vorschlägen und die Reserve nach dem EQ. Die vorherige Messung bleibt zum Vergleich sichtbar.

Beide Modi haben ein Demo-Signal, mit dem man die App ohne Hardware ausprobieren kann.

## Verkabelung für den Soundcheck

1. Interface-Ausgang an einen freien Line-Eingang am Pult (Testkanal). Fader 0 dB, gleicher Bus und gleiches Panorama wie das Rednermikro, kein EQ.
2. Direct Out des Testkanals (post Fader) auf Interface-Eingang 1 (Referenz).
3. Direct Out des Mikrokanals (post Fader) auf Interface-Eingang 2.
4. Mikrokanal vom Main-Bus abmelden (nicht muten), damit es während der Messung nicht koppelt.

Es werden nur die ersten beiden Eingänge des Interfaces genutzt.

## Benutzen

- **Windows:** Die `.exe` unter *Releases* herunterladen und starten, keine Installation nötig. Da sie nicht signiert ist, zeigt Windows beim ersten Start eine Warnung („Weitere Informationen“ → „Trotzdem ausführen“).
- **Browser / Handy:** die GitHub-Pages-Adresse des Repositorys öffnen (https ist für den Audio-Eingang nötig).
- **Lokal im Browser:** `python3 -m http.server` im Projektordner, dann `http://localhost:8000` öffnen.

## Entwickeln

Die ganze App steckt in `index.html` (ohne Build-Schritt). Die Windows-Hülle liegt in `app/` (Electron).

```bash
cd app
npm ci
npm start        # App starten
npm run dist     # Windows-.exe nach app/dist bauen
```

## Automatisch bauen und veröffentlichen

- Jede Änderung an der App auf `main` baut die `.exe` auf Windows und veröffentlicht sie als Release mit der Versionsnummer aus `app/package.json` (z. B. `v0.5.0`). Neue Version = Nummer in `app/package.json` erhöhen. Manuell geht es unter *Actions → Windows-App bauen → Run workflow*.
- Jede Änderung an `index.html` auf `main` aktualisiert die Web-Version auf GitHub Pages. Dafür einmalig unter *Settings → Pages → Source* „GitHub Actions“ wählen.
