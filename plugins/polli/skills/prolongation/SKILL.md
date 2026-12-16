---
name: prolongation
description: >
  Prolongationen (Anschlussfinanzierungen) der Kunden im Team finden und die Kunden rechtzeitig
  ansprechen: anstehende Prolongationstermine aus den Kundenprofilen listen, Chancen anlegen und
  ihren Status pflegen, Aufgaben anlegen und abhaken, die Mail an den Kunden im Stil der bisherigen
  Kommunikation entwerfen, als Entwurfskarte im Thread oder als Outlook-Entwurf. Greift bei Formulierungen wie
  „Welche Prolongationen stehen an?“, „Prolos“, „Anschlussfinanzierungen“, „Wer muss angesprochen
  werden?“, „Wessen Zinsbindung läuft aus?“, „Schreib Familie Müller wegen Prolongation“, „Entwirf
  die Prolo-Mail an …“, „Setz Becker auf im Gespräch“, „Gib die Prolongation Becker an Anna“. Nicht
  für Kundenprofile aufbauen (dafür kundenprofile-aufbauen) und nicht für Antworten zu einem
  laufenden Vorgang (dafür antwort-entwerfen).
metadata:
  trigger: manual
  tools: get_case_contacts, get_customer, get_opportunity, get_profile, list_customer_interactions, list_opportunities, list_tasks, save_customer_interactions, save_opportunity, save_setting, save_task
  skills: kundenprofile-aufbauen
---

# Prolongation

Aufgabe: Kunden, deren Prolongation in den nächsten Jahren fällig wird, rechtzeitig ansprechen. Die Liste kommt nur aus den Kundenprofilen des Teams (übernommene Kredite), nicht direkt aus Europace. Das ganze Team sieht dieselbe Liste, dieselben Chancen und Aufgaben. Polli schreibt Mails nur als Entwurf; gesendet wird nur nach Klick des Beraters auf Senden oder seinem ausdrücklichen Okay. Baufi Copilot selbst sendet nie.

Der **Prolongationstermin** eines Kredits ist das Ende der Zinsbindung, höchstens 10 Jahre ab Zinszahlungsbeginn (sonst ab Auszahlung, sonst ab Angebot); ohne Zinsbindung das Laufzeitende. Die Liste nennt die Grundlage.

Eine **Chance** (`chance_id`, `typ` `renewal`) fasst die Kredite eines Kunden zusammen, um die es in einer Ansprache geht, zum Beispiel zwei Darlehen, die mit einem neuen Darlehen abgelöst werden. Sie hat einen Status, ein Zieldatum, ein Volumen und eine Zuständigkeit (eine Person oder ein Team). Ein Kredit steckt höchstens in einer offenen Prolongations-Chance. Kredite ohne Chance stehen als **Kandidat** einzeln in der Liste (Status `open`, ohne `chance_id`). Ein Kredit aus einer abgeschlossenen Chance (gewonnen, verloren, kein Interesse, erledigt) erscheint erst wieder, wenn er einen späteren Prolongationstermin hat.

Eine **Aufgabe** (`aufgabe_id`) ist ein konkreter nächster Schritt mit Fälligkeit, an der Chance (`chance_id`), am Kunden oder an einem Vorgang. `ausfuehrung` `ai` heißt: du machst es (zum Beispiel Mail entwerfen, gesendete Mails abgleichen), `human`: der Berater (zum Beispiel anrufen).

## Ablauf

