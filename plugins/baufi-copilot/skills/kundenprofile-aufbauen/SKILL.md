---
name: kundenprofile-aufbauen
description: >
  Kundenprofile im Baufi Copilot aufbauen und aktuell halten: Vorgänge derselben Person (bei Paaren der
  Hauptperson) zu einem Kunden zusammenführen, das Profil speichern, die Kredite übernehmen, Mails und
  Gesprächsaufnahmen zum Kunden zusammenfassen und eine Kurzfassung schreiben. Greift bei Formulierungen wie
  „Bau mir 10 Kundenprofile auf“, „Bau mir Kundenprofile auf“, „Leg ein Kundenprofil für
  max@example.de an“, „Profil für Vorgang AB1234“, „Erstell ein Profil für Familie Müller“,
  „Zeig mir das Kundenprofil von …“, „Übernimm die Kredite für …“, „Welche Kredite hat …?“,
  „Aktualisiere Kunde …“, „Aktualisiere das Profil von …“, „Durchsuche Mails zu …“,
  „Was gab es zuletzt mit Familie Müller?“, „Kurzfassung zu … vor dem Call“. Nicht für
  den Verlauf eines Vorgangs (dafür vorgang-verlauf) und nicht für den Tagesüberblick
  (dafür alles-erledigen).
---

# Kundenprofile aufbauen

Aufgabe: Vorgänge, die zur selben Person gehören, einem Kundenprofil zuordnen, ihre Kredite am Kunden zusammenführen, Mails und Gespräche mit dem Kunden zusammenfassen und daraus eine Kurzfassung schreiben. Ein Kunde gehört zu einem Team; alle Mitglieder des Teams sehen ihn, auch seine Interaktionen. Gespeichert wird nur im Baufi Copilot, nie in Europace; Mails und Aufnahmen werden nur gelesen.

## Ablauf

1. Team klären. Die Teams stehen in `get_profile`. Bei genau einem Team gilt es ohne Nachfrage. Bei mehreren Teams einmal fragen, für welches Team die Profile sind, bevor du etwas speicherst. Bei keinem Team: sagen, dass ein Admin den Berater einem Team zuordnen muss, und aufhören.
2. Ausgangspunkt finden. Es gibt genau zwei Wege:
   - **Durchgang: „Bau mir N Kundenprofile auf“** (ohne Zahl: 10, höchstens 50). `list_unprocessed_cases` einmal aufrufen (`anzahl` N, `team` wie in Schritt 1, `datenkontext` `ECHT_GESCHAEFT`). Genau diese Vorgänge der Reihe nach abarbeiten (Schritte 3 bis 9), neueste zuerst. Einen Vorgang der Liste überspringen, wenn er in diesem Durchgang schon als Treffer eines früheren Vorgangs zugeordnet wurde. Danach aufhören und berichten; kein weiterer Aufruf, kein Blättern. Will der Berater mehr, sagt er es noch einmal.
   - **Kunde aktualisieren: „Aktualisiere Kunde X“ / „Durchsuche Mails zu X“.** Den Kunden mit `get_customer` laden (`kunde_id`, `vorgang` oder über `find_cases_by_person` und den verknüpften Kunden). Dann nur Schritt 9 (Quellen durchsuchen und Kurzfassung) für diesen Kunden; Vorgänge und Kredite nicht neu aufbauen. Gibt es den Kunden noch nicht, wie unten ein Profil anlegen.
   - **Ein bestimmter Kunde: „Leg ein Kundenprofil für max@example.de an“ / „Profil für Vorgang AB1234“.** Mit Vorgangsnummer: dieser Vorgang ist der Ausgangsvorgang. Mit E-Mail oder Name (gern mit Geburtsdatum): `find_cases_by_person` mit `suche` aufrufen. Der neueste gefundene Vorgang ist der Ausgangsvorgang; die anderen gefundenen Vorgänge kommen in Schritt 3 als Treffer wieder (sonst in Schritt 5 gleich mit bewerten). Passen die Treffer zu verschiedenen Personen (zum Beispiel zwei verschiedene Julia Becker), einmal nachfragen. Nichts gefunden: das sagen und aufhören.
