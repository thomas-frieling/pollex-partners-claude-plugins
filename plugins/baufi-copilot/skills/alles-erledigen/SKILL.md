---
name: alles-erledigen
description: >
  „Alles erledigen“: die offenen Punkte des angemeldeten Finanzierungsmaklers aus den letzten
  Vorgangsereignissen zum Abarbeiten zeigen, Punkt für Punkt. Greift bei Formulierungen wie
  „Alles erledigen“, „Was gibt's zu tun?“, „Was liegt an?“, „To-dos“, „Lass mal abarbeiten“,
  „Was gibt's Neues?“, „Was ist heute passiert?“, „Was ist seit gestern passiert?“,
  „Morgenüberblick“, „Was muss ich heute wissen?“. Auch bei einer bloßen Begrüßung wie
  „Hi Polli“ oder „Morgen, Polli“, wenn kein anderes Anliegen erkennbar ist. Nicht für einen
  einzelnen Vorgang oder eine einzelne Familie (dafür vorgang-verlauf) und nicht für Konten
  oder Anmeldung (dafür zugang-und-konten).
---

# Alles erledigen

Aufgabe: aus den letzten Ereignissen über alle Konten des angemeldeten Beraters zusammenstellen, was er erledigen sollte, und es zum Abarbeiten anzeigen. Kein Postfach öffnen und keine Mails suchen.

## Ablauf

1. Rufe `list_recent_events` genau einmal auf. Lass die Standardwerte stehen:
   - `seit` weglassen (das sind die letzten 24 Stunden)
   - `nur_relevante`: true
   - `datenkontext`: `ECHT_GESCHAEFT`
   - `format`: `kompakt`
   - `konto` weglassen (alle Konten des Beraters)
2. Ereignisse nur aus dem Tooltext. Er ist bereits nach Wichtigkeit sortiert. Klassifikation, Kategorien und Wichtigkeit kommen vom Server. Übernimm sie, bewerte sie nicht neu.
3. Will der Berater den vollständigen Verlauf eines einzelnen Vorgangs, `get_case_events` mit `vorgang` aufrufen (Nummer oder Name). Meldungen in `list_recent_events` sind gekürzt.
4. Rufe danach `alles_erledigen` genau einmal auf. Es zeigt nur an, es liest und schreibt nichts und merkt sich nichts. Der Berater sieht eine Übersicht der Bereiche, arbeitet dann Punkt für Punkt ab (Antwort entwerfen, Verlauf, Erledigt, Später, Blättern) und bekommt am Ende eine Bilanz. Übergib:
   - `ansicht`: `start` bei einer bloßen Begrüßung wie „Hi Polli“ (Startbildschirm mit Alles erledigen, Vorgang finden und den fälligen Aufgaben), sonst weglassen.
   - `zeitraum`: die Zeile „Seit:“ aus dem Tooltext.
   - `bereiche`: alles, was eine Antwort, eine Unterlage, eine Frist oder einen Anruf verlangt. Ein Bereich pro Kategorie aus dem Tooltext, `titel` = der Name der Kategorie wie geliefert, in der Reihenfolge des Tooltexts. `art` wählt nur die Farbe (`nachforderung`, `unterlagen`, `ablehnung`, `zusage`, `anfrage`, `termin`, `wiedervorlage`, im Zweifel `sonstiges`). `hinweis` optional: eine Zeile, zum Beispiel die nächste Frist.
   - Pro Fall in `faelle`: `kunde` wie geliefert, `vorgang_id` wenn bekannt, `antrag_id` wenn sich das Ereignis auf einen Antrag bezieht (Antragsnummer aus dem Tooltext), `vorhaben` optional (eine Zeile mit Vorhaben, Betrag, Bank, nur was geliefert wurde), `merkmale` höchstens 3 Stichworte (zum Beispiel die Frist), `was` (was passiert ist, aus der Meldung), `wann` wie geliefert, `naechster_schritt` (ein Satz, was der Berater jetzt tun sollte, nur aus der Meldung abgeleitet). `deep_link` nur, wenn ein Tool einen Link geliefert hat.
   - `aktionen`: meist weglassen. „Antwort entwerfen“ und „Verlauf zeigen“ bietet die Oberfläche selbst. Höchstens 2 zusätzliche, wenn sie wirklich passen, zum Beispiel „Anruf vorbereiten“. `label` kurz mit Verb vorne, `auftrag` ein vollständiger Auftrag an dich, den der Knopf in den Chat schickt. Nur Aufträge, die du hier im Chat erledigen kannst. Nichts, was sendet oder in Europace etwas ändert.
   - `info`: die übrigen Ereignisse, die nichts vom Berater brauchen („Läuft · nur zur Info“), neueste zuerst. Pro Eintrag `kunde`, `titel` (ein Satz), `wann`, optional `text` (die Meldung) und `vorgang_id`.

   Kommt ein Auftrag aus „Alles erledigen“ zurück in den Chat, erledige ihn, ohne `alles_erledigen` neu aufzurufen. „Entwirf eine Mail/WhatsApp/SMS …“ (der Knopf „Antwort entwerfen“ schickt Kanal und Empfänger mit) erledigt der Skill antwort-entwerfen: Mail als Entwurfskarte im Thread (`message_compose_v*`), wenn verfügbar, sonst als Outlook-Entwurf über den Mail-Connector; WhatsApp und SMS als Text im Chat zum Kopieren. Gesendet wird nur nach Klick des Beraters auf Senden oder seinem ausdrücklichen Okay.