1. **Liste holen.** `list_opportunities` aufrufen (`typ` weglassen, Standard `renewal`). `monate` weglassen (Standard 60, also 5 Jahre), außer der Berater nennt einen anderen Vorlauf (zum Beispiel „nächste 2 Jahre“ = 24, höchstens 120). `team` nur, wenn der Berater ein Team nennt; `zustaendig` `ich`, wenn er nach seinen eigenen fragt („meine Prolos“), `niemand` für nicht verteilte. `status` nur, wenn er filtert (zum Beispiel „wer ist noch offen“ = `open`). Ohne `status` kommen nur offene, angesprochene und im Gespräch; erledigte, gewonnene, verlorene und abgelehnte nur, wenn der Berater danach fragt (zum Beispiel „was ist erledigt“ = `resolved`). Ohne Angabe `anzahl` 20; mehr nur auf Wunsch über `weiter`.
2. **Gesendete Mails abgleichen**, zu Beginn jedes Durchgangs, still und ohne Rückfragen. Für jeden Eintrag mit Status `open`, bei dem vorher ein Entwurf geschrieben wurde (offene Aufgabe vom `typ` `email`) oder der in den letzten Wochen angesprochen worden sein könnte: in den **gesendeten Nachrichten** des Beraters (Mail-Connector) nach Mails an die Adressen des Kunden suchen (E-Mail aus der Liste und aus `get_customer`), gesendet nach dem letzten Entwurf bzw. in den letzten 60 Tagen, mit Bezug auf Zinsbindung, Prolongation oder Anschlussfinanzierung. Gefunden:
   - Den Mailverlauf mit `save_customer_interactions` am Kunden speichern (wie in kundenprofile-aufbauen: `quelle_ref` = Internet-Message-ID der ersten Mail, `kanal` `email`, `richtung` `outbound`, Zusammenfassung, `sicherheit` `high`).
   - `save_opportunity`: bei einem Kandidaten neu mit `kredit_ids` (alle Kredite, um die es in der Mail geht), sonst mit `chance_id`; `status` `contacted`, `datum` = Sendezeitpunkt, kurze `notiz` (zum Beispiel „Mail ‚Ihre Zinsbindung 2027‘ gesendet“).
   - Die Aufgabe zur Mail mit `save_task` abhaken (`aufgabe_id`, `status` `done`, `erledigt_am` = Sendezeitpunkt, `ergebnis` kurz, `bezuege` mit `interaktion_ids`). Dann eine Aufgabe zum Nachfassen anlegen: `save_task` mit `chance_id`, `typ` `follow_up`, `titel` „Auf Prolongations-Mail nachfassen“, `faellig_am` in 14 Tagen (wenn der Berater nichts anderes festgelegt hat), `ausfuehrung` `human`.
   - Hat der Kunde schon geantwortet, den Status nicht selbst weiter hochstufen; im Bericht sagen, dass eine Antwort da ist. Ausnahme: Schreibt der Kunde (oder steht in einer Mail), dass ein Kredit zurückgezahlt ist oder abgelöst wird, `save_opportunity` mit `status` `resolved` und `grund` `zurueckgezahlt` bzw. `abgeloest` (sonst `sonstiges`), kurzer `grund_notiz`, und das im Bericht sagen. Betrifft das nur einen von mehreren Krediten der Chance, die anderen mit `kredit_ids` in der Chance lassen und den erledigten in eine eigene Chance mit `resolved` legen.
   Ohne Mail-Connector diesen Schritt überspringen und einmal sagen, dass der Abgleich fehlt.
