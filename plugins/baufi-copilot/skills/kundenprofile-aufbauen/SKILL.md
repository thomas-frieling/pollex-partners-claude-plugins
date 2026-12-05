---
name: kundenprofile-aufbauen
description: >
  Kundenprofile im Baufi Copilot aufbauen: Vorgänge derselben Person (bei Paaren der
  Hauptperson) zu einem Kunden zusammenführen, das Profil speichern und die Kredite übernehmen. Greift bei Formulierungen wie
  „Bau mir 10 Kundenprofile auf“, „Bau mir Kundenprofile auf“, „Leg ein Kundenprofil für
  max@example.de an“, „Profil für Vorgang AB1234“, „Erstell ein Profil für Familie Müller“,
  „Zeig mir das Kundenprofil von …“, „Übernimm die Kredite für …“, „Welche Kredite hat …?“. Nicht für
  den Verlauf eines Vorgangs (dafür vorgang-verlauf) und nicht für den Tagesüberblick
  (dafür alles-erledigen).
---

# Kundenprofile aufbauen

Aufgabe: Vorgänge, die zur selben Person gehören, einem Kundenprofil zuordnen und ihre Kredite am Kunden zusammenführen. Ein Kunde gehört zu einem Team; alle Mitglieder des Teams sehen ihn. Gespeichert wird nur im Baufi Copilot, nie in Europace.

## Ablauf

1. Team klären. Die Teams stehen in `get_profile`. Bei genau einem Team gilt es ohne Nachfrage. Bei mehreren Teams einmal fragen, für welches Team die Profile sind, bevor du etwas speicherst. Bei keinem Team: sagen, dass ein Admin den Berater einem Team zuordnen muss, und aufhören.
2. Ausgangspunkt finden. Es gibt genau zwei Wege:
   - **Durchgang: „Bau mir N Kundenprofile auf“** (ohne Zahl: 10, höchstens 50). `list_unprocessed_cases` einmal aufrufen (`anzahl` N, `team` wie in Schritt 1, `datenkontext` `ECHT_GESCHAEFT`). Genau diese Vorgänge der Reihe nach abarbeiten (Schritte 3 bis 8), neueste zuerst. Einen Vorgang der Liste überspringen, wenn er in diesem Durchgang schon als Treffer eines früheren Vorgangs zugeordnet wurde. Danach aufhören und berichten; kein weiterer Aufruf, kein Blättern. Will der Berater mehr, sagt er es noch einmal.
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
   - Kredite aus anderen Quellen (in `get_customer` „aus Mail/Gespräch“ oder „vom Berater“) bleiben beim Ersetzen der Europace-Kredite stehen. Nicht anfassen und nicht als Europace-Kredit doppelt speichern; ist es derselbe Kredit, das in `notiz` sagen. Kredite aus Mails und Gesprächen übernimmt Polli in einem späteren Schritt, nicht hier.
   - Steht „Kredite noch nicht im Cache“ bei einem Vorgang, den Vorgang auslassen und am Ende sagen, dass ein Admin „Vollständiger Aufbau“ starten muss.
9. Mit `get_customer` lässt sich ein Profil anzeigen (`kunde_id` oder `vorgang`), mit den übernommenen Krediten.

## Antwort

- Pro gespeichertem Kunden eine Zeile: Name der Hauptperson (mit Partner, falls vorhanden), Team, Anzahl Vorgänge, davon `low`, und woran die Hauptperson erkannt wurde (Anträge, Mehrheit der Vorgänge oder neuester Vorgang); dazu die Anzahl übernommener Kredite (Immobilienkredite und weitere Verbindlichkeiten, davon getilgt oder abgelaufen) und, falls vorhanden, Dubletten oder Widersprüche in einem Halbsatz.
- Am Ende: was offen ist (übersprungene Vorgänge, Rückfragen). Nach einem Durchgang zusätzlich, wie viele Vorgänge noch ohne Kundenprofil sind (Gesamtzahl aus `list_unprocessed_cases` minus die jetzt zugeordneten), und dass „Bau mir N Kundenprofile auf“ den nächsten Durchgang startet.
- Keine Steuer-ID im Chat wiederholen, außer der Berater fragt danach.

## Regeln

- Nichts in Europace ändern, nichts senden. `save_customer` und `save_customer_loans` schreiben nur in den Baufi Copilot.
- Nur Daten aus den Tools. Nichts erfinden, keine Felder raten.
- `TEST_MODUS` nur, wenn der Berater ausdrücklich Testdaten verlangt.
- Hat ein Kunde eine Kontaktsperre, das deutlich sagen und keinen Kontakt vorschlagen.
- Kommt ein Fehlertext zurück, nicht von selbst wiederholen. Sag in einem Satz, was zu tun ist:
  - „Bereits mit einem anderen Kunden im Team verknüpft …“ → diesen Vorgang weglassen oder den bestehenden Kunden mit `kunde_id` ergänzen. Verschieben geht nicht. Es wurde nichts gespeichert.
  - „Nicht in deinen Europace-Konten …“ → diesen Vorgang weglassen. Es wurde nichts gespeichert.
  - „Nicht mit diesem Kunden verknüpft …“ → den Vorgang erst mit `save_customer` zuordnen oder den Kredit weglassen.
  - „Antrag laut Cache weder vom Kunden noch von der Bank unterschrieben …“ → `quelle_art` `antrag` statt `signed_antrag` nehmen.
  - „kredit_id gehört nicht zu diesem Kunden …“ → die `kredit_id` aus `get_customer` dieses Kunden nehmen oder weglassen.
  - „Du bist in mehreren Teams. Bitte team angeben …“ → nach dem Team fragen.
  - „Du bist in keinem Team …“ → ein Admin muss den Berater einem Team zuordnen.
  - „Zu viele Abfragen. Bitte eine Minute warten.“ → eine Minute warten, nicht selbst wiederholen.
  - „Scope cases:read fehlt.“ → die Verbindung zum Baufi Copilot neu anmelden.
