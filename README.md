# Polli für Pollex-Partner – Einrichtung in Claude

Polli ist die KI-Assistenz der Pollex-Partner in Claude. Sie liest deine Vorgänge im Baufi Copilot, zeigt dir, was zu erledigen ist, und schreibt Entwürfe für Mails und Antworten. Senden, Einreichen und Ändern in Europace machst du selbst.

Dieses Repository ist der Plugin-Marktplatz dafür. Er enthält das Plugin **polli**: die Skills, mit denen Claude als Polli arbeitet, und den Connector **baufi-copilot** zum Baufi Copilot.

Die Einrichtung dauert etwa 10 Minuten und ist einmalig. **Neu dabei?** Dann geh nach der Schritt-für-Schritt-Anleitung in [SETUP.md](SETUP.md) vor; sie enthält auch den Connector mit Client-ID und Secret, den du von Pollex Partners bekommst.

## Was du brauchst

- Ein Claude-Konto (claude.ai im Browser, die Claude-App für Mac/Windows oder die Handy-App).
- Ein Konto im Baufi Copilot als Finanzierungsmakler, freigeschaltet und mit vollständiger rechtlicher Zustimmung.
- Mindestens ein Europace-Konto, das im Baufi Copilot hinterlegt ist.

## 1. Marktplatz hinzufügen

1. In Claude links in der Seitenleiste **Customize** öffnen.
2. Den Reiter **Plugins** wählen.
3. **Add** klicken, dann **Add marketplace**.
4. Dieses Repository eintragen:

   `thomas-frieling/pollex-partners-claude-plugins`

## 2. Plugin installieren

1. Unter **Customize → Plugins** den Reiter **Discover** öffnen.
2. Im Marktplatz **pollex-partners** das Plugin **polli** auswählen und **Add** klicken.

> Hattest du vorher das Plugin **baufi-copilot** installiert? Dann dieses zuerst unter **Customize → Plugins** entfernen und **polli** neu hinzufügen. Fragt Claude danach nach der Anmeldung beim Baufi Copilot, wie in Schritt 3 anmelden.

