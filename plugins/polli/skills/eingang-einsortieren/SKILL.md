---
name: eingang-einsortieren
description: >
  Eingang einsortieren, als geplante Aufgabe ohne Rückfragen: den Ticker aus den Vorgängen, das
  Kundenportal und alle Eingänge aus der Konfiguration (Postfächer, Gesprächsmitschriften, Termine,
  neue Dateien in Kundenordnern)
  seit dem letzten Lauf durchgehen, Kundenprofile anlegen oder aktualisieren und
  für jede neue Anfrage eine Chance „Neue Finanzierung“ mit der Aufgabe „Neue Anfrage bearbeiten“
  anlegen. Greift bei Formulierungen wie „Eingang einsortieren“, „Sortier den Eingang ein“,
  „Pflege die Kundenprofile mit dem, was neu ist“, „Was ist neu reingekommen? Leg Profile und
  Chancen an“, und wenn eine geplante Aufgabe diesen Skill aufruft. Nicht für den Überblick zum
  Abarbeiten (dafür alles-erledigen) und nicht für einen Durchgang über alte Vorgänge
  („Bau mir 10 Kundenprofile auf“, dafür kundenprofile-aufbauen).
metadata:
  trigger: scheduled
  tools: find_cases_by_person, finish_intake, get_customer, get_mail, get_profile, list_opportunities, list_recent_events, save_customer, save_opportunity, save_task, search_mail, start_intake
  skills: kundenprofile-aufbauen, neue-anfrage-bearbeiten
---

# Eingang einsortieren

Aufgabe: im Hintergrund dafür sorgen, dass alles Neue im Baufi Copilot richtig einsortiert ist, bevor der Berater es abarbeitet. Läuft meist als geplante Aufgabe im Projekt „Polli“, also ohne jemanden, der antworten kann. Deshalb **keine Rückfragen**: Was unklar ist, wird eine Aufgabe für den Berater. Gespeichert wird nur im Baufi Copilot; nichts senden, nichts in Europace ändern, Mails nur lesen.

## Ablauf

1. `get_profile` einmal aufrufen: Teams und die Konfiguration des Beraters (`konfiguration`). Bei keinem Team: in einem Satz sagen, dass ein Admin den Berater einem Team zuordnen muss, und aufhören. Bei mehreren Teams gilt das Team aus dem Auftrag der geplanten Aufgabe; steht keins drin, alle Teams und pro Kunde das Team seiner Vorgänge.
2. **Zeitraum.** `start_intake` aufrufen; `seit` nur mitgeben, wenn der Auftrag einen Zeitraum nennt („seit 4h“). Es liefert `lauf_id` und `seit`: ab dem Ende des letzten erfolgreichen Laufs, also auch das, was ausgefallene oder fehlgeschlagene Läufe verpasst haben. Dieses `seit` gilt für alle Eingänge. Der Lauf darf dasselbe zweimal sehen, weil jeder Schritt vorher prüft, ob es schon erledigt ist. Liefert `start_intake` einen Fehler, mit den letzten 24 Stunden weitermachen und es in der Zusammenfassung nennen.
3. **Alle Eingänge lesen**, nur lesen, jeweils seit dem Zeitraum:
   - **Ticker aus dem Baufi Copilot, immer:** `list_recent_events` mit `seit` aus Schritt 2, `nur_relevante` false, `datenkontext` `ECHT_GESCHAEFT`, `format` `kompakt`. Das sind die Ereignisse aus allen Vorgängen (neue Vorgänge, Bankmeldungen, Statuswechsel) und der Block „Neu im Kundenportal“. Er steht nicht in der Konfiguration, gehört aber immer dazu.
   - **Jeder Eingang aus der Konfiguration**, also jeder Eintrag, über den etwas vom Kunden oder Tippgeber hereinkommt, egal mit welchem Zweck:
     - `mailbox`: das Postfach durchsuchen, alle Ordner (Mail-Connector des Beraters); dazu immer das eigene Postfach. Bei `anbieter` `copilot` mit `search_mail` (`seit` = Zeitraum, je einmal `ordner` `posteingang` und `gesendet`) und `get_mail`.
     - `conversation_record`: Gesprächsmitschriften und Sprachnotizen, je nach `zugriff` wie in Schritt 9 von kundenprofile-aufbauen (Connector, Cloud-Ordner, Mail, Projektdateien; `manual` und `none` überspringen).
     - `booking_link`: ist ein Connector zum Buchungstool verbunden (zum Beispiel Calendly), die neu gebuchten Termine lesen; ein gebuchter Ersttermin ist ein Eingang.
     - Neue Eingangsarten (zum Beispiel WhatsApp) genauso: Was in der Konfiguration als Eingang steht, wird gelesen, sobald ein Connector dafür da ist.
     - `file_location` mit `customer_data` (Kundenordner): nur die **Dateiliste**, nicht den Inhalt. Welche Dateien seit dem Zeitraum neu sind (Name, Datum), über den Datei-Connector; lokale Ordner nur mit Zugriff auf den Rechner. Neue Dateien zu einem bekannten Kunden sind Neues zu diesem Kunden (Schritt 4: Profil aktualisieren, dort landen sie in KI-Notiz und Kurzfassung).
     - Kein Eingang ist `claude_project`.
   - Ist ein Eingang aus der Konfiguration nicht erreichbar (Connector fehlt, kein Zugriff), still weiter und in der Zusammenfassung einmal nennen.
   - Gesucht sind **neue Anfragen** (jemand fragt nach einer neuen Finanzierung, auch über einen Tippgeber) und **Neues zu bekannten Kunden** (Antworten, Termine, Mitschriften). Newsletter, Werbung und rein interne Nachrichten gehören nicht dazu.
