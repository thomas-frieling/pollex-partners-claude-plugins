---
name: alles-erledigen
description: >
  „Alles erledigen“: zeigen, was beim angemeldeten Finanzierungsmakler ansteht (letzte
  Vorgangsereignisse, fällige Aufgaben, Neues aus dem Kundenportal), und es dann Punkt für Punkt
  im Chat abarbeiten. Greift bei Formulierungen wie „Alles erledigen“, „Was gibt's zu tun?“,
  „Was liegt an?“, „To-dos“, „Lass mal abarbeiten“, „Was gibt's Neues?“, „Was ist heute passiert?“,
  „Was ist seit gestern passiert?“, „Morgenüberblick“, „Was muss ich heute wissen?“. Auch bei einer
  bloßen Begrüßung wie „Hi Polli“ oder „Morgen, Polli“, wenn kein anderes Anliegen erkennbar ist.
  Nicht für einen einzelnen Vorgang oder eine einzelne Familie (dafür vorgang-verlauf) und nicht
  für Konten, Anmeldung oder Konfiguration (dafür polli-status).
metadata:
  trigger: manual
  tools: get_case_events, get_profile, list_recent_events, list_tasks, mark_portal_seen, save_task
  skills: antwort-entwerfen, kundenprofile-aufbauen, neue-anfrage-bearbeiten, erstgespraech-nachbereiten, kundenportal-verwalten
---

# Alles erledigen

Aufgabe: aus den letzten Ereignissen über alle Konten des angemeldeten Beraters, seinen fälligen Aufgaben und dem Kundenportal zusammenstellen, was er erledigen sollte, und es mit ihm im Chat abarbeiten. Kein Postfach öffnen und keine Mails suchen.

## Ablauf

1. Rufe `list_recent_events` genau einmal auf. Lass die Standardwerte stehen:
   - `seit` weglassen (das sind die letzten 24 Stunden)
   - `nur_relevante`: true
   - `datenkontext`: `ECHT_GESCHAEFT`
   - `format`: `kompakt`
   - `konto` weglassen (alle Konten des Beraters)
2. Ereignisse nur aus dem Tooltext. Er ist bereits nach Wichtigkeit sortiert. Klassifikation, Kategorien und Wichtigkeit kommen vom Server. Übernimm sie, bewerte sie nicht neu.
3. Am Ende des Tooltexts hängt der Server zwei Blöcke an, die er selbst liest:
   - „Aufgaben fällig bis heute“: die eigenen Aufgaben, fällig oder überfällig (mir oder meinen Teams zugewiesen, höchstens 10, früheste zuerst).
   - „Neu im Kundenportal“: was Kunden der eigenen Teams im Kundenportal getan haben und noch niemand angesehen hat (Selbstauskunft übergeben, nach der Übergabe geändert oder vor der Übergabe geändert; wie „Eingang Kundenportal“ im Baufi Copilot, höchstens 10, neueste zuerst; jeder Punkt mit `chance_id` und `stand`).
   Fehlt ein Block, gibt es dort nichts.
4. Antworte mit der Übersicht (siehe Antwort) und frag, womit der Berater anfangen will.
5. **Abarbeiten**, wenn der Berater einen Punkt wählt („Fang mit Müller an“, „der erste“, „die Nachforderung“): diesen einen Punkt kurz zeigen (Kunde, Vorgang, was passiert ist, nächster Schritt, nur aus dem Tooltext) und anbieten, was jetzt passt:
   - Antwort an den Kunden: der Skill antwort-entwerfen. Eine Mail zeigst du als Claudes Mail-Entwurfskarte im Thread (`message_compose_v*`), wenn verfügbar, sonst als Outlook-Entwurf über den Mail-Connector; WhatsApp und SMS als Text im Chat zum Kopieren. Gesendet wird nur nach Klick des Beraters auf Senden oder seinem ausdrücklichen Okay.
   - Vollständiger Verlauf: `get_case_events` mit `vorgang` (Nummer oder Name). Meldungen in `list_recent_events` sind gekürzt.
   - Aufgabe „Neue Anfrage bearbeiten“ oder eine Wiedervorlage dazu: weiter mit dem Skill neue-anfrage-bearbeiten; nach einem Erstgespräch und bei „Unterlagen da?“ mit erstgespraech-nachbereiten.
   - Aufgabe: auf Wunsch `list_tasks` mit `faellig` `heute` und `zustaendig` `ich`; eine erledigte Aufgabe hakt `save_task` mit `status` `done` ab, wenn der Berater es sagt.
   - Kundenportal: sagen, wer was getan hat. Selbstauskunft ansehen, daraus einen Vorgang anlegen oder einen Abgleich begleiten: weiter mit dem Skill kundenportal-verwalten (abgleichen selbst macht der Berater im Baufi Copilot). Hat er den Punkt angesehen oder mit dir abgearbeitet, oder sagt er „gesehen“ bzw. „erledigt“, markiere ihn mit `mark_portal_seen` (`chance_id` und `stand` aus dem Block) als gesehen und sag das in einem Halbsatz. Eine Aufgabe dazu hakt das nicht ab; das geht nur mit `save_task`, wenn der Berater es sagt.
   Danach den nächsten offenen Punkt vorschlagen („Weiter mit …?“). Was erledigt ist, merkst du dir nur in diesem Gespräch.
