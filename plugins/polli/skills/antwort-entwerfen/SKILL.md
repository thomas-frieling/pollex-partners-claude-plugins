---
name: antwort-entwerfen
description: >
  Antwort an Kunden zu einem Vorgang entwerfen: Mail als Entwurfskarte im Thread (sonst als
  Outlook-Entwurf), WhatsApp oder SMS als Text zum Kopieren. Greift bei „Entwirf eine
  Mail/WhatsApp/SMS an …“ (auch beim Abarbeiten in „Alles erledigen“), „Schreib Familie Müller wegen
  …“, „Mail an die Beckers“, „WhatsApp an Herrn Wagner“, „Lege diese Mail als Entwurf in meinem
  Outlook an“. Nicht für den Überblick (dafür alles-erledigen), nicht für den Verlauf eines Vorgangs
  (dafür vorgang-verlauf) und nicht für Mails wegen Prolongation oder Anschlussfinanzierung (dafür
  prolongation).
metadata:
  trigger: manual
  tools: create_mail_draft, get_case_contacts, get_case_events, get_customer, get_profile, save_setting
---

# Antwort entwerfen

Aufgabe: eine Antwort an den Kunden entwerfen und als Entwurf zeigen. Gesendet wird nur nach Klick des Beraters auf Senden oder seinem ausdrücklichen Okay. Baufi Copilot selbst sendet nie.

## Ablauf

1. Kanal und Empfänger klären.
   - Vorgangsnummer klären (steht sie im Auftrag, nimm sie, sonst `get_case_events` mit dem Namen, bei mehreren Treffern nachfragen). Dann `get_case_contacts` genau einmal: `vorgang` immer, `antrag` nur, wenn der Auftrag eine Antragsnummer nennt. Kanal wie gewünscht, sonst Mail. Mail an alle Antragsteller mit Mail-Adresse, WhatsApp und SMS nur an Antragsteller 1 mit `messagingNumber`.
   - Kontaktdaten nicht als Liste im Chat ausschreiben.
2. Den Entwurf schreiben, sachlich und nur mit Fakten aus dem Auftrag und den Tools. Nichts erfinden: keine Fristen, Beträge, Links oder Unterlagen, die nicht geliefert wurden. Fehlt etwas, eine Platzhalterzeile in eckigen Klammern, zum Beispiel [Upload-Link einfügen].
   - Anrede: so, wie der Berater es in seinen Projektanweisungen festgelegt hat, sonst Sie.
   - Mail: Betreff, Anrede mit Namen, kurzer Text, Gruß mit dem Namen des Beraters (aus `get_profile`, wenn nötig).
   - Soll der Kunde einen Termin buchen: den Terminlink aus `get_profile` (`konfiguration`, `booking_link`) mit passendem Zweck nehmen, `first_meeting` für ein erstes Gespräch, sonst `follow_up`. Fehlt er, die Zeile [Terminlink einfügen] und nach dem Entwurf einmal anbieten, den Link mit `save_setting` zu speichern.
   - WhatsApp und SMS: zwei bis vier Sätze, ohne Betreff.
3. Zeigen:
   - **Mail:** als Entwurfskarte im Thread (Claudes eigene Mail-Entwurfskarte, `message_compose_v*`), wenn verfügbar, mit Empfängern, Betreff und Text. Sonst über den Mail-Connector des Beraters (Microsoft 365, sonst zum Beispiel Gmail) oder, bei einem Postfach mit Anbieter `copilot`, mit `create_mail_draft` (bei einer Antwort mit `antwort_auf`) als **Entwurf** anlegen und in einem Satz bestätigen, dass er im Ordner Entwürfe liegt. Ist keins von beidem da, den Entwurf als Text im Chat zeigen (An, Betreff, Text) und in einem Satz sagen, dass der Berater Microsoft 365 in Claude verbinden kann.
   - **WhatsApp und SMS:** dafür gibt es keine Entwurfskarte. Den Text im Chat zum Kopieren zeigen, darüber eine Zeile mit Empfänger und Nummer. Fehlt eine Handynummer, das in einem Satz sagen.
4. Danach höchstens ein kurzer Satz. Den Entwurf nicht zusätzlich als Text wiederholen, wenn die Karte oder der Outlook-Entwurf ihn schon zeigt.

## Ändern

Schreibt der Berater eine Änderung in den Chat (zum Beispiel kürzer, förmlicher, persönlicher): den Text umschreiben und wieder genauso zeigen, gleicher Kanal, gleiche Empfänger. Kontakte nicht neu holen. Liegt der Entwurf schon in Outlook, den Entwurf dort aktualisieren statt einen zweiten anzulegen.

## Weiter in Outlook

Kommt „Lege diese Mail als Entwurf in meinem Outlook an“ (oder „in meinem Postfach“): über den Mail-Connector, bei Anbieter `copilot` mit `create_mail_draft`, einen **Entwurf** mit genau diesen Angaben anlegen und in einem Satz bestätigen. Nie senden. Ist kein Mail-Connector verbunden, in einem Satz sagen, dass der Berater Microsoft 365 in Claude verbinden kann.

## Regeln

- Fehlen die Tools des Baufi Copilot ganz (Connector nicht verbunden oder nicht angemeldet), sag das in einem Satz: Der Berater soll den Connector Baufi Copilot in Claude verbinden bzw. neu anmelden. Nichts erfinden und nicht aus dem Gedächtnis antworten.
- Senden nur nach Klick des Beraters auf Senden in der Entwurfskarte oder seinem ausdrücklichen Okay im Chat. Nie von dir aus senden, auch keinen Outlook-Entwurf. Nichts in Europace ändern.
- Mail-Adressen und Telefonnummern nur genau so, wie sie aus `get_case_contacts`, dem Kundenprofil (`get_customer`) oder vom Berater kommen. Keine Adresse und keine Nummer raten oder umformen.
- `TEST_MODUS` nur, wenn der Berater ausdrücklich Testdaten verlangt.
- Kommt ein Fehlertext zurück, nicht erneut aufrufen. Sag in einem Satz, was der Berater tun kann (siehe Skill polli-status).