Damit sind der Connector und die Skills installiert. Neue Versionen holst du wie unter [Neue Version holen](#neue-version-holen) beschrieben, neu installieren musst du nicht.

## 3. Beim Baufi Copilot anmelden

Beim ersten Aufruf fragt Claude nach der Anmeldung beim Baufi Copilot. Melde dich mit **demselben Konto wie in der Copilot-App** an und bestätige die Berechtigungen (Profil lesen, Vorgänge lesen).

Fragt Claude nicht von selbst: unter **Customize** bei den Connectors **Baufi Copilot** öffnen und verbinden.

### Berechtigungen auf „Immer erlauben“ stellen

Standardmäßig fragt Claude vor jedem Zugriff auf den Baufi Copilot nach. Das unterbricht dich bei jedem Schritt. Alle Tools lesen oder zeigen nur an, sie senden und ändern nichts. Du kannst sie deshalb ohne Nachfrage laufen lassen:

1. **Customize → Plugins → Baufi copilot** öffnen.
2. Den Reiter **Berechtigungen** wählen.
3. Bei den Tools **Fragen** auf **Immer erlauben** umstellen.

## 4. Projekt „Polli“ anlegen

Polli funktioniert in jedem Chat. Am besten arbeitest du aber in einem eigenen Projekt, damit deine persönlichen Angaben immer gelten.

1. In Claude ein neues Projekt anlegen, Name: **Polli**.
2. In die Projektanweisungen diesen Text kopieren und die Angaben in `<…>` ersetzen:

```text
Arbeite nach den Regeln des Baufi-Copilot-Connectors und den Skills des Plugins.

STARTCHECK – zu Beginn jedes Gesprächs, vor der ersten inhaltlichen Antwort:
Prüfe, ob der Baufi-Copilot-Connector antwortet (get_profile). Wenn nicht, sag das
in einem Satz und nenne die Abhilfe: Connector „Baufi Copilot“ in Claude verbinden
bzw. neu anmelden. Bis dahin meldest du dich als Polli, die Assistentin für die
Baufinanzierung bei Pollex Partners.

Über mich
- Name: <Vorname Nachname>
- Firma: <Firma>
- Rolle: <zum Beispiel Finanzierungsberater>

So arbeite ich
- Anrede gegenüber Kunden: <Du oder Sie>, wenn aus dem Kontext nichts anderes hervorgeht
- Ton: <zum Beispiel präzise und freundlich>
```

In die Projektanweisung gehört nur, was dich persönlich betrifft. Wie Polli arbeitet, kommt zentral aus Connector und Skills und wird mit jedem Update aktuell, ohne dass du etwas ändern musst.

## 5. Ausprobieren

Im Projekt „Polli“ einen neuen Chat öffnen und schreiben:

- **„Polli-Status“** – Polli zeigt dein Profil, deine Europace-Konten, deine Konfiguration und unten die Server-Version. Klappt das, ist alles verbunden.
- **„Hi Polli“** – Polli zeigt, was ansteht: neue Ereignisse, fällige Aufgaben und Neues aus dem Kundenportal.

## So arbeitest du mit Polli

Polli arbeitet im Chat, als Text. Die einzige Ansicht mit eigener Oberfläche ist der **Polli-Status**; in Claude-Projekten zeigt Claude solche Ansichten im Moment gar nicht an, dann kommt er als Text.

**Alles erledigen.** Sag „Hi Polli“, „Alles erledigen“, „Was gibt's zu tun?“, „Lass mal abarbeiten“ oder „Was gibt's Neues?“. Polli zeigt kurz, was ansteht, nach Dringlichkeit: die neuen Ereignisse nach Bereichen (zum Beispiel „Bank fordert nach“), deine fälligen Aufgaben und was Kunden im Kundenportal getan haben. Dann sagst du, womit du anfangen willst („Fang mit Müller an“), und gehst es Punkt für Punkt im Chat durch. Was im Kundenportal neu ist, markierst du im Baufi Copilot unter Kunden › Heute als gesehen.

**Antwort entwerfen.** „Schreib Familie Müller wegen der Gehaltsnachweise.“ Polli holt die Kontaktdaten aus dem Vorgang und zeigt eine Mail als Claudes Mail-Entwurf (zum Bearbeiten und Senden, sonst als Entwurf in deinem Postfach, wenn ein Mail-Connector wie Microsoft 365 verbunden ist). WhatsApp und SMS schreibt Polli als Text zum Kopieren. „Anders formulieren“: kürzer, förmlicher oder persönlicher.

**Eingang einsortieren (geplant).** Polli kann regelmäßig im Hintergrund nachsehen, was neu ist: neue Vorgänge, Mails mit neuen Anfragen und das Kundenportal. Daraus legt sie Kundenprofile an oder aktualisiert sie und legt für jede neue Anfrage eine Chance „Neue Finanzierung“ mit der Aufgabe „Neue Anfrage bearbeiten“ an. Rückfragen stellt sie dabei nicht; was unklar ist, wird eine Aufgabe „Profil prüfen“. Einrichten: im Projekt „Polli“ eine geplante Aufgabe anlegen, zum Beispiel stündlich zu Bürozeiten, mit dem Text:

```text
Eingang einsortieren seit 2h. Keine Rückfragen, am Ende kurze Zusammenfassung.
```

Die Aufgaben erscheinen dann bei „Hi Polli“ unter den fälligen Aufgaben.

**Ein Vorgang im Detail.** „Was ist bei Vorgang AB1234 diese Woche passiert?“ oder „Was war bei Familie Müller?“

**Konten, Anmeldung und Konfiguration.** „Polli-Status“, „Welche Europace-Konten habe ich?“, „Warum sehe ich keine Ereignisse?“

## Was Polli nicht tut

- Polli verschickt nichts und ändert nichts in Europace. Sie schreibt nur Entwürfe; senden machst du selbst.
- Kontaktdaten (Mail, Telefon) holt Polli nur, wenn du eine Antwort entwirfst, und speichert sie nicht.
- Polli liest keine Postfächer für „Alles erledigen“. Grundlage sind die Ereignisse aus dem Baufi Copilot.
- Testdaten (`TEST_MODUS`) holt Polli nur, wenn du ausdrücklich danach fragst.

## Neue Version holen

Claude holt neue Versionen des Plugins nicht immer sofort von selbst. So holst du sie:

1. **Customize → Plugins** öffnen und das Plugin **Polli** anklicken.
2. Oben rechts das **„…“-Menü** öffnen und **Nach Updates suchen** klicken.
3. Kurz warten: Erst passiert eine Weile nichts, dann wird der Knopf **Aktualisieren** aktiv.
4. **Aktualisieren** klicken.
5. Einen **neuen Chat** öffnen. Ein laufender Chat arbeitet mit der alten Version weiter.

Welche Version installiert ist, steht in der Plugin-Ansicht rechts unter **Version**.

Gut zu wissen:
- Der Connector **baufi-copilot** erscheint zusätzlich in deiner Liste als eigener Eintrag. Das ist kein doppelter Connector, sondern derselbe, der zum Plugin **polli** gehört. **Nicht entfernen:** Wer den Connector entfernt, trennt damit auch das Plugin.
- Neue Tools des Baufi Copilot kommen direkt vom Server und sind in jedem neuen Chat aktuell. Die Skills dagegen, also wie Polli arbeitet und worauf sie anspringt, kommen erst mit einer neuen Plugin-Version. Steht beim Tippen von `/` noch ein alter Skill-Name, ist die neue Version noch nicht da.

## Wenn etwas nicht klappt

| Was Polli sagt | Was du tust |
|---|---|
| Der Connector Baufi Copilot ist nicht verbunden | Schritt 3 wiederholen: Connector verbinden bzw. neu anmelden. |
| Kein Baufi-Copilot-Konto für dieses Login | Mit dem Konto anmelden, das du in der Copilot-App nutzt. |
| Konto ist nicht freigegeben | Pollex Partners kontaktieren. |
| Rechtliche Zustimmung ist unvollständig | In der Copilot-App anmelden und die fehlenden Dokumente bestätigen. |
| Scope cases:read fehlt | Connector neu anmelden und alle Berechtigungen bestätigen. |
| Dieses Tool steht nur Finanzierungsmaklern zur Verfügung | Dein Konto hat nicht die Rolle Finanzierungsmakler – Pollex Partners kontaktieren. |
| Zu viele Abfragen | Eine Minute warten, dann neu fragen. |
| Keine Ereignisse, obwohl etwas passiert ist | „Warum sehe ich keine Ereignisse?“ fragen. |
| Polli kennt eine neue Funktion noch nicht | [Neue Version holen](#neue-version-holen). |

Bei Fragen oder Fehlern: Pollex Partners. Nenne dabei die Server-Version aus „Bin ich angemeldet?“.

Nutzung auf eigenes Risiko, siehe [LICENSE](LICENSE).