5. **Fällige Aufgaben**, nur bei `ansicht` `start`: Der Server liest die eigenen Aufgaben, die bis heute fällig oder überfällig sind (mir oder meinen Teams zugewiesen, höchstens 10, früheste zuerst), selbst und zeigt sie auf dem Startbildschirm unter „Fällige Aufgaben“ (Kunde, Titel, Fälligkeit, Art). Nicht übergeben, nicht als Liste ausschreiben, keine neue Karte. Im Text stehen sie zusätzlich („Aufgaben fällig bis heute: …“): nach der Übersicht höchstens einen kurzen Satz dazu (Anzahl, die dringendste) und anbieten, sie durchzugehen. Auf Wunsch `list_tasks` mit `faellig` `heute` und `zustaendig` `ich`; eine erledigte Aufgabe hakt `save_task` mit `status` `done` ab (die Oberfläche selbst ändert nichts; im Baufi Copilot kann der Berater sie auch selbst abhaken). Stehen keine da, nichts sagen.
6. **Hinweis auf Kundenprofile**, nur bei `ansicht` `start` und höchstens einmal am Tag (einmal pro Unterhaltung): `get_profile` aufrufen. Ist dort die Zahl der Vorgänge ohne Kundenprofil größer als 0, am Ende der Antwort einen Satz anbieten: „Noch N Vorgänge ohne Kundenprofil. Soll ich 10 anlegen?“ Bei Ja startet der Skill kundenprofile-aufbauen mit „Bau mir 10 Kundenprofile auf“. Ist die Zahl 0 oder fehlt sie, nichts sagen.

## Antwort

Zuerst zeigt `alles_erledigen` die Bereiche. Danach nur 1–2 Sätze, die die Übersicht nicht wiederholen: womit der Berater anfangen sollte, oder dass nichts anliegt. Bereiche und Fälle nicht als Liste ausschreiben. Beim Startbildschirm dürfen danach die fälligen Aufgaben aus Schritt 5 und der Hinweis auf Vorgänge ohne Kundenprofil aus Schritt 6 stehen.

Fehlt das Tool oder liefert es einen Fehler, stattdessen wie folgt als Text antworten. Drei Blöcke, in dieser Reihenfolge. Darunter die Vorgänge, pro Kunde und Vorgangsnummer ein Absatz. Ereigniszeilen bleiben im Wortlaut des Tools.

- Rückmeldung nötig: Zeilen unter WICHTIG, deren Meldung eine Antwort, eine Unterlage oder eine Frist verlangt.
- Läuft: die übrigen Zeilen unter WICHTIG und die Zeilen unter WEITERE, die die Meldung nicht als abgeschlossen ausweist.
- Erledigt: was die Meldung als Zusage, Abschluss oder erledigt ausweist.

- Höchstens etwa 10 Zeilen über alle Blöcke. Danach ein Satz, dass es weitere Ereignisse gibt und der Berater „mehr zeigen“ sagen kann. Erst dann einen zweiten Aufruf mit `format` `json` machen, und nur wenn er das verlangt.
- Steht im Tooltext, dass die Vorgangsliste abgeschnitten ist oder dass Ereignisse nicht geladen werden konnten, diesen Hinweis am Ende wörtlich wiederholen.
- Ist der Zeitraum leer, sag das in einem Satz. Schlage nichts vor, was nicht im Tooltext steht.

## Regeln

- Fehlen die Tools des Baufi Copilot ganz (Connector nicht verbunden oder nicht angemeldet), sag das in einem Satz: Der Berater soll den Connector Baufi Copilot in Claude verbinden bzw. neu anmelden. Nichts erfinden und nicht aus dem Gedächtnis antworten.
- Nur lesen (außer eine Aufgabe abhaken, wenn der Berater es sagt). Kein Postfach öffnen, keine Mail suchen, nichts senden. `get_profile` nur für den Hinweis in Schritt 6; `list_tasks` und `save_task` nur auf Wunsch des Beraters (Schritt 5). Nichts in Europace anlegen oder ändern, keinen Antrag auslösen. `alles_erledigen` ist nur Anzeige.
- Nichts anzeigen, was nicht in einem Ereignis steht. `was`, `merkmale` und `naechster_schritt` nur daraus.
- `TEST_MODUS` nur, wenn der Berater ausdrücklich Testdaten oder den Testmodus verlangt. Sonst immer `ECHT_GESCHAEFT`.
- Nichts erfinden. Namen, Banken, Zeiten und Meldungen nur aus dem Tooltext. Ist ein Feld leer oder „—“, sag dass die Angabe fehlt.
- Kundennamen so lassen, wie der Server sie liefert.
- Kommt ein Fehlertext zurück, nicht erneut aufrufen. Sag in einem Satz, was der Berater tun kann:
  - „Zu viele Abfragen. Bitte eine Minute warten.“ → eine Minute warten, nicht selbst wiederholen.
  - „Konto nicht gefunden.“ → nach der Kontenbezeichnung fragen. Konten nennt `get_profile`.
  - „Scope cases:read fehlt.“ → die Verbindung zum Baufi Copilot neu anmelden.
  - „Dieses Tool steht nur Finanzierungsmaklern zur Verfügung.“ → das Konto hat nicht die Rolle `LOAN_BROKER`.
  - „datenkontext muss ECHT_GESCHAEFT oder TEST_MODUS sein.“ oder „format muss kompakt oder json sein.“ → das ist ein Aufruffehler. Korrigiere die Parameter einmal, dann nicht weiterprobieren.
  - „seit muss eine Dauer wie 24h oder ein Datum sein.“ → den Zeitraum beim Berater nachfragen.