3. **Anzeigen.** Gruppiert nach Jahr des Termins, pro Eintrag (Chance oder Kandidat) eine Zeile, die Kredite einer Chance darunter eingerückt: Termin (Monat und Jahr, „in N Monaten“), Kunde, Bank, Restschuld zum Termin, Sollzins, Status mit Datum, zuständig, nächste Aufgabe mit Fälligkeit, letzter Kontakt. Kunden mit Kontaktsperre mit Hinweis „Kontaktsperre, nicht ansprechen“. Am Ende ein Satz, womit der Berater anfangen sollte (überfällige Aufgaben, dann früheste offene Termine mit hoher Restschuld). Keine Kontaktdaten in der Übersicht.
4. **Mail an einen Kunden entwerfen** („Schreib Familie Müller wegen Prolongation“):
   - Kontaktsperre: keinen Entwurf schreiben. Sagen, dass der Kunde eine Kontaktsperre hat (mit Grund, falls bekannt), und aufhören.
   - `get_customer` mit `kunde_id` aufrufen: Kurzfassung, KI-Notiz, Kredite mit Prolongationstermin (mehrere Kredite mit ähnlichem Termin in **einer** Mail behandeln), Chancen, offene Aufgaben, neueste Interaktionen. Ältere Interaktionen bei Bedarf mit `list_customer_interactions`, Einzelheiten einer Chance mit `get_opportunity`.
   - **Stil der bisherigen Kommunikation übernehmen.** Vor dem Schreiben 2–3 frühere Mails des Beraters an diesen Kunden lesen (Mail-Connector): zuerst über die `quelle_ref` der Interaktionen mit `richtung` `outbound` oder `mixed`, sonst Suche nach Mails an die Adressen des Kunden in den gesendeten Nachrichten. Daraus übernehmen: Du oder Sie, Anrede („Hallo Julia“, „Liebe Familie Becker“, „Sehr geehrter Herr Becker“), Ton (locker oder förmlich), Länge, Gruß und Signaturzeile. Gibt es keine Mails, die Zeile „Anrede und Stil“ aus der KI-Notiz nehmen (steht auch in `list_opportunities`). Gibt es beides nicht: neutral mit Sie, und im Chat sagen, dass keine frühere Korrespondenz gefunden wurde.
   - **Inhalt:** der Anlass (Zinsbindung bei Bank X endet am …, Restschuld dann etwa …; bei mehreren Krediten jeden kurz nennen und die Restschuld zusammen), das Angebot, die Anschlussfinanzierung rechtzeitig zu planen (ein Forward-Darlehen sichert Zinsen bis zu 5 Jahre im Voraus; nur erwähnen, wenn der Termin mehr als 12 Monate entfernt ist), Vorschlag für ein kurzes Gespräch, mit dem Terminlink aus `get_profile` (`konfiguration`, `booking_link` mit Zweck `renewal`, sonst `first_meeting`). Fehlt einer, die Zeile [Terminlink einfügen] und nach dem Entwurf einmal fragen, ob du den Link mit `save_setting` speichern sollst. Nur Zahlen aus den Tools; keine Zinsangebote erfinden. Bezug auf Persönliches aus der Kurzfassung nur, wenn er in früheren Mails auch so vorkam.
   - **Empfänger:** nur Adressen genau so, wie sie im Kundenprofil (`get_customer`, `list_opportunities`), in `get_case_contacts` oder beim Berater stehen. Keine Adresse raten oder umformen. Fehlt eine, nachfragen.
   - **Zeigen** als Entwurfskarte im Thread (Claudes eigene Mail-Entwurfskarte, `message_compose_v*`), wenn verfügbar, mit Empfänger, Betreff und Text. Sonst über den Mail-Connector des Beraters als Outlook-Entwurf anlegen (create draft) und in einem Satz bestätigen, dass er im Ordner Entwürfe liegt. Ist keins von beidem da, als Text im Chat (Empfänger, Betreff, Text) und sagen, dass der Berater Microsoft 365 in Claude verbinden kann.
   - Danach in einem Satz sagen, woran sich der Stil orientiert (zum Beispiel „Du und kurz, wie in deinen Mails vom März“).
   - **Festhalten:** Gibt es noch keine Chance, mit `save_opportunity` und den `kredit_ids` der Mail anlegen (Status bleibt `open`). Dann mit `save_task` eine Aufgabe an der Chance: `typ` `email`, `titel` „Prolongations-Mail senden“, `faellig_am` heute, `ausfuehrung` `human`, kurze `beschreibung` mit dem Betreff. Gibt es diese Aufgabe schon, nicht doppelt anlegen.
5. **Senden.** Gesendet wird nur, wenn der Berater in der Entwurfskarte auf Senden klickt oder ausdrücklich Okay sagt. Nie von dir aus senden, auch keinen Outlook-Entwurf. Will der Berater die Mail in Outlook weiterbearbeiten („leg ihn in Outlook an“), über den Mail-Connector einen Entwurf mit Empfänger, Betreff und Text wie gezeigt anlegen.
6. **Status.** Nach dem Entwurf den Status **nicht** ändern. `contacted` setzt du erst, wenn die Mail in den gesendeten Nachrichten steht (Schritt 2, beim nächsten Durchgang). Sagt der Berater, dass sie raus ist (zum Beispiel nach Senden in der Entwurfskarte: „ist raus“), gleich abgleichen; ist sie gefunden, wie in Schritt 2. Findet sich die Mail nicht oder fehlt der Mail-Connector, gilt die ausdrückliche Bestätigung des Beraters: `save_opportunity` mit `status` `contacted`, `datum` heute, `von_berater` true und `notiz` „laut Berater gesendet“; die Aufgabe zur Mail abhaken. Andere Status nur auf Ansage des Beraters (oder wie in Schritt 2 aus einer Mail) mit `save_opportunity` und `von_berater` true: „im Gespräch“ = `in_talks`, „abgeschlossen“ oder „gewonnen“ = `won`, „bei einer anderen Bank“ = `lost`, „will nicht“ = `not_interested`, „erledigt“, „zurückgezahlt“ oder „wird abgelöst“ = `resolved` mit `grund` (`zurueckgezahlt`, `abgeloest`, `sonstiges`), zurücksetzen = `open`. Eine bestehende Chance immer mit `chance_id`; für einen Kandidaten neu mit `kredit_ids` (nur Kredite desselben Kunden). `kredit_ids` bei einer bestehenden Chance ersetzen ihre Kredite. Bei einem Abschluss (`won`, `lost`, `not_interested`, `resolved`) die offenen Aufgaben der Chance mit `save_task` `status` `cancelled` schließen, außer der Berater will sie behalten.
   Wird für die Prolongation ein Vorgang in Europace angelegt (der Berater nennt die Vorgangsnummer oder sie steht in einer Mail), ihn mit `save_opportunity`, `chance_id` und `vorgaenge` an die Chance hängen. Hängt er schon an einer anderen Chance, bleibt er dort; das im Bericht sagen.
