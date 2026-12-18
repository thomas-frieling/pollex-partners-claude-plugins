---
name: erstgespraech-nachbereiten
description: >
  Erstgespräch nachbereiten: aus Mitschrift, Profil und Unterlagen zwei Mails entwerfen, „Unser
  Gespräch heute“ (Zusammenfassung, Varianten aus dem Gespräch, Förderung, wichtigste Unterlagen,
  nächste Schritte) und „Unterlagen“ (Unterlagenliste mit dem, was noch fehlt, Einladung zur
  Selbstauskunft), dem Tippgeber danken, Förderung vorschlagen, auf
  den Kunden warten und nachfassen, bis die Unterlagen da sind und der Berater den Vorgang anlegen
  kann. Greift bei „Bereite das Gespräch mit Meiers nach“, „Mach die Mail nach dem Erstgespräch“,
  „Mitschrift und Unterlagen an …“, „Was fehlt bei Familie Becker noch?“, „Bedank dich beim
  Tippgeber“, und wenn neue-anfrage-bearbeiten nach dem Erstgespräch übergibt. Nicht vor dem
  Erstgespräch (dafür neue-anfrage-bearbeiten) und nicht für Antworten zu einem laufenden Antrag
  (dafür antwort-entwerfen).
metadata:
  trigger: manual
  tools: get_customer, get_opportunity, get_profile, list_case_documents, list_tasks, save_customer_interactions, save_opportunity, save_task
  skills: antwort-entwerfen, kundenportal-verwalten
---

# Erstgespräch nachbereiten

Aufgabe: nach dem Erstgespräch (oder wenn ein Kunde die Selbstauskunft ohne Gespräch übergeben hat) alles vorbereiten, damit der Kunde die Unterlagen liefert und der Vorgang angelegt werden kann. Kern sind zwei Mails, die möglichst noch am Tag des Gesprächs rausgehen: „Unser Gespräch heute – [Thema] und die nächsten Schritte“ und „[Vorhaben] – Unterlagen“.

Der Ablauf ist der Standardweg, kein Zwang. Fest sind nur die Regeln am Ende.

## Ablauf

1. **Laden.** `get_opportunity` (Chance „Neue Finanzierung“ des Kunden, mit ihren Vorgängen), `get_customer` und einmal `get_profile` (Konfiguration, `einladungslinks`). Kontaktsperre: sagen und nichts entwerfen.
2. **Gespräch lesen.** Die Mitschrift aus den Quellen in `konfiguration` (`conversation_record`, je nach Zugriff; Termin aus dem Kalender). Fehlt sie: den Berater um drei, vier Stichpunkte bitten. Daraus: Vorhaben, Beträge und Wünsche, Beschäftigung der Antragsteller, Besonderheiten (Riester, Bausparen, Ratenkredite, 13. Gehalt, Befristung, KfW), Zusagen („schicke ich nächste Woche“).
3. **Was schon vorliegt**, aus allen angebundenen Quellen. Ein Treffer in einer Quelle gilt als „liegt vor“, immer mit Quelle:
   - Dateien des **aktiven Vorgangs** mit `list_case_documents`. Den aktiven Vorgang zeigt `get_opportunity`: laufender Antrag vor gemerkten Angeboten vor der meisten Aktivität (letzte Ereignisse). Bleibt es knapp, fragen. Ohne Vorgang entfällt das.
   - Anhänge in den Mails des Kunden (Postfächer aus `konfiguration`), Dateien im Kundenordner (Ablageort mit Zweck `customer_data`), die Selbstauskunft im Kundenportal (Block „Selbstauskunft“ in `get_opportunity`: Angaben des Kunden und fehlende Pflichtangaben).
   - Nur Namen und Datum zählen. Ein Name, der nichts sagt („Scan_0012.pdf“), bleibt **unklar**; nichts raten und keinen Inhalt prüfen.
   - Maßstab ist die Unterlagenliste, die der Kunde bekommen hat (gesendete Mail „Unterlagen“), sonst die aus Schritt 4.
   - **Auffälligkeiten** aus Mitschrift und Selbstauskunft dem Berater nennen, nicht dem Kunden, z. B. neuer Arbeitgeber (Probezeit prüfen), befristeter Vertrag, Elternzeit, Selbstständigkeit unter drei Jahren.
