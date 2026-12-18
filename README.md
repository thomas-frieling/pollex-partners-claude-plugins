# Polli von Pollex Partners

Polli ist die KI-Assistenz von Pollex Partners in Claude. Sie liest deine Vorgänge im Baufi Copilot, zeigt dir, was zu erledigen ist, und schreibt Entwürfe für Mails und Antworten. Senden, Einreichen und Ändern in Europace machst du selbst.

Dieses Repository ist der Plugin-Marktplatz dafür. Er enthält das Plugin **polli**: die Skills, mit denen Claude als Polli arbeitet, und die Anbindung an den Baufi Copilot.

## Einrichtung

Die Einrichtung ist einmalig und Schritt für Schritt im Baufi Copilot beschrieben: **Einstellungen** → **Polli** → **Einrichtung** ([app.pollex-partners.de/settings/assistant](https://app.pollex-partners.de/settings/assistant)). Dort stehen auch die Zugangsdaten für den Konnektor: Konnektor, Plugin, Berechtigungen, Projekt „Polli“ und Test.

## So arbeitest du mit Polli

Polli arbeitet im Chat, als Text. Die einzige Ansicht mit eigener Oberfläche ist der **Polli-Status**; in Claude-Projekten zeigt Claude solche Ansichten im Moment gar nicht an, dann kommt er als Text.

**Alles erledigen.** Sag „Hi Polli“, „Alles erledigen“, „Was gibt's zu tun?“, „Lass mal abarbeiten“ oder „Was gibt's Neues?“. Polli zeigt kurz, was ansteht, nach Dringlichkeit: die neuen Ereignisse nach Bereichen (zum Beispiel „Bank fordert nach“), deine fälligen Aufgaben und was Kunden im Kundenportal getan haben. Dann sagst du, womit du anfangen willst („Fang mit Müller an“), und gehst es Punkt für Punkt im Chat durch. Was im Kundenportal neu ist, markierst du im Baufi Copilot unter Kunden › Heute als gesehen.

**Antwort entwerfen.** „Schreib Familie Müller wegen der Gehaltsnachweise.“ Polli holt die Kontaktdaten aus dem Vorgang und zeigt eine Mail als Claudes Mail-Entwurf (zum Bearbeiten und Senden, sonst als Entwurf in deinem Postfach, wenn ein Mail-Konnektor wie Microsoft 365 verbunden ist). WhatsApp und SMS schreibt Polli als Text zum Kopieren. „Anders formulieren“: kürzer, förmlicher oder persönlicher.

**Eingang einsortieren (geplant).** Polli kann regelmäßig im Hintergrund nachsehen, was neu ist: neue Vorgänge, Mails mit neuen Anfragen und das Kundenportal. Daraus legt sie Kundenprofile an oder aktualisiert sie und legt für jede neue Anfrage eine Chance „Neue Finanzierung“ mit der Aufgabe „Neue Anfrage bearbeiten“ an. Rückfragen stellt sie dabei nicht; was unklar ist, wird eine Aufgabe „Profil prüfen“. Jeder Lauf macht dort weiter, wo der letzte erfolgreiche aufgehört hat, und holt ausgefallene Läufe nach. Einrichten: „Polli, richte mich ein“ legt die geplanten Aufgaben im Projekt „Polli“ an (werktags stündlich zu Bürozeiten und täglich morgens), mit dem Auftrag:

```text
Eingang einsortieren
```

Die Aufgaben erscheinen dann bei „Hi Polli“ unter den fälligen Aufgaben.

**Ein Vorgang im Detail.** „Was ist bei Vorgang AB1234 diese Woche passiert?“ oder „Was war bei Familie Müller?“

**Konten, Anmeldung und Konfiguration.** „Polli, richte mich ein“ geht alles einmal mit dir durch und hält die Projektanweisung aktuell. „Polli-Status“, „Welche Europace-Konten habe ich?“, „Warum sehe ich keine Ereignisse?“

## Was Polli nicht tut

- Polli verschickt nichts und ändert nichts in Europace. Sie schreibt nur Entwürfe; senden machst du selbst.
- Kontaktdaten (Mail, Telefon) holt Polli nur, wenn du eine Antwort entwirfst, und speichert sie nicht.
- Polli liest keine Postfächer für „Alles erledigen“. Grundlage sind die Ereignisse aus dem Baufi Copilot.
- Testdaten (`TEST_MODUS`) holt Polli nur, wenn du ausdrücklich danach fragst.

## Neue Version holen

Claude holt neue Versionen des Plugins nicht immer sofort von selbst. So holst du sie:

1. **Plugins** öffnen und das Plugin **Polli** anklicken.
2. Oben rechts das **„…“-Menü** öffnen und **Nach Updates suchen** klicken.
3. Kurz warten: Erst passiert eine Weile nichts, dann wird der Knopf **Aktualisieren** aktiv.
4. **Aktualisieren** klicken.
5. Einen **neuen Chat** öffnen. Ein laufender Chat arbeitet mit der alten Version weiter.

Welche Version installiert ist, steht in der Plugin-Ansicht rechts unter **Version**.

Gut zu wissen:
- Neue Tools des Baufi Copilot kommen direkt vom Server und sind in jedem neuen Chat aktuell. Die Skills dagegen, also wie Polli arbeitet und worauf sie anspringt, kommen erst mit einer neuen Plugin-Version. Steht beim Tippen von `/` noch ein alter Skill-Name, ist die neue Version noch nicht da.

## Wenn etwas nicht klappt

| Was Polli sagt | Was du tust |
|---|---|
| Der Konnektor ist nicht verbunden | Unter **Plugins** den Konnektor **Pollex-Partners MCP** öffnen und neu verbinden (siehe Baufi Copilot → **Einstellungen** → **Polli** → **Einrichtung**, Schritt 3). |
| Kein Baufi-Copilot-Konto für dieses Login | Mit dem Konto anmelden, das du in der Copilot-App nutzt. |
| Konto ist nicht freigegeben | Pollex Partners kontaktieren. |
| Rechtliche Zustimmung ist unvollständig | In der Copilot-App anmelden und die fehlenden Dokumente bestätigen. |
| Scope cases:read fehlt | Konnektor neu anmelden und alle Berechtigungen bestätigen. |
| Dieses Tool steht nur Finanzierungsmaklern zur Verfügung | Dein Konto hat nicht die Rolle Finanzierungsmakler – Pollex Partners kontaktieren. |
| Zu viele Abfragen | Eine Minute warten, dann neu fragen. |
| Keine Ereignisse, obwohl etwas passiert ist | „Warum sehe ich keine Ereignisse?“ fragen. |
| Polli kennt eine neue Funktion noch nicht | [Neue Version holen](#neue-version-holen). |

Bei Fragen oder Fehlern: Pollex Partners. Nenne dabei die Server-Version aus „Polli-Status“.

Nutzung auf eigenes Risiko, siehe [LICENSE](LICENSE).
