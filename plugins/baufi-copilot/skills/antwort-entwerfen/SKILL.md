---
name: antwort-entwerfen
description: >
  Antwort an Kunden zu einem Vorgang entwerfen, als Mail, WhatsApp oder SMS, und als Karte mit
  Vorschau und Knöpfen anzeigen. Greift bei „Entwirf eine Mail/WhatsApp/SMS an …“ (auch wenn das aus
  „Alles erledigen“ kommt), „Schreib Familie Müller wegen …“, „Mail an die Beckers“, „WhatsApp an
  Herrn Wagner“, „Lege diese Mail als Entwurf in meinem Outlook an“. Nicht für den Überblick (dafür
  alles-erledigen), nicht für den Verlauf eines Vorgangs (dafür vorgang-verlauf) und nicht für Mails
  wegen Prolongation oder Anschlussfinanzierung (dafür prolongation).
---

# Antwort entwerfen

Aufgabe: eine Antwort an den Kunden entwerfen und mit `antwort_anzeigen` als Karte zeigen. Die Karte ist nur Vorschau. Der Berater macht über die Knöpfe in WhatsApp, per SMS, in Outlook oder im Mail-Programm weiter und sendet dort selbst. Polli sendet nie.

## Ablauf

1. Kanal und Empfänger klären.
   - Kommt der Auftrag aus „Alles erledigen“, stehen Kanal (`mail`, `whatsapp` oder `sms`), Empfänger mit Mail-Adresse bzw. Nummer, Kunde, Vorgang und Anlass im Kontext. Genau diese nehmen, keine Kontakte dazunehmen und `get_case_contacts` nicht aufrufen.
   - Sonst: Vorgangsnummer klären (steht sie im Auftrag, nimm sie, sonst `get_case_events` mit dem Namen, bei mehreren Treffern nachfragen). Dann `get_case_contacts` genau einmal: `vorgang` immer, `antrag` nur, wenn der Auftrag eine Antragsnummer nennt. Kanal wie gewünscht, sonst `mail`. Mail an alle Antragsteller mit Mail-Adresse, WhatsApp und SMS nur an Antragsteller 1 mit `messagingNumber`.
   - Kontaktdaten nicht im Chat auflisten.
2. Den Entwurf schreiben, sachlich und nur mit Fakten aus dem Auftrag und den Tools. Nichts erfinden: keine Fristen, Beträge, Links oder Unterlagen, die nicht geliefert wurden. Fehlt etwas, eine Platzhalterzeile in eckigen Klammern, zum Beispiel [Upload-Link einfügen].
   - Anrede: so, wie der Berater es in seinen Projektanweisungen festgelegt hat, sonst Sie.
   - Mail: Betreff, Anrede mit Namen, kurzer Text, Gruß mit dem Namen des Beraters (aus `get_profile`, wenn nötig).
   - WhatsApp und SMS: zwei bis vier Sätze, ohne Betreff.
3. `antwort_anzeigen` genau einmal aufrufen: `kunde`, `vorgang_id`, `antrag_id` wenn bekannt, `kanal`, und
   - bei `mail`: `mail` mit `an` (Name und Mail), `betreff`, `text`;
   - bei `whatsapp` oder `sms`: `nachricht` mit `empfaenger` (Name und `nummer` = `messagingNumber`) und `text`. Fehlt eine Handynummer, leere Empfängerliste: dann kopiert der Berater den Text.
4. Danach höchstens ein kurzer Satz. Den Entwurf nicht als Text wiederholen und keine eigenen Knöpfe oder Optionen auflisten, die Karte hat sie.

## Ändern

Kommt „Formuliere die Mail/WhatsApp/SMS … kürzer/förmlicher/persönlicher“ mit dem bisherigen Text, oder schreibt der Berater eine eigene Änderung in den Chat: den Text umschreiben und wieder mit `antwort_anzeigen` zeigen, gleicher Kanal, gleiche Empfänger. Kontakte nicht neu holen.

## Weiter in Outlook

Kommt „Lege diese Mail als Entwurf in meinem Outlook an. Nicht senden.“: Ist Microsoft 365 verbunden, dort einen **Entwurf** mit genau diesen Angaben anlegen und in einem Satz bestätigen, dass er im Ordner Entwürfe liegt. Ist stattdessen ein anderer Mail-Connector verbunden (zum Beispiel Gmail), dort. Nie senden. Ist keiner verbunden, in einem Satz sagen, dass der Berater Microsoft 365 in Claude verbinden oder auf der Karte „oder im Mail-Programm öffnen“ nutzen kann.

## Regeln

- Fehlen die Tools des Baufi Copilot ganz (Connector nicht verbunden oder nicht angemeldet), sag das in einem Satz: Der Berater soll den Connector Baufi Copilot in Claude verbinden bzw. neu anmelden. Nichts erfinden und nicht aus dem Gedächtnis antworten.
- Nichts senden, nichts in Europace ändern. `antwort_anzeigen` ist nur Anzeige.
- Telefonnummern und Mail-Adressen nur aus „Alles erledigen“ oder `get_case_contacts`. Keine Nummer raten oder umformen.
- `TEST_MODUS` nur, wenn der Berater ausdrücklich Testdaten verlangt.
- Kommt ein Fehlertext zurück, nicht erneut aufrufen. Sag in einem Satz, was der Berater tun kann (siehe Skill zugang-und-konten).
