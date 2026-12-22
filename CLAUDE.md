# Casino-Imperium

Ein Idle-Browserspiel in einer einzigen Datei, `index.html` (deutsch). Es läuft über GitHub Pages vom Branch `main`.

## Bei jedem Update

- **Neuigkeiten für die Spieler schreiben.** Für jede Änderung, die Spieler bemerken, kommt oben in das Array `NEWS` in `index.html` ein neuer Eintrag: `{v:'X.Y',d:'TT.MM.JJJJ',t:'Kurzer Titel',i:['…','…']}`. Die Texte gehen an die Spieler: auf Deutsch, in Du-Form, in einfachen Worten, ohne technische Begriffe. Kleinere Änderungen erhöhen die Zahl hinter dem Punkt, größere Neuerungen die Zahl davor. Den Eintrag zeigt das Spiel einmal beim Öffnen an und unter „Neuigkeiten“.
- **Der Entwickler heißt Linus.** So wird er im Spiel genannt (Fußzeile, Neuigkeiten) und in der README.
- Gespeicherte Spielstände (`localStorage`-Schlüssel `casino-imperium-v2`) müssen nach einem Update weiter laden. Neue Felder bekommen in `fresh()` einen Standardwert und werden in `load()` übernommen.
- Direkt auf `main` pushen, ohne Pull Request.