4. **Unterlagenliste.** Die passende Liste nach Beschäftigung und Vorhaben wählen: die Vorlagen des Beraters (Ablageort oder Projektdateien), sonst [unterlagenlisten.md](unterlagenlisten.md). Abgleichen mit Schritt 3: In die Mail kommt nur, was noch fehlt; Unklares als Frage an den Berater, nicht an den Kunden.
5. **VVI prüfen.** Steht an der Chance (Notiz, Interaktionen) nicht, dass die vorvertragliche Information vor dem Gespräch rausging: den Berater zuerst darauf hinweisen, dass sie vor der Beratung hätte kommen müssen, und vorschlagen, sie mit Mail 1 nachzuholen (Zeile [VVI anhängen], der Berater hängt sie selbst an). Polli erzeugt und verschickt sie nicht.
6. **Zwei Mails vorschlagen**, der Berater wählt (Standard: beide):
   - **Mail 1 „Unser Gespräch heute – [Thema] und die nächsten Schritte“:**
     - Was festgehalten wurde: Suchgebiet, Wunschrate, wer in den Kredit geht, No-Gos.
     - Varianten mit Rate, so wie im Gespräch gerechnet und nur aus der Mitschrift: meist zwei Wege nebeneinander, rückwärts gerechnet („bei Wunschrate X sind rund Y € drin“), bei KfW die Rate in zwei Stufen („bis 2032 ca. …, danach ca. …“), am Ende die Empfehlung des Beraters in einem Satz. Polli rechnet nichts nach und ergänzt keine Zahl; fehlt etwas, [Zahl aus dem Gespräch] und den Berater fragen.
     - Förderung, wenn im Gespräch Thema (KfW, Bausparen, staatliche Altersvorsorge-Förderung): nennen, nichts zusagen, nichts ausrechnen.
     - Die wichtigsten drei bis fünf fehlenden Unterlagen; der Rest steht in Mail 2.
     - Wie es weitergeht: wer was macht, realistische Dauer, nächster Termin.
   - **Mail 2 „[Vorhaben] – Unterlagen“:**
     - Unterlagenliste, nur das Fehlende, gegliedert wie die Vorlage, je Punkt ein kurzer Hinweis („vollständig, alle Seiten“, „nicht älter als 3 Monate“).
     - Selbstauskunft: Einladungslink ins Kundenportal (`url` aus `einladungslinks`), wenn sie noch nicht übergeben ist; sonst um Prüfen und Ergänzen bitten.
     - Nutzt der Berater eine eigene Datenschutz- oder Einwilligungserklärung, die Zeile [Datenschutzerklärung anhängen].
7. **Entwerfen** wie in antwort-entwerfen (Entwurfskarte, sonst Outlook-Entwurf; Anhänge nur im Outlook-Entwurf). Den Partner (Tippgeber, Bauträger, Verkäufer) in Mail 1 in Cc, wenn er im Gespräch dabei war oder der Berater es will.
8. **Optional, nach dem Gespräch:**
   - **Tippgeber danken:** kurze Mail („hat sich gemeldet, wir hatten schon das erste Gespräch“), auf Wunsch mit angekündigtem Dankeschön bei Abschluss. Eigener Entwurf wie in antwort-entwerfen.
   - **Förderung prüfen:** Hinweise aus dem Gespräch (Neubau, Effizienzhaus, Kinder, Bausparen) nennen und dem Berater vorschlagen, einen Förderplan anzubieten. Nichts zusagen und nichts ausrechnen.
9. **Festhalten, sobald gesendet:** Interaktion mit `save_customer_interactions`, an der Chance mit `save_opportunity` eine `notiz` (was rausging, Datum); `status` bleibt `in_talks`.
10. **Warten auf den Kunden:** Wiedervorlage mit `save_task` an der Chance (`typ` `follow_up`, „Unterlagen da?“), Standard in einer Woche, der Berater kann ein anderes Datum nennen; parken bis zu einem Datum geht genauso. Vorher mit `list_tasks` prüfen, ob schon eine offen ist. Ist sie fällig: Schritt 3 erneut, dann nachfassen (kurz und locker, z. B. „Seid ihr mit den Unterlagen schon weitergekommen? Schickt gern, was schon da ist.“, dazu was noch fehlt) oder weiter warten.
11. **Alles da:** den Vorgang anlegen. Gibt es eine Selbstauskunft im Kundenportal, legt Polli ihn daraus an (Skill kundenportal-verwalten, bei mehreren Europace-Konten vorher fragen); sonst legt ihn der Berater an. Bei Sonderfällen vorschlagen, vorher eine kurze Zusammenfassung an einen Fachberater der Bank zur Vorprüfung zu schicken (nur mit dem Okay des Kunden). Hat der Berater den Vorgang selbst angelegt: mit `save_opportunity` und `vorgaenge` an die Chance hängen. Dann die Wiedervorlage erledigen.

## Antwort

Erst die Zusammenfassung des Gesprächs in wenigen Zeilen, dann „liegt vor“ und „fehlt noch“ als kurze Listen mit Quelle, Auffälligkeiten und ein Hinweis, falls die VVI fehlt, dann der Vorschlag für die zwei Mails mit genau einer Frage. Danach die Entwürfe.

## Regeln

- Nichts senden. Gesendet wird nur nach Klick des Beraters auf Senden oder seinem ausdrücklichen Okay.
- Kontaktsperre: nicht kontaktieren.
- In Europace nur den Vorgang aus der Selbstauskunft anlegen (über kundenportal-verwalten); sonst nichts in Europace ändern.
- Nichts rechnen, keine Konditionen, Raten oder Fördersummen erfinden. Zahlen nur aus dem Gespräch.
- Die VVI erzeugt und verschickt Polli nicht; der Berater hängt sie an.
- Jede Kontaktaufnahme an der Chance festhalten, jede Wiedervorlage als Aufgabe.
- Schreibst du, was der Berater gesagt hat, `von_berater` true.
- Nur wiedergeben, was die Tools und Quellen liefern. Einen Fehlertext nicht von selbst wiederholen.