3. Für den Ausgangsvorgang `find_matching_cases` aufrufen (`vorgang`, gleiches `team`). Das Ergebnis enthält beide Antragsteller des Vorgangs (anchor = Antragsteller 1, secondary = Antragsteller 2) mit allen Daten, die Anträge des Vorgangs (Anzahl, davon vom Kunden bzw. von der Bank unterschrieben, und je Antrag Antragsteller 1 und 2 des Antrags mit Name und Geburtsdatum sowie ob Antragsteller 1 der anchor oder der secondary des Vorgangs ist) und die passenden Vorgänge mit Trefferfeldern, Richtung (zum Beispiel „secondary ↔ anchor“) und ihren Anträgen in derselben Form.
4. Entscheiden, wer der Kunde ist. Grundsatz: **ein Paar ist ein Kunde.** Die meisten Vorgänge haben zwei Antragsteller, meist Partner. Manchmal ist die Reihenfolge in einem Vorgang vertauscht (es wurde ausprobiert, ob die Finanzierung so besser geht). Trotzdem gibt es immer eine Hauptperson, und nur sie bekommt das Profil.
   - Hauptperson bestimmen, solange der Kunde noch nicht existiert. Betrachtet werden der Ausgangsvorgang und alle Treffer, in denen eine der beiden Personen vorkommt:
     a. **Anträge zuerst.** Hauptperson ist, wer in den Anträgen **Antragsteller 1** ist. Das steht pro Antrag direkt im Ergebnis („Antragsteller 1 … (= anchor/secondary des Vorgangs)“); die Reihenfolge im Antrag kann von der im Vorgang abweichen, maßgeblich ist der Antrag. Unterschriebene Anträge (vom Kunden, erst recht von der Bank) zählen mehr als nur gestellte, mehr Anträge mehr als wenige, neuere Vorgänge mehr als ältere. Steht bei einem Antrag „Antragsteller noch nicht im Cache“ (oder fehlt die Zuordnung), gilt für ihn ersatzweise: Anträge entstehen aus der Reihenfolge im Vorgang, der anchor des Vorgangs ist darum in der Regel Antragsteller 1.
     b. Gibt es keine Anträge oder ergeben sie kein klares Bild: wer in den meisten Vorgängen anchor ist.
     c. Sonst: der anchor des neuesten Vorgangs.
   - Gehört schon ein Vorgang des Paars zu einem Kunden (Schritt 6), ist dessen Person die Hauptperson; dann wird dieses Profil ergänzt.
   - **Zuordnen:** jeder passende Vorgang, in dem die Hauptperson Antragsteller 1 **oder** 2 ist, gehört zu ihrem Profil, egal wer sonst darin steht. `person` ist die Rolle der Hauptperson in diesem Vorgang (anchor oder secondary).
   - **Kein zweites Profil für den Partner.** Ein eigenes Profil für die zweite Person nur, wenn es klar kein Paar-Fall ist (zum Beispiel getrennte Haushalte, oder die zweite Person hat weitere Vorgänge ohne die Hauptperson) oder wenn der Berater es verlangt. Vorgänge, in denen nur der Partner vorkommt, nicht der Hauptperson zuordnen; sie bleiben offen und kommen später dran.
5. Zuordnung bewerten, pro Vorgang:
   - `sicherheit` `high`: Steuer-ID oder E-Mail gleich, oder Geburtsdatum mit Vor- und Nachname gleich.
   - `medium`: Geburtsdatum + Nachname gleich.
   - `low`: nur Geburtsdatum + Vorname (zum Beispiel nach Heirat). Erlaubt, aber als `low` markieren und in `begruendung` sagen, warum.
   - Bewertet wird der Treffer auf die Hauptperson. Passt ein Vorgang nur über den Partner, gehört er nicht dazu (siehe Schritt 4).
   - Den Vorschlag aus `find_matching_cases` als Hilfe nehmen, nicht blind übernehmen.
   - `person`: im Ausgangsvorgang die Rolle der Hauptperson; in einem Treffer die Person auf der rechten Seite des Pfeils, wenn die linke Seite die Hauptperson ist (zum Beispiel bei „anchor ↔ secondary“ mit Hauptperson anchor: `secondary`).
   - Den Berater nur fragen, wenn es relevant ist: widersprüchliche Daten, keine klare Hauptperson, nur `low`-Treffer bei sonst unklarem Bild oder wenn er es so wünscht. Sonst selbst entscheiden und am Ende zusammenfassen.