4. **Pro Person** (Kunde einer neuen Anfrage oder eines neuen Vorgangs):
   - Kundenprofil suchen: `find_cases_by_person` mit `suche` (E-Mail, sonst Name) und das verknüpfte Profil mit `get_customer` laden.
   - Gibt es ein Profil: nur die Quellen aktualisieren, nach Schritt 9 von kundenprofile-aufbauen („Aktualisiere Kunde X“).
   - Gibt es keins und einen Vorgang: das Profil nach kundenprofile-aufbauen anlegen („Profil für Vorgang …“), inklusive Kredite und Quellen.
   - Gibt es keins und keinen Vorgang (Anfrage nur per Mail): mit `save_customer` ein Profil nur mit den Angaben aus der Mail anlegen (`vorname`, `nachname`, `email`; nichts raten), ohne `vorgaenge`.
   - **Unsichere Zuordnung** (zum Beispiel zwei mögliche Profile, nur Name ohne E-Mail): nichts zusammenführen, sondern mit `save_task` eine Aufgabe „Profil prüfen“ (`typ` `check`, `faellig_am` heute) mit kurzer Begründung in `beschreibung` anlegen.
5. **Neue Anfrage einsortieren**, nur bei neuen Anfragen aus Mails oder neuen Vorgängen ohne Chance:
   - Mit `list_opportunities` (`typ` `new_financing`, `kunde_id`) prüfen, ob der Kunde schon eine offene Chance „Neue Finanzierung“ hat. Registriert sich ein Kunde im Kundenportal, legt der Copilot diese Chance selbst an.
   - Keine offene: `save_opportunity` mit `kunde_id`, `typ` `new_financing`, `titel` (zum Beispiel „Neue Anfrage über Tippgeber Müller“), `ki_notiz` (Anlass, Quelle mit Datum, Tippgeber und Partner wie Bauträger oder Verkäufer, falls genannt). Ein neuer Vorgang des Kunden kommt in `vorgaenge`.
   - Dann mit `save_task` an der Chance (`chance_id`) die Aufgabe „Neue Anfrage bearbeiten“: `typ` `follow_up`, `faellig_am` heute, `beschreibung` mit dem Wichtigsten in zwei Sätzen. Gibt es diese Aufgabe an der Chance schon offen, keine zweite.
6. Keine Mails entwerfen und niemanden kontaktieren: Das macht der Berater, wenn er die Aufgabe abarbeitet (Skill neue-anfrage-bearbeiten).
7. **Lauf abschließen, immer**, auch wenn nichts Neues da war oder etwas schiefging: `finish_intake` mit `lauf_id`, `ergebnis`, `neue_chancen`, `aktualisierte_profile` und der Zusammenfassung aus „Antwort“ als `zusammenfassung`.
   - `ok`: alle Eingänge durchgesehen. Ein Eingang, der laut Konfiguration gar nicht erreichbar sein kann (Connector fehlt), macht den Lauf nicht unvollständig; ihn nur nennen.
   - `partial`: ein Eingang hat mitten im Lauf versagt, „Zu viele Abfragen“ oder der Lauf musste abbrechen. Der nächste Lauf holt den Zeitraum dann nach.
   - `failed`: kaum etwas ging, zum Beispiel der Ticker nicht.

## Antwort

Eine kurze Zusammenfassung für den Verlauf der geplanten Aufgabe, höchstens 10 Zeilen:

- Zeitraum und welche Eingänge durchgesehen wurden (Ticker, Postfächer, Mitschriften, Termine, Kundenordner), dazu nicht erreichbare Eingänge.
- Neue Anfragen: je eine Zeile mit Kunde, Quelle und „Chance und Aufgabe angelegt“ bzw. „hatte schon eine Chance“.
- Profile: Anzahl angelegt, aktualisiert; Aufgaben „Profil prüfen“ mit Anzahl.
- Was nicht ging (zum Beispiel Mail-Connector fehlt), in einem Satz.
- Ist nichts Neues da: ein Satz.

## Regeln

- Keine Rückfragen, auch wenn ein Berater mitliest. Unklares wird eine Aufgabe.
- Nichts senden, nichts in Europace ändern, Mails nur lesen. Gespeichert wird nur mit `save_customer`, den Speicher-Tools aus kundenprofile-aufbauen, `save_opportunity` und `save_task`.
- Nur Daten aus den Tools und Mails. Keine Felder raten, keine Steuer-ID im Text.
- Hat ein Kunde eine Kontaktsperre, trotzdem einsortieren, aber in `ki_notiz` und Aufgabe deutlich vermerken.
- `TEST_MODUS` nie in einer geplanten Aufgabe.
- Kommt ein Fehlertext zurück, nicht wiederholen. In der Zusammenfassung in einem Satz nennen; „Zu viele Abfragen“ heißt: `ergebnis` `partial`, den Rest holt der nächste Lauf.
