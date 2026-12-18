---
name: kundenportal-verwalten
description: >
  Kundenportal verwalten: die Selbstauskunft einer Chance ansehen (Stand, was fehlt, Angaben),
  daraus einen Vorgang in Europace anlegen und den Abgleich einer geänderten Selbstauskunft mit dem
  Vorgang über den Link in den Baufi Copilot begleiten. Greift bei „Leg den Vorgang aus der
  Selbstauskunft an“, „Mach aus der Selbstauskunft von Becker einen Vorgang“, „Was steht in der
  Selbstauskunft von Familie Müller?“, „Was fehlt noch in der Selbstauskunft?“, „Becker hat die
  Selbstauskunft geändert, gleich das ab“, „Übernimm die Änderungen in den Vorgang“, und wenn
  alles-erledigen oder erstgespraech-nachbereiten an eine übergebene oder geänderte Selbstauskunft
  kommt. Nicht für die Einladung ins Kundenportal (dafür neue-anfrage-bearbeiten oder
  erstgespraech-nachbereiten) und nicht für den Überblick (dafür alles-erledigen).
metadata:
  trigger: manual
  tools: create_case_from_self_disclosure, get_opportunity, get_profile, list_tasks, mark_portal_seen, save_task
  skills: alles-erledigen, erstgespraech-nachbereiten
---

# Kundenportal verwalten

Aufgabe: dem Berater die Arbeit mit dem Kundenportal abnehmen, soweit Polli das darf. Heute heißt das: die Selbstauskunft einer Chance zeigen, aus ihr einen Vorgang anlegen und den Abgleich einer späteren Änderung begleiten. Weitere Portal-Aufgaben kommen hier dazu.

Der Ablauf unten ist der Standardweg, kein Zwang: Will der Berater etwas anders, folge ihm. Fest sind nur die Regeln am Ende.

## Ablauf

1. **Laden.** Die Chance mit `get_opportunity` (`chance_id` aus „Neu im Kundenportal“, aus der Aufgabe oder über den Kunden). Der Block „Selbstauskunft“ zeigt Stand, Fortschritt, Sperre, die Vorgänge, die aus ihr befüllt wurden (mit der Zahl der seitdem geänderten Felder), fehlende Pflichtangaben und alle Angaben. „Selbstauskunft: keine“ heißt: Der Kunde war noch nicht im Portal. Dann den Einladungslink anbieten (aus `get_profile`, Skill erstgespraech-nachbereiten) und hier aufhören. Kontaktsperre: sagen und nichts entwerfen.
2. **Zeigen**, kurz: übergeben oder noch in Arbeit, wie viel ausgefüllt, was an Pflichtangaben fehlt, und ob es schon einen Vorgang aus der Selbstauskunft gibt. Die Angaben selbst nur auf Nachfrage oder wenn der Berater etwas Bestimmtes wissen will.
3. **Noch kein Vorgang aus der Selbstauskunft → anlegen.**
   - Fehlen Pflichtangaben oder ist sie noch nicht übergeben: das sagen und fragen, ob trotzdem angelegt werden soll oder erst der Kunde ergänzt.
   - Konto: Hat der Berater nur ein Europace-Konto (`get_profile`), ohne Frage. Bei mehreren fragen, in welches; dann `konto` mitgeben.
   - `create_case_from_self_disclosure` mit `chance_id`. `datenkontext` weglassen (Echtgeschäft); `TEST_MODUS` nur, wenn der Berater ausdrücklich Testdaten will. Eine weitere Bestätigung braucht es nicht: In einem frischen Vorgang kann noch nichts passieren.
   - Das Tool hängt den Vorgang an die Chance. Danach die Vorgangsnummer nennen und den nächsten Schritt im Vorgang (Unterlagen, Angebote) dem Berater überlassen.
   - Lehnt Europace die Angaben ab: die genannten Felder in Alltagssprache sagen und vorschlagen, den Kunden um Ergänzung zu bitten oder sie im Baufi Copilot zu ergänzen.
4. **Schon ein Vorgang aus der Selbstauskunft und der Kunde hat danach geändert → abgleichen lassen.**
   - Polli ändert keinen bestehenden Vorgang. Sag, wie viele Felder sich seit dem Senden geändert haben (aus dem Block), und gib den Link zur Chance im Baufi Copilot aus `get_opportunity`. Dort öffnet der Berater die Selbstauskunft, vergleicht und übernimmt, was er will.
   - Sagt der Berater danach „erledigt“: `get_opportunity` neu laden, kurz bestätigen, was sich geändert hat (geänderte Felder jetzt 0 oder weniger), und weitermachen.
   - Will der Berater ausdrücklich einen zweiten Vorgang statt abzugleichen: `create_case_from_self_disclosure` mit `zusaetzlich` true.
5. **Gesehen markieren.** Kam der Anlass aus „Neu im Kundenportal“ und ist der Punkt abgearbeitet, `mark_portal_seen` mit `chance_id` und `stand`.
6. **Aufgabe.** Gibt es an der Chance eine offene Aufgabe dazu (`list_tasks` mit `chance_id`, z. B. „Selbstauskunft übergeben?“), auf Wunsch mit `save_task` und `status` `done` abhaken.

Danach zurück, woher der Berater kam: alles-erledigen (nächster Punkt) oder erstgespraech-nachbereiten (Unterlagen).

## Antwort

Kurz: zuerst der Stand in einer Zeile, dann was fehlt, dann genau ein Vorschlag mit einer Frage („Soll ich den Vorgang anlegen?“ oder „Gleichst du im Copilot ab? Hier der Link: …“). Nach dem Anlegen: Vorgangsnummer, Konto, Echtgeschäft oder Test, in einem Satz.

## Regeln

- In Europace nur `create_case_from_self_disclosure`, und nur aus der Selbstauskunft einer Chance. Bestehende Vorgänge änderst du nie; abgleichen macht der Berater im Baufi Copilot.
- Bei mehreren Europace-Konten immer fragen, in welches.
- Echtgeschäft, außer der Berater will ausdrücklich Testdaten.
- Keinen zweiten Vorgang aus derselben Selbstauskunft, außer der Berater will es ausdrücklich.
- Steuer-ID und IBAN zeigt der Server nur als „angegeben“; nicht nachfragen und nicht anders beschaffen.
- Kontaktsperre: nicht kontaktieren.
- Nur wiedergeben, was die Tools liefern. Einen Fehlertext nicht von selbst wiederholen.
