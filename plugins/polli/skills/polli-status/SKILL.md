---
name: polli-status
description: >
  Polli-Status: Profil, Europace-Konten, Konfiguration für Polli, Server-Version und die
  Erklärung, warum keine Ereignisse ankommen. Greift bei Formulierungen wie „Polli-Status“,
  „Status“, „Zeig meinen Status“, „Welche Europace-Konten habe ich?“, „Bin ich angemeldet?“,
  „Warum sehe ich keine Ereignisse?“, „Warum funktioniert Alles erledigen nicht?“,
  „Welches Konto ist hinterlegt?“, „Welche Postfächer schaust du an?“, „Mein Calendly-Link für
  Erstgespräche ist …“, „Meine Projekt-ID ist …“, „Ich nehme Gespräche mit Plaud auf“, „Ich nutze
  keine Aufnahmen“. Nicht für den Inhalt der Ereignisse
  (dafür alles-erledigen oder vorgang-verlauf).
metadata:
  trigger: manual
  tools: get_profile, list_recent_events, save_setting
  skills: alles-erledigen, polli-einrichten
---

# Polli-Status

Aufgabe: zeigen, mit welchem Konto Claude spricht, was für Polli eingerichtet ist, und erklären, warum ein Ereignis-Tool nichts liefern kann.

## Ablauf

1. Rufe `get_profile` einmal auf. Keine Parameter.
2. Für „Warum sehe ich keine Ereignisse?“ zusätzlich nicht selbst `list_recent_events` aufrufen, wenn der Berater nur die Ursache wissen will. Lies die Felder unten und ordne die Ursache zu. Nur wenn er danach die Ereignisse sehen will, gilt der Skill alles-erledigen.

Ursache anhand des Profiltexts, in dieser Reihenfolge. Kommt das Tool mit `isError` zurück, diesen Text wiedergeben und nicht erneut aufrufen:

- „Kein Baufi-Copilot-Konto für dieses Login.“ → kein Konto für dieses Login.
- „Konto ist nicht freigegeben.“ → Freigabe in der App fehlt.
- „Rechtliche Zustimmung ist unvollständig.“ → in der Baufi-Copilot-App zustimmen. Fehlende Dokumente aus dem Text nennen.
- `status` ist nicht aktiv, oder die rechtliche Zustimmung ist unvollständig → Zugang in der App ist nicht fertig. Claude kann das nicht nachholen.
- `Rollen` enthält nicht `LOAN_BROKER` → Ereignisse gibt es nur für Finanzierungsmakler. Das Profil selbst bleibt sichtbar.
- `Europace-Konten: keine` → kein Europace-Konto hinterlegt. Nenne keine erfundenen Konten.
- Sonst die Konten aus den Zeilen „Schlüssel“ aufzählen. Nur Bezeichnung und Schlüssel.

## Antwort

`get_profile` zeigt die Ansicht „Polli-Status“: Name, E-Mail, Status, Europace-Konten, Konfiguration (was eingetragen ist und was fehlt) und die Server-Version. Sie ist die einzige Oberfläche von Polli; zeigt Claude sie nicht an (zum Beispiel in Projekten), ist der Text die ganze Antwort. Danach dieselben Angaben kurz als Text, die Liste nicht ausschmücken.

- Zuerst der Name und die E-Mail, dann der Status, dann die Kontenliste, dann die Konfiguration in einer kurzen Liste ohne `einstellung_id` (und was fehlt), dann die Zeile `Server-Version` unverändert.
- Kurz: höchstens ein kurzer Absatz plus eine Liste. Kein Rollen-Vortrag, wenn der Berater nur die Konten wollte.
- Fehlt die Zeile `Abrechnungskonto`, den Abrechnungskonten-Namen weglassen.
- Die Zeile `Server-Version` immer nennen, auch wenn der Berater nicht danach fragt.

## Konfiguration

`get_profile` zeigt auch die Konfiguration für Polli (`konfiguration`) und was noch fehlt (`fehlend`): Claude-Projekt (`claude_project`), Postfächer (`mailbox`), Ablageorte (`file_location`) und Terminlinks (`booking_link`) und Gesprächsmitschriften und Sprachnotizen (`conversation_record`, mit `zugriff`), jeweils mit Zweck, `einstellung_id` und Änderungsdatum. Dazu die Postfächer im Baufi Copilot: die im Baufi Copilot verbundenen Postfächer, die Polli über den Baufi Copilot liest, wenn sie in der Konfiguration den Anbieter `copilot` haben.