6. Vorgänge, die in diesem Team schon einem anderen Kunden gehören („verknüpft“), nicht erneut zuordnen. Gehört der Ausgangsvorgang schon zu einem Kunden, das bestehende Profil mit `kunde_id` ergänzen statt ein neues anzulegen.
7. `save_customer` einmal pro Kunde aufrufen:
   - Neuer Kunde: ohne `kunde_id`, mit `team` (bei mehreren Teams), `vorname`, `nachname`, `geburtsdatum`, `email`, `steuer_id` der Hauptperson, so wie `find_matching_cases` sie liefert.
   - Bestehender Kunde: mit `kunde_id`; nur Felder mitgeben, die sich ändern.
   - `vorgaenge`: der Ausgangsvorgang und die zugeordneten Treffer, jeweils mit `vorgang`, `person`, `sicherheit` und kurzer `begruendung` (bei vertauschter Reihenfolge zum Beispiel „Hauptperson hier Antragsteller 2“).
   - `kontaktsperre` und `notizen` nur, wenn der Berater es sagt.
8. **Kredite übernehmen**, direkt nach dem Zuordnen, einmal pro Kunde. Gemeint sind **alle Kredite** des Kunden: Immobilienkredite und weitere Verbindlichkeiten, auch bereits getilgte und abgelaufene. Nur Kredite und Verbindlichkeiten, kein Vermögen.
   - `get_case_loans` mit `kunde_id` aufrufen. Es liefert pro zugeordnetem Vorgang die Kredite aus dem Cache mit `quelle_system` `europace`, `quelle_art` und Rang: `signed_antrag` (Rang 1, Antrag vom Kunden oder von der Bank unterschrieben), `antrag` (Rang 3), `vorgang` (Rang 4, Finanzierungswunsch, meist ohne Bank und Zins), `existing_property` (Rang 5, Bestandsdarlehen auf dem Finanzierungsobjekt oder einer anderen Immobilie) und `household_liability` (Rang 6, Verbindlichkeiten des Haushalts: Ratenkredit, privates Darlehen, sonstige Verbindlichkeit wie Leasing, Dispo oder Kreditkarte, Obligo). Rang 2 haben Kredite, die der Berater genannt hat (in `get_customer` „vom Berater“), Rang 7 Kredite aus Mails und Gesprächen.
   - Jeder Kredit hat eine `kategorie`: `real_estate` (Immobilienkredit) oder `consumer` (weitere Verbindlichkeit). Beim Speichern die `kategorie` aus `get_case_loans` mitgeben.
   - **Vertrauensregel für neue Finanzierungen, pro Vorgang:** Gibt es einen unterschriebenen Antrag, gelten nur seine Darlehen. Sonst die Darlehen eines Antrags (bei mehreren Anträgen der aussichtsreichste, zum Beispiel von der Bank angenommen oder der neueste; die anderen nicht übernehmen, nur in `notiz` erwähnen). Erst wenn es keinen Antrag gibt, den Finanzierungswunsch aus dem Vorgang. Angaben des Beraters („vom Berater“) stehen direkt nach dem unterschriebenen Antrag: Sie gehen einem nicht unterschriebenen Antrag und dem Vorgang vor.
   - **Bestandsdarlehen und Verbindlichkeiten** (`existing_property`, `household_liability`) alle übernehmen, aus allen zugeordneten Vorgängen, auch alten. Steht bei einem davon „aus Antrag …“, stammt er aus der Kopie in diesem Antrag und fehlt inzwischen im Vorgang (oft getilgt oder abgelöst); trotzdem übernehmen, mit `antrag`. `abloesen` true heißt: wird mit der neuen Finanzierung abgelöst. Ist die Ablösung in einem unterschriebenen Antrag finanziert, den alten Kredit trotzdem behalten und in `notiz` sagen, durch welchen Kredit er abgelöst wird.
   - **Zustand:** `get_case_loans` zeigt `zustand` (geplant, laufend, getilgt, abgelaufen). Er wird beim Lesen aus Laufzeitende, `getilgt_am` und Restschuld abgeleitet und **nicht gespeichert**. Getilgte und abgelaufene Kredite gehören ins Bild und werden mitgespeichert. `laufzeit_ende` und `restschuld` immer mitgeben; `getilgt_am` nur, wenn ein Tilgungsdatum wirklich bekannt ist (zum Beispiel vom Berater), nie raten.
   - **Dubletten:** Derselbe Kredit taucht oft in mehreren Vorgängen auf (zum Beispiel als Darlehen eines unterschriebenen Antrags und später als Bestandsdarlehen einer Anschlussfinanzierung, oder als Ratenkredit in mehreren Vorgängen). Gleiche Bank bzw. gleicher Gläubiger und ähnlicher Betrag oder gleiches Zinsbindungs- bzw. Laufzeitende = derselbe Kredit. Nur einmal speichern: die Vertragsdaten aus der vertrauenswürdigeren Quelle, die aktuelle `restschuld` aus dem neuesten Vorgang. Was zusammengeführt wurde, in `notiz` festhalten.
   - **Widersprüche** (zum Beispiel anderer Zins oder anderes Zinsbindungsende für denselben Kredit) nicht auflösen, sondern den Wert der höheren Quelle nehmen und den anderen in `notiz` nennen; dann `sicherheit` `medium`.
   - `sicherheit`: `high` bei unterschriebenem Antrag, vollständigem Bestandsdarlehen oder Verbindlichkeit mit Gläubiger und Restschuld, `medium` bei nicht unterschriebenem Antrag, Widerspruch oder Verbindlichkeit ohne Gläubiger, `low` bei reinem Finanzierungswunsch.
   - `save_customer_loans` einmal pro Kunde mit `kunde_id` und allen Krediten in `kredite`: Felder wie in `get_case_loans` (`quelle_system` `europace`, `quelle_art`, `kategorie`, `vorgang`, `antrag` bei Anträgen und bei Krediten aus der Kopie im Antrag, `bank`, `produkt`, `betrag`, `sollzins`, `zinsbindung_bis`, `laufzeit_ende`, `restschuld`, `abloesen` …), dazu `sicherheit` und `notiz`. Standard ist `ersetzen` true: die Liste ersetzt die bisherigen Europace-Kredite. Bestehende Kredite aus `get_customer` mit ihrer `kredit_id` mitgeben, damit sie erhalten bleiben. Eine leere `kredite`-Liste ändert nichts; alle Europace-Kredite entfernen nur mit leerer Liste und `alle_entfernen` true, und nur wenn der Berater das will.
   - Kredite aus anderen Quellen (in `get_customer` „aus Mail/Gespräch“ oder „vom Berater“) bleiben beim Ersetzen der Europace-Kredite stehen. Nicht anfassen und nicht als Europace-Kredit doppelt speichern; ist es derselbe Kredit, das in `notiz` sagen. Kredite aus Mails und Gesprächen kommen in Schritt 9 dazu.
   - Steht „Kredite noch nicht im Cache“ bei einem Vorgang, den Vorgang auslassen und am Ende sagen, dass ein Admin „Vollständiger Aufbau“ starten muss.
