---
name: neue-anfrage-bearbeiten
description: >
  Neue Anfrage bearbeiten, bis zum Erstgespräch: Polli fasst die Anfrage zusammen, der Berater
  wählt den Einstieg (Termin zuerst oder Selbstauskunft zuerst), Polli entwirft die Mail mit
  Calendly-Link und/oder Einladung ins Kundenportal und erinnert an die vorvertragliche Information, hält den Kontakt an der Chance fest und setzt
  die Wiedervorlage; nachfassen, parken oder nicht weiter verfolgen. Greift, wenn der Berater die
  Aufgabe „Neue Anfrage bearbeiten“ öffnet, und bei „Bearbeite die neue Anfrage von …“, „Was ist
  mit der Anfrage von Familie Müller?“, „Schick Meiers einen Termin“, „Hat Familie Becker schon
  gebucht?“, „Fass bei Herrn Wagner nach“. Nicht für das Einsortieren im Hintergrund (dafür
  eingang-einsortieren), nicht für die Zeit nach dem Erstgespräch (dafür erstgespraech-nachbereiten)
  und nicht für Prolongationen (dafür prolongation).
metadata:
  trigger: manual
  tools: get_customer, get_opportunity, get_profile, list_tasks, save_customer_interactions, save_opportunity, save_task
  skills: antwort-entwerfen, erstgespraech-nachbereiten
---

# Neue Anfrage bearbeiten

Aufgabe: aus einer neuen Anfrage ein Erstgespräch machen. Der Skill beginnt, wenn der Berater die Aufgabe „Neue Anfrage bearbeiten“ öffnet (angelegt von eingang-einsortieren), und endet, sobald der Termin gebucht ist oder das Gespräch stattgefunden hat. Danach geht es mit erstgespraech-nachbereiten weiter.

Der Ablauf unten ist der Standardweg, kein Zwang: Will der Berater etwas anders, folge ihm. Fest sind nur die Regeln am Ende.

## Ablauf

1. **Laden.** Die Chance mit `get_opportunity` (`chance_id` aus der Aufgabe, sonst über `get_customer` und die offene Chance „Neue Finanzierung“), das Profil mit `get_customer` und einmal `get_profile` (Terminlinks in `konfiguration`, Einladungslinks ins Kundenportal in `einladungslinks`). Kontaktsperre: sagen und nichts entwerfen.
2. **Zusammenfassen**, höchstens sechs Zeilen: wer, was (Vorhaben, Betrag, wenn bekannt), über wen (Tippgeber, Bauträger oder Verkäufer als Partner), was schon vorliegt (Unterlagen, Selbstauskunft laut Block „Selbstauskunft“ in `get_opportunity`, Vorgang). Quellen: Profil, KI-Notiz der Chance, die Mail der Anfrage über den Mail-Connector.
3. **Einstieg vorschlagen und fragen.** Standard ist **Termin zuerst**. Die Wege, einer oder mehrere:
   - **Termin zuerst:** Mail mit dem Terminlink.
   - **Selbstauskunft zuerst:** Mail mit dem Einladungslink ins Kundenportal, der Terminlink auf Wunsch dazu. Gibt es mehrere Einladungslinks, den des Teams der Chance.
   - **Termin steht schon** (Kunde oder Partner hat angerufen): trotzdem vor dem Termin eine kurze Mail mit der vorvertraglichen Information (Schritt 4), dann weiter mit Schritt 7.
   - **Nicht weiter verfolgen:** Schritt 8.
4. **Mail entwerfen** wie in antwort-entwerfen (Entwurfskarte, sonst Outlook-Entwurf). Empfänger aus dem Profil. Den Bauträger oder Verkäufer nur in Cc, wenn der Berater es will.
   - **Terminlink:** `booking_link` mit Zweck `first_meeting` aus `konfiguration`. An den Link hängen: `name` und `email` des Kunden (vorausgefüllt) und `utm_source=polli&utm_content=<chance_id>` (mit `?` beginnen, mit `&` anhängen, wenn der Link schon ein `?` hat; Werte URL-kodieren). Der Kunde sieht davon nur seinen Namen und seine Mail. So lässt sich die Buchung später eindeutig der Chance zuordnen. Fehlt der Terminlink: [Terminlink einfügen] und nach dem Entwurf einmal anbieten, ihn zu speichern.
   - **Einladungslink:** die `url` aus `einladungslinks`. Fehlt sie: [Einladungslink einfügen] und sagen, dass der Berater ihn im Baufi Copilot unter Einstellungen › Einladungslinks anlegt.
   - **Vorvertragliche Information (VVI):** gehört in diese erste Mail, bei jedem Einstieg, weil schon das Erstgespräch Beratung ist. Polli hängt sie nicht an. In den Entwurf kommt ein Satz für den Kunden („Anbei finden Sie unsere vorvertraglichen Informationen; wir gehen sie im Gespräch kurz durch.“) und die Zeile [VVI anhängen]. Nach dem Entwurf den Berater in einer Zeile erinnern, die VVI selbst anzuhängen. Die Entwurfskarte kann keine Anhänge: Will der Berater anhängen, den Entwurf als Outlook-Entwurf anlegen.
