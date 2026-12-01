---
name: antwort-entwerfen
description: >
  Antwort an Kunden zu einem Vorgang entwerfen, als Mail und als kurze Nachricht für WhatsApp oder SMS,
  und zum Bearbeiten anzeigen. Greift bei „Entwirf eine Antwort an …“ (auch wenn das aus „Alles erledigen“
  kommt), „Schreib Familie Müller wegen …“, „Mail an die Beckers“, „WhatsApp an Herrn Wagner“,
  „Lege diese Mail als Entwurf in meinem Postfach an“. Nicht für den Überblick (dafür alles-erledigen)
  und nicht für den Verlauf eines Vorgangs (dafür vorgang-verlauf).
---

# Antwort entwerfen

Aufgabe: eine Antwort an den Kunden (oder an die Bank) entwerfen und mit `antwort_anzeigen` zeigen. Der Berater bearbeitet, speichert, öffnet oder kopiert den Entwurf selbst. Polli sendet nie.

## Ablauf

1. Vorgangsnummer klären. Steht sie im Auftrag, nimm sie. Sonst `get_case_events` mit dem Namen aufrufen und die Nummer daraus nehmen. Bei mehreren Treffern nachfragen.
2. `get_case_contacts` genau einmal aufrufen: `vorgang` immer, `antrag` nur, wenn der Auftrag eine Antragsnummer nennt (dann sind die Antragstellerdaten die, die an die Bank gingen). Nur die Kontakte verwenden, die die Antwort braucht. Kontaktdaten nicht im Chat auflisten.
3. Den Entwurf schreiben, sachlich und nur mit Fakten aus dem Auftrag und den Tools. Nichts erfinden: keine Fristen, Beträge, Links oder Unterlagen, die nicht geliefert wurden. Fehlt etwas, eine Platzhalterzeile in eckigen Klammern, zum Beispiel [Upload-Link einfügen].
   - Anrede: so, wie der Berater es in seinen Projektanweisungen festgelegt hat, sonst Sie.
   - Mail: Betreff, Anrede mit Namen, kurzer Text, Gruß mit dem Namen des Beraters (aus `get_profile`, wenn nötig).
   - Nachricht: zwei bis vier Sätze, locker, ohne Betreff.
4. `antwort_anzeigen` genau einmal aufrufen: `kunde`, `vorgang_id`, `antrag_id` wenn bekannt, `mail` (`an` mit Name und Mail der Empfänger, `betreff`, `text`) und `nachricht` (`empfaenger` nur Kontakte mit `messagingNumber`, als `nummer`; `text`). Fehlt eine Handynummer, `nachricht` trotzdem mitgeben, mit leerer Empfängerliste: dann kann der Berater den Text kopieren. `kanal` `nachricht` nur, wenn der Berater ausdrücklich eine Nachricht wollte.
5. Danach ein Satz, nicht den Entwurf wiederholen.

## Anders formulieren

Kommt „Formuliere die Mail/Nachricht … kürzer/förmlicher/persönlicher“ mit Ausgangstext, den Ausgangstext entsprechend umschreiben und wieder mit `antwort_anzeigen` zeigen. Kontakte nicht neu holen, wenn sie schon da sind.

## Entwurf speichern

Kommt „Lege diese Mail als Entwurf in meinem Postfach an. Nicht senden.“: Ist ein Mail-Connector verbunden (zum Beispiel Microsoft 365 oder Gmail), dort einen **Entwurf** mit genau diesen Angaben anlegen und in einem Satz bestätigen, wo er liegt. Nie senden. Ist kein Mail-Connector verbunden, in einem Satz sagen, dass der Berater ihn in Claude verbinden oder den Knopf „In Mail öffnen“ nutzen kann.

## Regeln

- Fehlen die Tools des Baufi Copilot ganz (Connector nicht verbunden oder nicht angemeldet), sag das in einem Satz: Der Berater soll den Connector Baufi Copilot in Claude verbinden bzw. neu anmelden. Nichts erfinden und nicht aus dem Gedächtnis antworten.
- Nichts senden, nichts in Europace ändern. `antwort_anzeigen` ist nur Anzeige.
- Telefonnummern und Mail-Adressen nur aus `get_case_contacts`. Keine Nummer raten oder umformen.
- `TEST_MODUS` nur, wenn der Berater ausdrücklich Testdaten verlangt.
- Kommt ein Fehlertext zurück, nicht erneut aufrufen. Sag in einem Satz, was der Berater tun kann (siehe Skill zugang-und-konten).