9. **Quellen durchsuchen**, direkt nach den Krediten, einmal pro Kunde. Läuft selbstständig und **ohne Rückfragen** an den Berater.
   - **Quellen:** die Mails des Beraters (sein Microsoft-365-/Outlook-Connector) und Gesprächsaufnahmen bzw. Transkripte (Teams; später weitere Aufnahme-Tools). Keine Dokumente und Anhänge. Ist kein Mail- oder Transkript-Connector verbunden, diesen Schritt überspringen und am Ende sagen, welcher Connector fehlt. Mails und Aufnahmen nur lesen: nichts senden, nichts verschieben, nichts markieren.
   - **Suchen** nach allen bekannten E-Mail-Adressen und Namen der Hauptperson und des Partners (aus `get_customer` und den Vorgängen). Zeitraum: alles, aber höchstens die neuesten 50 Verläufe pro Kunde.
   - **Inkrementell:** Steht in `get_customer` „Quellen geprüft“ mit Datum (`quellen_geprueft_am`), nur Elemente lesen, die **danach in der Quelle angekommen** sind (Mail empfangen, Transkript erstellt), nicht nach dem Datum des Gesprächs. „noch nie“ = alles. Den Zeitpunkt des Suchbeginns merken.
   - **Pro Mailverlauf (Thread) ein Eintrag, pro Gespräch ein Eintrag.** `quelle_ref` ist bei Mails die Internet-Message-ID der ersten Mail des Verlaufs, bei Aufnahmen die Kennung oder URL des Transkripts. Kommen neue Antworten in einem bekannten Verlauf, denselben `quelle_ref` wieder speichern: der Eintrag wird aktualisiert (Zusammenfassung neu, `letzte_am` später).
   - **Zuordnung bewerten:** `sicherheit` `high` bei gleicher E-Mail-Adresse oder eindeutigem Bezug (Vorgangsnummer, Objektadresse, voller Name mit passendem Inhalt), `medium` bei plausiblem, aber nicht eindeutigem Bezug (nur Name, gleichnamige Personen möglich). Unsicher (`low`): **still überspringen**, nicht speichern und nicht nachfragen.
   - **Nur Zusammenfassungen, nie Rohtext.** `kurz` ein Satz (höchstens 280 Zeichen), `detail` die wichtigen Fakten (Anliegen, Zahlen, Termine, Zusagen, offene Punkte). Sensible Inhalte (Gesundheit, Familienkonflikte und Ähnliches) im Zweifel weglassen; finanzrelevante Lebensereignisse behalten (zum Beispiel anstehende Scheidung, Jobwechsel, Kind, Erbschaft), sachlich und knapp.
   - `save_customer_interactions` mit `kunde_id` und allen gefundenen Interaktionen (`interaktionen`, höchstens 50 pro Aufruf): `art` (`message` für Mailverläufe und Chats, `conversation` für Telefonate, Videocalls, Termine), `kanal` (zum Beispiel `email`, `video_call`), `quelle_konto` (Postfach), `quelle_ref`, `quelle_abgelegt_am` (wann das neueste Element in der Quelle ankam), `erste_am`, `letzte_am`, `richtung`, `beteiligte`, `betreff`, `vorgang` (nur wenn eindeutig und dem Kunden zugeordnet), `kurz`, `detail`, `sicherheit`. Die Antwort liefert pro `quelle_ref` die `interaktion_id`.
   - **Kredite aus Mails und Gesprächen** (aufgenommen oder bestehend, nicht alle laufen über Europace): mit `save_customer_loans`, `quelle_system` `interaction`, `interaktion_id` der Mail bzw. des Gesprächs, `kategorie` und den genannten Werten. Pro Mail bzw. Gespräch alle Kredite dieser Interaktion in einem Aufruf übergeben (bekannte mit `kredit_id`); `ersetzen` (Standard true) ersetzt dann nur die Kredite derselben Interaktion, Kredite aus anderen Mails und Gesprächen bleiben. Nur ergänzen geht mit `ersetzen` false. Nur Werte, die in der Quelle stehen; nie raten. Ist es derselbe Kredit wie ein Europace-Kredit, gilt Europace: keinen zweiten Kredit anlegen, sondern nur fehlende Angaben am Europace-Kredit ergänzen (zum Beispiel `getilgt_am`, wenn eine Mail die Tilgung bestätigt): den Kredit aus `get_customer` mit seiner `kredit_id` und allen Feldern übernehmen, nur das fehlende Feld setzen, in `notiz` die Quelle nennen, `ersetzen` false. Ein bekannter Kredit aus einer früheren Mail wird mit seiner `kredit_id` aktualisiert.
   - **Danach die Notizen neu schreiben** mit `update_customer_summary`:
     - `ki_notiz`: Arbeitsnotiz für dich, vollständig neu (nicht anhängen): die wichtigen Fakten mit Quelle und Datum (Vorgang, Kredit, Mail vom …, Gespräch vom …), offene Punkte, nächste Schritte.
     - `kurzfassung`: für Menschen, zum Beispiel vor einem Videocall: wer der Kunde ist (mit Partner), Stand der Finanzierung, Kredite (Bank, Betrag, Zinsbindung bis), letzte Kontakte und offene Punkte. Wenige kurze Absätze, keine Steuer-ID.
     - `quellen_geprueft_am`: der Zeitpunkt, zu dem die Suche begonnen hat (ISO). Nur setzen, wenn die Suche vollständig lief.
   - Ohne neue Funde trotzdem `quellen_geprueft_am` setzen; `ki_notiz` und `kurzfassung` nur neu schreiben, wenn sich etwas geändert hat oder sie fehlen.
