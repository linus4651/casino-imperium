# Casino-Imperium

Ein Idle-Browserspiel in einer einzigen Datei, `index.html` (deutsch). Es läuft über GitHub Pages vom Branch `main`.

## Bei jedem Update

- **Neuigkeiten für die Spieler schreiben.** Für jede Änderung, die Spieler bemerken, kommt oben in das Array `NEWS` in `index.html` ein neuer Eintrag: `{v:'X.Y',d:'TT.MM.JJJJ',t:'Kurzer Titel',i:['…','…']}`. Die Texte gehen an die Spieler: auf Deutsch, in Du-Form, in einfachen Worten, ohne technische Begriffe. Kleinere Änderungen erhöhen die Zahl hinter dem Punkt, größere Neuerungen die Zahl davor. Den Eintrag zeigt das Spiel einmal beim Öffnen an und unter „Neuigkeiten“.
- **Der Entwickler heißt Linus.** So wird er im Spiel genannt (Fußzeile, Neuigkeiten) und in der README.
- Gespeicherte Spielstände (`localStorage`-Schlüssel `casino-imperium-v2`) müssen nach einem Update weiter laden. Neue Felder bekommen in `fresh()` einen Standardwert und werden in `load()` übernommen.
- Slot-Automaten (`SLOTS` in `index.html`) sollen im Schnitt etwa 95 % zurückzahlen. Wer Gewichte oder Gewinne ändert, prüft das mit einer Simulation über rund eine Million Drehs, auch mit Freispielen.
- Ausnahme: Bei Kristallgrube (`fsMax:1`) bringt auf Wunsch von Linus jede Freispiel-Runde genau den Höchstgewinn. Für sie gelten die 95-%-Regeln für Slot und Bonus-Kauf nicht.
- Bonus-Kauf-Preise (`buy` in `SLOTS`, als Vielfaches des Einsatzes) sind so gewählt, dass ein gekaufter Bonus im Schnitt etwa 95 % zurückzahlt. Wer einen Slot mit Freispielen ändert, simuliert auch den Wert einer gekauften Freispielrunde neu und passt den Preis an.
- Pushen: direkt auf `main`, außer Linus wünscht einen Pull Request.
