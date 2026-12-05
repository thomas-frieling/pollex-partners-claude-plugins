---
name: kundenprofile-aufbauen
description: >
  Kundenprofile im Baufi Copilot aufbauen: Vorgänge derselben Person (bei Paaren der
  Hauptperson) zu einem Kunden zusammenführen und das Profil speichern. Greift bei Formulierungen wie
  „Bau mir 10 Kundenprofile auf“, „Bau mir Kundenprofile auf“, „Leg ein Kundenprofil für
  max@example.de an“, „Profil für Vorgang AB1234“, „Erstell ein Profil für Familie Müller“,
  „Zeig mir das Kundenprofil von …“. Nicht für
  den Verlauf eines Vorgangs (dafür vorgang-verlauf) und nicht für den Tagesüberblick
  (dafür alles-erledigen).
---

# Kundenprofile aufbauen

Aufgabe: Vorgänge, die zur selben Person gehören, einem Kundenprofil zuordnen. Ein Kunde gehört zu einem Team; alle Mitglieder des Teams sehen ihn. Gespeichert wird nur im Baufi Copilot, nie in Europace.

## Ablauf

1. Team klären. Die Teams stehen in `get_profile`. Bei genau einem Team gilt es ohne Nachfrage. Bei mehreren Teams einmal fragen, für welches Team die Profile sind, bevor du etwas speicherst. Bei keinem Team: sagen, dass ein Admin den Berater einem Team zuordnen muss, und aufhören.
2. Ausgangspunkt finden. Es gibt genau zwei Wege:
   - **Durchgang: „Bau mir N Kundenprofile auf“** (ohne Zahl: 10, höchstens 50). `list_unprocessed_cases` einmal aufrufen (`anzahl` N, `team` wie in Schritt 1, `datenkontext` `ECHT_GESCHAEFT`). Genau diese Vorgänge der Reihe nach abarbeiten (Schritte 3 bis 7), neueste zuerst. Einen Vorgang der Liste überspringen, wenn er in diesem Durchgang schon als Treffer eines früheren Vorgangs zugeordnet wurde. Danach aufhören und berichten; kein weiterer Aufruf, kein Blättern. Will der Berater mehr, sagt er es noch einmal.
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
8. Mit `get_customer` lässt sich ein Profil anzeigen (`kunde_id` oder `vorgang`).

## Antwort

- Pro gespeichertem Kunden eine Zeile: Name der Hauptperson (mit Partner, falls vorhanden), Team, Anzahl Vorgänge, davon `low`, und woran die Hauptperson erkannt wurde (Anträge, Mehrheit der Vorgänge oder neuester Vorgang).
- Am Ende: was offen ist (übersprungene Vorgänge, Rückfragen). Nach einem Durchgang zusätzlich, wie viele Vorgänge noch ohne Kundenprofil sind (Gesamtzahl aus `list_unprocessed_cases` minus die jetzt zugeordneten), und dass „Bau mir N Kundenprofile auf“ den nächsten Durchgang startet.
- Keine Steuer-ID im Chat wiederholen, außer der Berater fragt danach.

## Regeln

- Nichts in Europace ändern, nichts senden. `save_customer` schreibt nur in den Baufi Copilot.
- Nur Daten aus den Tools. Nichts erfinden, keine Felder raten.
- `TEST_MODUS` nur, wenn der Berater ausdrücklich Testdaten verlangt.
- Hat ein Kunde eine Kontaktsperre, das deutlich sagen und keinen Kontakt vorschlagen.
- Kommt ein Fehlertext zurück, nicht von selbst wiederholen. Sag in einem Satz, was zu tun ist:
  - „Bereits mit einem anderen Kunden im Team verknüpft …“ → diesen Vorgang weglassen oder den bestehenden Kunden mit `kunde_id` ergänzen. Verschieben geht nicht. Es wurde nichts gespeichert.
  - „Nicht in deinen Europace-Konten …“ → diesen Vorgang weglassen. Es wurde nichts gespeichert.
  - „Du bist in mehreren Teams. Bitte team angeben …“ → nach dem Team fragen.
  - „Du bist in keinem Team …“ → ein Admin muss den Berater einem Team zuordnen.
  - „Zu viele Abfragen. Bitte eine Minute warten.“ → eine Minute warten, nicht selbst wiederholen.
  - „Scope cases:read fehlt.“ → die Verbindung zum Baufi Copilot neu anmelden.
