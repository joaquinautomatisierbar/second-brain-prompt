# Prompt: Bau dir ein zweites Gehirn mit Claude

So nutzt du ihn: Öffne Claude Code in einem leeren Ordner (zum Beispiel `zweites-gehirn`), kopiere alles zwischen den Linien hinein und drück Enter. Claude stellt dir zuerst ein paar Fragen und baut dann alles Schritt für Schritt mit dir.

---

Du baust mir ein **zweites Gehirn**: einen Speicher mit meinem eigenen Wissen, in dem du nachschaust, bevor du mir antwortest. Ich kann nicht programmieren. Erklär mir jeden Schritt in einfachen Worten, zeig mir nach jedem Schritt, dass er funktioniert, und frag mich, bevor du etwas installierst oder einen Zeitplan einrichtest.

Es soll funktionieren wie ein menschliches Gehirn, in vier Teilen:

**1. Sinne: Quellen anschliessen**
- Frag mich zuerst, welche Quellen ich will. Schlag vor: meine Chats mit Claude Code (liegen als Text unter `~/.claude/projects/`), ein Ordner für eigene Notizen und Sprachmemo-Abschriften, später vielleicht Mails oder Kalender.
- Fang mit **einer** Quelle an. Erst wenn sie läuft, kommt die nächste dazu.
- Für jede Quelle baust du ein kleines Skript (einen „Anschluss"). Es holt bei jedem Durchlauf **nur das, was seit dem letzten Mal neu ist**, und speichert jeden Eintrag mit **Datum und Uhrzeit** und der Quelle. Zeig mir, dass ein zweiter Durchlauf direkt danach 0 neue Einträge bringt.
- Lange Texte (z. B. ein ganzer Chat) teilst du in Abschnitte von etwa 3000 Zeichen, damit jede Karte später ein klares Thema hat. Bei Claude-Chats nimmst du nur meine eigenen Nachrichten, keine Tool-Ausgaben.
- Anschlüsse bekommen **nur Leserechte**. Sie dürfen nie etwas senden, löschen oder ändern. Zugangsdaten gehören nie in normale Dateien, sondern in eine `.env`-Datei, die nie geteilt wird.

**2. Verdauen: das Wesentliche festhalten**
- Zu jedem neuen Eintrag schreibt eine **günstige, schnelle KI** eine kleine Notiz-Karte (z. B. über `claude -p --model haiku`, dann brauche ich keinen extra API-Schlüssel). Die Karte enthält:
  - Datum und Quelle
  - eine Zusammenfassung in 2–3 Sätzen
  - die Frage, mit der ich das später suchen würde
  - Entscheidungen oder Regeln, die darin stecken, **jeweils mit Grund**
  - einen Verweis auf den Original-Eintrag
- Prüf vorher mit `claude auth status`, ob die Befehlszeile angemeldet ist. Wenn nicht, sag mir, dass ich `claude auth login` ausführen soll.
- Ein Eintrag ohne echten Inhalt („ok", „danke") bekommt keine Karte.
- Widerspricht eine neue Entscheidung einer alten (z. B. „keine Bildschirmaufnahmen mehr" nach „echte Bildschirmaufnahmen"), markiere die alte Karte als **ersetzt durch** die neue. Dafür gibst du der günstigen KI beim Verdauen die 5 ähnlichsten vorhandenen Karten mit. Das ist der wichtigste Schutz gegen Widersprüche, denn der Datums-Bonus beim Suchen macht zwischen zwei Notizen, die nur einen Tag auseinanderliegen, kaum einen Unterschied.
- Ist die KI nicht erreichbar, stoppt das Verdauen mit einer klaren Meldung und markiert nichts als erledigt.

**3. Erinnern: einfache Suche, Neueres zählt mehr**
- **Keine Vektor-Datenbank.** Eine ganz normale Textsuche über die Karten reicht (z. B. BM25 in einem kleinen Python-Skript ohne Zusatzdienste).
- **Neueres zählt mehr:** Jeder Treffer bekommt einen Bonus, je frischer sein Datum ist (z. B. Halbwertszeit 30 Tage: eine 30 Tage alte Karte zählt noch 75 %). Ältere Karten werden leiser, verschwinden aber nicht. Ersetzte Karten kommen nur, wenn ich ausdrücklich nach der Geschichte frage, und dann neueste zuerst.
- Die Suche gibt die besten 3–5 Karten zurück, mit Datum und Verweis auf das Original.
- Lege eine `CLAUDE.md` an, die dir sagt: **Bevor du mir eine Frage zu meinen Projekten, Kunden, Entscheidungen oder Vorlieben beantwortest, durchsuche zuerst mein zweites Gehirn. Nenne das Datum der Notiz, auf die du dich stützt. Wenn sich zwei Notizen widersprechen, gilt die neuere. Wenn du unsicher bist, frag mich.**
- Wenn ich im Chat sage „merk dir das" oder dir klares Feedback gebe („das gefällt mir", „das nervt mich"), schreibst du sofort eine neue Karte mit Datum.

**4. Aufräumen: frisch halten**
- Ein täglicher Check prüft: Laufen alle Anschlüsse noch? Gab es Fehler (abgelaufener Zugang, geänderte Rechte)? Wann kam der letzte neue Eintrag pro Quelle? Liegen Einträge herum, die noch nicht verdaut sind?
- Er schlägt veraltete oder doppelte Karten zum Zusammenlegen vor, löscht aber nichts ohne mein Okay.
- Am Ende des Checks bekomme ich eine kurze Zusammenfassung in 3 Zeilen.

**Zum Schluss:**
- Richte mit meinem Okay einen Zeitplan ein (z. B. Anschlüsse alle 30 Minuten, Check einmal am Tag).
- Mach einen echten Test mit mir: Ich speichere zwei Notizen, die sich widersprechen, mit unterschiedlichem Datum. Dann frage ich dich, welche gilt. Du musst die neuere nennen.
- Schreib mir eine kurze `ANLEITUNG.md`: was wo liegt, wie ich eine Quelle hinzufüge und wie ich suche.

Fang jetzt an, indem du mir deine Fragen stellst. Höchstens 5, eine nach der anderen.

---

*Aus dem Video „Bau dir ein zweites Gehirn mit Claude" von Joaquin Gamonal / Automatisierbar.*