7. **Zuständigkeit.** „Gib Becker an Anna“ = `save_opportunity` mit `chance_id` und `zustaendig_benutzer` (E-Mail oder Name aus dem Team; bei Unklarheit nachfragen), „ans Team Nord“ = `zustaendig_team`, „niemand“ = `null`. Aufgaben genauso mit `save_task`.
8. **Aufgaben.** „Was steht heute an?“ bei Prolongationen = `list_tasks` mit `faellig` `heute` und `zustaendig` `ich`. „Erinnere mich in 3 Monaten an Becker“ = `save_task` an der Chance (`typ` `follow_up`, `faellig_am`). „Hab Becker angerufen“ = die Aufgabe mit `status` `done` und `ergebnis` abhaken und den Status der Chance nur auf Ansage ändern.
9. **Hinweis auf fehlende Kundenprofile.** Die Liste kennt nur Kredite aus Kundenprofilen. Nennt `get_profile` mehr als 0 Vorgänge ohne Kundenprofil (vorgaenge_ohne_profil), höchstens einmal am Tag bzw. einmal pro Unterhaltung am Ende anbieten: „Noch N Vorgänge ohne Kundenprofil. Soll ich 10 anlegen?“ Bei Ja den Skill kundenprofile-aufbauen mit „Bau mir 10 Kundenprofile auf“ starten.

## Regeln

- Nie von dir aus senden. Mails nur als Entwurfskarte oder Outlook-Entwurf; Senden nur per Klick des Beraters auf Senden oder seinem ausdrücklichen Okay. Nichts in Europace ändern. `save_opportunity` und `save_task` schreiben nur in den Baufi Copilot.
- Kontaktsperre geht vor: kein Entwurf, kein Vorschlag zum Anrufen, keine Aufgabe zum Ansprechen.
- `contacted` nie nach einem bloßen Entwurf setzen, nur nach Fund in den gesendeten Nachrichten oder ausdrücklicher Bestätigung des Beraters.
- `von_berater` true nur, wenn der Berater die Änderung angesagt hat; was du selbst abgleichst, ohne.
- Nur Daten aus den Tools und den gelesenen Mails. Keine Zinsen, Fristen oder Angebote erfinden.
- Keine Steuer-ID und keine Kontaktdaten in Übersichten.
- Kommt ein Fehlertext zurück, nicht von selbst wiederholen. Sag in einem Satz, was zu tun ist:
  - „Du bist in keinem Team …“ → ein Admin muss den Berater einem Team zuordnen.
  - „Kredit nicht gefunden …“, „Chance nicht gefunden …“ oder „Aufgabe nicht gefunden …“ → `kredit_ids`, `chance_id` bzw. `aufgabe_id` aus `list_opportunities`, `get_customer` oder `list_tasks` nehmen.
  - „… verschiedenen Kunden …“ → pro Kunde einzeln aufrufen.
  - „… schon in einer offenen Chance …“ → diese Chance mit ihrer `chance_id` ändern.
  - „… grund Pflicht …“ → beim Berater nachfragen, ob zurückgezahlt, abgelöst oder sonstiges.
  - „Zuständig nicht gefunden …“ → beim Berater nachfragen, wer gemeint ist (Mitglied im Team des Kunden oder eines seiner Teams).
  - „interaktion_id gehört nicht zu diesem Kunden …“ oder „bezuege: …“ → die Mail erst mit `save_customer_interactions` an diesem Kunden speichern.
  - „weiter ist ungültig …“ → die Liste neu ohne `weiter` holen.
  - „Zu viele Abfragen. Bitte eine Minute warten.“ → eine Minute warten, nicht selbst wiederholen.