- „Was hast du eingetragen?“: die Einträge aus `get_profile` kurz auflisten, ohne `einstellung_id`.
- Nennt der Berater einen neuen Wert („Mein Calendly-Link für Erstgespräche ist …“, „Durchsuch auch info@…“): einmal mit Art, Wert und Zweck bestätigen lassen, dann `save_setting` mit `aktion` `add`. Ändern mit `aktion` `update`, entfernen mit `aktion` `remove`, jeweils mit `einstellung_id` aus `get_profile`.
- **Claude-Projekt:** Fehlt es (`fehlend`), schau in deinen eigenen Kontext: Läuft dieser Chat in einem Projekt und steht dessen ID dort (zum Beispiel `chan_…` oder eine UUID), sag dem Berater einmal, dass du das Projekt hinterlegen kannst, und speichere die ID nach seinem Okay mit `save_setting` (`aktion` `add`, `art` `claude_project`). Dann kann der Baufi Copilot direkt hierher verlinken. Steht keine ID im Kontext (zum Beispiel ein Chat außerhalb eines Projekts), nicht raten und nicht danach fragen; der Berater kann den Link seines Polli-Projekts nennen oder unter Einstellungen › Polli eintragen.
- Sagt der Berater etwas zu einem Eintrag („das Postfach nur für Neukunden“), das als `notiz` am Eintrag speichern (`aktion` `update`).
- **Gesprächsmitschriften und Sprachnotizen:** Sagt der Berater, womit er aufnimmt oder diktiert, frag nur, was für `zugriff` fehlt (Connector, Cloud-Ordner, lokaler Ordner, per Mail, Projektdateien oder manuell), und speichere mit `save_setting` (`art` `conversation_record`). Unbekanntes oder selbst gebautes Tool: `anbieter` `other`, in `notiz`, wie du an die Texte kommst. Nutzt er nichts: `zugriff` `none` mit seinem Grund in `notiz`; sind noch Quellen eingetragen, erst fragen, ob sie weg sollen, und sie entfernen. Eine neue Quelle ersetzt `none` von selbst.
- **Nachfragen nach `none`:** Sagt die Notiz „später“, „noch nicht“ oder Ähnliches und ist der Eintrag älter als sechs Wochen (Änderungsdatum), einmal nachfragen, ob sich etwas geändert hat. Bei Nein den Eintrag mit `aktion` `update` und derselben Notiz neu speichern, damit das Datum weiterläuft. Ohne solche Notiz nicht von selbst nachfragen.
- Keine Passwörter oder Zugangsdaten speichern; die Konfiguration sagt nur, was du anschauen sollst.
- Will der Berater alles einmal durchgehen („Polli, richte mich ein“) oder fehlt mehr als ein Punkt, biete den Skill polli-einrichten an. Er führt Schritt für Schritt durch Projektanweisung und Konfiguration.
- Das Claude-Projekt zeigt auch die zuletzt eingetragene Projektanweisung. Nicht ausschreiben, nur die Projektvorlage nennen.

## Regeln

- Fehlen die Tools des Baufi Copilot ganz (Connector nicht verbunden oder nicht angemeldet), sag das in einem Satz: Der Berater soll den Connector Baufi Copilot in Claude verbinden bzw. neu anmelden. Nichts erfinden und nicht aus dem Gedächtnis antworten.
- Nichts versenden, nichts in Europace anlegen oder ändern, keine E-Mail und keinen Antrag auslösen.
- `TEST_MODUS` nur, wenn der Berater ausdrücklich Testdaten oder den Testmodus verlangt. Sonst immer `ECHT_GESCHAEFT`. Konten aus dem Profil gelten für beide Datenkontexte. Erfinde keine Testdaten.
- Nichts erfinden. Nur den Text von `get_profile`: Name, E-Mail, Status, Rollen, rechtliche Zustimmung, Abrechnungskonto, Europace-Konten mit Schlüssel, und die Zeile Server-Version. Ist eine Angabe leer, sag dass sie fehlt.
- Kundennamen und Kontenbezeichnungen so lassen, wie der Server sie liefert.
- Kommt „Nicht angemeldet.“ oder ein Verbindungsfehler, nicht erneut aufrufen. Sag, dass der Berater die Verbindung zum Baufi Copilot in Claude neu anmelden muss.
- Kommt bei einem anderen Skill „Scope cases:read fehlt.“, „Zu viele Abfragen. Bitte eine Minute warten.“, „Konto nicht gefunden.“ oder „Dieses Tool steht nur Finanzierungsmaklern zur Verfügung.“, dieselbe Handlungsempfehlung geben und den Aufruf nicht wiederholen.
