# CLAUDE.md - lishogi-fx

> **Die CLAUDE.md ist das Gedächtnis dieses Projekts.** Alles, was ich mir merken soll (neue Regeln, Entscheidungen, Pläne, neuer Stand, Feedback vom User), schreibst du sofort hier hinein und pushst es mit, nicht in eine lokale Memory. Veraltetes änderst oder löschst du.

## LISHOGI-FX – Userscript

Userscript, das auf lishogi.org zufällige Schlag-Effekte zeigt (Schalter „Effects“ neben „Thick“ im Brettdesign-Menü). Der User testet auf Android: Firefox + Violentmonkey. **ÖFFENTLICHES** Repo Saibrix/lishogi-fx: nichts Privates hineinschreiben. Kein Cloudflare, kein Build.

- **Upload** = committen + nach `main` pushen und dabei IMMER `@version` in `lishogi-fx.user.js` erhöhen. Installations-/Update-Link: https://raw.githubusercontent.com/Saibrix/lishogi-fx/main/lishogi-fx.user.js
- **Vor Änderungen `NOTES.md` lesen** (wie die Schlag-Erkennung auf shogiground funktioniert, welche Effekte weggelassen sind und warum, der Test). Hex Chaos wird NICHT gebraucht, die Effekte sind schon im Skript portiert.
- **Regeln** (User-Wunsch + lishogi/lichess-Regeln): rein kosmetisch; keine Töne, keine Steinfarben, keine Hinweise, keine Züge. Nur auf dem Analysebrett testen.
- v0.2.0 (17.11.): poof + pixel entfernt; neu: inferno, midas, glitch, rocket, ghost (gleiche 5 auch in Hex Chaos Wishes v1.42.0, HIT-IDs 16–20).
- v0.4.0 (17.11.): gezogener Stein schwingt (Spitze zieht dem Finger nach, Totzone in Ruhe); rocket/warp-Lag behoben (Bitmaps, MAX_DPR 1.25). Stand jetzt v0.5.2 (Spur hinter gleitenden Steinen).
## Allgemein (gilt für alle Projekte des Users)

- **Sprache:** Deutsch, einfache Worte.
- **Kurze Antworten:** 1 Satz „fertig + wo“, dann nur eine sehr knappe Stichwortliste des Bearbeiteten (wenige Wörter je Punkt, keine Details). Was du SELBST entschieden hast (Werte, Grenzen, Regeln, Verhalten, das der User nicht vorgegeben hat), dagegen ausführlich mit Grund. Höchstens eine offene Frage. Länger nur bei Fragen an den User oder sehr großen Änderungen.
- **Keine Dauer im Chat:** nie sagen, wie lange etwas gedauert hat.
- **Kein Handy-Hinweis:** nie sagen „am Handy nicht getestet“. Echte Fehler und Unsicherheiten trotzdem ehrlich nennen.
- **Immer selbst deployen** (= nach main pushen), nicht vorher fragen. In Cloud-Sitzungen NIE nur auf einen eigenen Zweig (claude/...) pushen: Änderungen immer auf `main` bringen, sonst baut Cloudflare nichts. Am Ende JEDER Antwort mit Änderungen eine Zeile: „✅ Auf main gepusht – in ca. 1–2 Min. live: <Link>“ oder „⚠️ NICHT live, weil …“ (z. B. nur auf Zweig X). Der User kennt sich mit Git nicht aus und verlässt sich auf diese Zeile.
- **Animationen sofort:** linear oder ease-out, kein langes Anlaufen (kein ease-in-out), kurz (~0,7–1,5 s). Teile, die vorher und nachher da sind, bewegen sich statt aus- und wieder einzublenden. Vorwärts und rückwärts gleich anfühlen lassen.
- **Vibration:** „ganz leicht vibrieren“ = `navigator.vibrate(35)` (10 ms spürt man nicht, 25 ms kaum). Stärker nur auf Wunsch. iPhone hat keine echte Web-Vibration.
- **Tests:** sinnlose Wartezeiten (Countdown usw.) in eigenen Tests überspringen, aber nur im Test (Skript/localhost), nie im echten Spiel. Vor jedem Deploy prüfen, dass kein Test-Schalter live wirkt.
- **Eigene Prozesse** (Test-Server usw.) nach Tests beenden.
- **FPS-/Lag-Probleme:** nicht raten. Den echten Ablauf des Spielers als Messskript nachbauen, alle Varianten testen (auch verlieren, schnell/langsam klicken), wachsende Listen/Maps zählen, nur A/B in derselben Runde glauben. Dinge suchen, die gezeichnet werden, obwohl man sie nicht sieht, oder pro Bild neu gebaut werden.