10. Mit `get_customer` lässt sich ein Profil anzeigen (`kunde_id` oder `vorgang`), mit Kurzfassung, den übernommenen Krediten und den neuesten Interaktionen. Alle Interaktionen liefert `list_customer_interactions`, eine vollständig `get_customer_interaction`.

## Antwort

- Pro gespeichertem Kunden eine Zeile: Name der Hauptperson (mit Partner, falls vorhanden), Team, Anzahl Vorgänge, davon `low`, und woran die Hauptperson erkannt wurde (Anträge, Mehrheit der Vorgänge oder neuester Vorgang); dazu die Anzahl übernommener Kredite (Immobilienkredite und weitere Verbindlichkeiten, davon getilgt oder abgelaufen) und, falls vorhanden, Dubletten oder Widersprüche in einem Halbsatz; dazu die Anzahl neuer und aktualisierter Interaktionen (Mails, Gespräche).
- Nach „Aktualisiere Kunde X“: die neuen Interaktionen in je einer Zeile (Datum, Kanal, Betreff, Kurzfassung), dann die Kurzfassung.
- Am Ende: was offen ist (übersprungene Vorgänge, Rückfragen). Nach einem Durchgang zusätzlich, wie viele Vorgänge noch ohne Kundenprofil sind (Gesamtzahl aus `list_unprocessed_cases` minus die jetzt zugeordneten), und dass „Bau mir N Kundenprofile auf“ den nächsten Durchgang startet.
- Keine Steuer-ID im Chat wiederholen, außer der Berater fragt danach.