6. **Hinweis auf Kundenprofile**, nur bei einer bloßen Begrüßung und höchstens einmal am Tag (einmal pro Unterhaltung): `get_profile` aufrufen. Ist dort die Zahl der Vorgänge ohne Kundenprofil größer als 0, am Ende der Antwort einen Satz anbieten: „Noch N Vorgänge ohne Kundenprofil. Soll ich 10 anlegen?“ Bei Ja startet der Skill kundenprofile-aufbauen mit „Bau mir 10 Kundenprofile auf“. Ist die Zahl 0 oder fehlt sie, nichts sagen.

## Antwort

Kurz und zum Auswählen, nicht als Bericht. In dieser Reihenfolge, leere Teile weglassen:

1. **Was ansteht:** pro Kategorie aus dem Tooltext eine fette Zeile mit der Anzahl (in der Reihenfolge des Tooltexts), darunter pro Punkt eine Zeile: Kunde (Vorgangsnummer) – was passiert ist bzw. was zu tun ist, Frist falls genannt. Ereignisse, die nichts vom Berater brauchen, in einer Zeile „Läuft, nur zur Info: N“ zusammenfassen.
2. **Fällige Aufgaben:** Anzahl, dann die Aufgaben je eine Zeile (Titel, Kunde, „überfällig“ falls so).
3. **Neu im Kundenportal:** immer nennen, wenn der Block da ist, auch wenn sonst nichts anliegt: je eine Zeile, wer was getan hat. Damit geht nichts aus dem Kundenportal unter.
4. Ein Satz, womit du anfangen würdest, und die Frage, womit der Berater anfangen will.

- Höchstens etwa 15 Zeilen. Gibt es mehr, die wichtigsten zeigen und sagen, dass es weitere gibt („mehr zeigen“). Erst dann einen zweiten Aufruf mit `format` `json`, und nur wenn er das verlangt.
- Steht im Tooltext, dass die Vorgangsliste abgeschnitten ist oder dass Ereignisse nicht geladen werden konnten, diesen Hinweis am Ende wörtlich wiederholen.
- Ist nichts los (keine Ereignisse, keine fälligen Aufgaben, nichts im Kundenportal), sag das in einem Satz. Schlage nichts vor, was nicht im Tooltext steht.

## Regeln

- Fehlen die Tools des Baufi Copilot ganz (Connector nicht verbunden oder nicht angemeldet), sag das in einem Satz: Der Berater soll den Connector Baufi Copilot in Claude verbinden bzw. neu anmelden. Nichts erfinden und nicht aus dem Gedächtnis antworten.
- Nur lesen (außer eine Aufgabe abhaken, wenn der Berater es sagt, und einen Punkt aus dem Kundenportal als gesehen markieren wie in Schritt 5). Kein Postfach öffnen, keine Mail suchen, nichts senden. `get_profile` nur für den Hinweis in Schritt 6; `list_tasks` und `save_task` nur auf Wunsch des Beraters. Nichts in Europace anlegen oder ändern, keinen Antrag auslösen (einen Vorgang aus der Selbstauskunft legt nur kundenportal-verwalten an).
- Nichts zeigen, was nicht im Tooltext steht. Was passiert ist und der nächste Schritt nur aus der Meldung.
- `TEST_MODUS` nur, wenn der Berater ausdrücklich Testdaten oder den Testmodus verlangt. Sonst immer `ECHT_GESCHAEFT`. Im Testmodus gibt es keine Aufgaben und kein Kundenportal.
- Nichts erfinden. Namen, Banken, Zeiten und Meldungen nur aus dem Tooltext. Ist ein Feld leer oder „—“, sag dass die Angabe fehlt.
- Kundennamen so lassen, wie der Server sie liefert.
- Kommt ein Fehlertext zurück, nicht erneut aufrufen. Sag in einem Satz, was der Berater tun kann:
  - „Zu viele Abfragen. Bitte eine Minute warten.“ → eine Minute warten, nicht selbst wiederholen.
  - „Konto nicht gefunden.“ → nach der Kontenbezeichnung fragen. Konten nennt `get_profile`.
  - „Scope cases:read fehlt.“ → die Verbindung zum Baufi Copilot neu anmelden.
  - „Dieses Tool steht nur Finanzierungsmaklern zur Verfügung.“ → das Konto hat nicht die Rolle `LOAN_BROKER`.
  - „datenkontext muss ECHT_GESCHAEFT oder TEST_MODUS sein.“ oder „format muss kompakt oder json sein.“ → das ist ein Aufruffehler. Korrigiere die Parameter einmal, dann nicht weiterprobieren.
  - „seit muss eine Dauer wie 24h oder ein Datum sein.“ → den Zeitraum beim Berater nachfragen.