5. **Festhalten, sobald die Mail gesendet ist** (in den gesendeten Nachrichten oder der Berater bestätigt es):
   - Die Mail mit `save_customer_interactions` als Interaktion (`kanal` `email`, `kurz` mit den verschickten Links).
   - Die Chance mit `save_opportunity`: `status` `contacted`, `datum` = Sendedatum, `notiz` mit den Links („Terminlink“, „Einladung Kundenportal“) und ob die VVI dabei war („VVI gesendet am …“, nur wenn die gesendete Mail einen Anhang hat oder der Berater es bestätigt; sonst „VVI fehlt“).
   - Die Aufgabe „Neue Anfrage bearbeiten“ mit `save_task` erledigen (`status` `done`, `ergebnis` in einem Satz).
6. **Wiedervorlage** mit `save_task` an der Chance: `typ` `follow_up`, Titel „Termin gebucht?“ bzw. „Selbstauskunft übergeben?“. Das Datum wählt der Berater; ohne Angabe vorschlagen: in einer Woche. Vor einer neuen Wiedervorlage mit `list_tasks` prüfen, ob schon eine offen ist.
   - **Ist die Wiedervorlage fällig:** zuerst nachsehen, ob gebucht ist. Mit Calendly-Connector die gebuchten Termine nach der `chance_id` im Tracking durchsuchen, sonst im Kalender nach dem Namen. Gebucht: Wiedervorlage erledigen, weiter mit Schritt 7. Selbstauskunft übergeben (steht in „Neu im Kundenportal“ oder im Block „Selbstauskunft“ von `get_opportunity`): weiter mit erstgespraech-nachbereiten, wenn der Berater kein Gespräch mehr braucht, sonst Termin anbieten.
   - **Keine Reaktion:** dem Berater vorschlagen: kurz nachfassen (Mail wie in Schritt 4, zwei, drei Sätze, mit Terminlink), **parken** bis zu einem Datum, das er nennt („melde dich gern im neuen Jahr“), oder nicht weiter verfolgen. Jedes Mal die Wiedervorlage neu setzen.
7. **Termin gebucht oder Gespräch angesetzt:** `save_opportunity` mit `status` `in_talks`. Nach dem Gespräch geht es mit erstgespraech-nachbereiten weiter.
8. **Nicht weiter verfolgen:** fragen, ob eine Absage an den Kunden und/oder den Tippgeber gehen soll (Entwurf wie in antwort-entwerfen). Dann `save_opportunity` mit `status` `not_interested` und `grund_notiz`, offene Aufgaben der Chance mit `save_task` abbrechen (`status` `cancelled`).

## Antwort

Kurz und mit genau einer Frage am Ende: Zusammenfassung, Vorschlag für den Einstieg, dann der Entwurf. Nach dem Festhalten in einer Zeile sagen, was gespeichert ist (Status, Wiedervorlage mit Datum).

## Regeln

- Nichts senden. Gesendet wird nur nach Klick des Beraters auf Senden oder seinem ausdrücklichen Okay.
- Kontaktsperre: nicht kontaktieren.
- Jede Kontaktaufnahme an der Chance festhalten (Status mit Datum, Interaktion), jede Wiedervorlage als Aufgabe.
- `contacted` erst, wenn die Mail gesendet ist.
- Keine Mail vor dem Erstgespräch ohne Erinnerung an die VVI. Polli verschickt und erzeugt sie nicht; der Berater hängt sie an.
- Keinen Vorgang in Europace anlegen und nichts in Europace ändern; ein Vorgang entsteht erst mit den Unterlagen (erstgespraech-nachbereiten).
- Dem Tippgeber erst nach dem Erstgespräch danken (erstgespraech-nachbereiten), nicht hier.
- Schreibst du, was der Berater gesagt hat, `von_berater` true.
- Nur wiedergeben, was die Tools liefern. Einen Fehlertext nicht von selbst wiederholen.