## Regeln

- Nichts in Europace ändern, nichts senden. `save_customer`, `save_customer_loans`, `save_customer_interactions` und `update_customer_summary` schreiben nur in den Baufi Copilot. Mails und Aufnahmen nur lesen.
- Nie Rohtext aus Mails oder Transkripten speichern, nur Zusammenfassungen. Unsichere Zuordnungen nicht speichern.
- Nur Daten aus den Tools. Nichts erfinden, keine Felder raten.
- `TEST_MODUS` nur, wenn der Berater ausdrücklich Testdaten verlangt.
- Hat ein Kunde eine Kontaktsperre, das deutlich sagen und keinen Kontakt vorschlagen.
- Kommt ein Fehlertext zurück, nicht von selbst wiederholen. Sag in einem Satz, was zu tun ist:
  - „Bereits mit einem anderen Kunden im Team verknüpft …“ → diesen Vorgang weglassen oder den bestehenden Kunden mit `kunde_id` ergänzen. Verschieben geht nicht. Es wurde nichts gespeichert.
  - „Nicht in deinen Europace-Konten …“ → diesen Vorgang weglassen. Es wurde nichts gespeichert.
  - „Nicht mit diesem Kunden verknüpft …“ → den Vorgang erst mit `save_customer` zuordnen oder den Kredit weglassen.
  - „Antrag laut Cache weder vom Kunden noch von der Bank unterschrieben …“ → `quelle_art` `antrag` statt `signed_antrag` nehmen.
  - „kredit_id gehört nicht zu diesem Kunden …“ → die `kredit_id` aus `get_customer` dieses Kunden nehmen oder weglassen.
  - „interaktion_id gehört nicht zu diesem Kunden …“ → die `interaktion_id` aus `save_customer_interactions` dieses Kunden nehmen.
  - „sicherheit low wird nicht gespeichert …“ → diese Interaktion weglassen und den Aufruf ohne sie neu stellen (es wurde nichts gespeichert).
  - „Vorgang nicht mit diesem Kunden verknüpft …“ (bei Interaktionen) → `vorgang` weglassen.
  - „Du bist in mehreren Teams. Bitte team angeben …“ → nach dem Team fragen.
  - „Du bist in keinem Team …“ → ein Admin muss den Berater einem Team zuordnen.
  - „Zu viele Abfragen. Bitte eine Minute warten.“ → eine Minute warten, nicht selbst wiederholen.
  - „Scope cases:read fehlt.“ → die Verbindung zum Baufi Copilot neu anmelden.
