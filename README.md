# Polli für Pollex-Partner – Einrichtung in Claude

Polli ist die KI-Assistenz der Pollex-Partner in Claude. Sie liest deine Vorgänge im Baufi Copilot, zeigt dir, was zu erledigen ist, und schreibt Entwürfe für Mails und Antworten. Senden, Einreichen und Ändern in Europace machst du selbst.

Dieses Repository ist der Plugin-Marktplatz dafür. Er enthält das Plugin **baufi-copilot**: den Connector zum Baufi Copilot und die Skills, mit denen Claude als Polli arbeitet.

Die Einrichtung dauert etwa 10 Minuten und ist einmalig.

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
2. Im Marktplatz **pollex-partners** das Plugin **baufi-copilot** auswählen und **Add** klicken.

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

- **„Bin ich angemeldet?“** – Polli zeigt dein Profil, deine Europace-Konten und unten die Server-Version. Klappt das, ist alles verbunden.
- **„Hi Polli“** – Polli zeigt **„Alles erledigen“**: deine offenen Punkte, nach Bereichen sortiert.

## So arbeitest du mit Polli

**Alles erledigen.** Sag „Hi Polli“ (dann kommt zuerst ein Startbildschirm mit „Alles erledigen“ und „Vorgang finden“), „Alles erledigen“, „Was gibt's zu tun?“, „Lass mal abarbeiten“ oder „Was gibt's Neues?“. Du siehst die Bereiche mit offenen Punkten, zum Beispiel „Bank fordert nach“ oder „Zusage“. Tippst du auf einen Bereich, gehst du Punkt für Punkt durch:

- **Antwort entwerfen** schickt den Auftrag in den Chat, Polli zeigt dort den Entwurf (siehe unten). Danach geht es oben mit „Weiter mit …“ beim selben Fall weiter.
- **Erledigt** und **Später** haken den Fall ab bzw. legen ihn zurück. Blättern geht mit Zurück und Weiter, über die Punkte oder durch Wischen.
- **Verlauf zeigen** zeigt alle Ereignisse des Vorgangs der letzten 8 Tage, direkt in der Ansicht.
- Am Ende eines Bereichs siehst du die Bilanz und springst zum nächsten Bereich.
- Unter **Läuft · nur zur Info** steht, was nichts von dir braucht.

Erledigt, Später und Gelesen merkt sich Polli im Moment nur, solange die Ansicht offen ist.

**Antwort entwerfen.** Im Fall auf „Antwort entwerfen“ tippen oder schreiben: „Schreib Familie Müller wegen der Gehaltsnachweise.“ Polli holt die Kontaktdaten aus dem Vorgang und zeigt den Entwurf, umschaltbar zwischen **Mail** und **Nachricht**:
- Mail: bearbeiten, **Entwurf speichern** (legt ihn in deinem Postfach an, wenn ein Mail-Connector wie Microsoft 365 in Claude verbunden ist) oder **In Mail öffnen**.
- Nachricht: kurzer Text, **In WhatsApp öffnen** oder **Als SMS öffnen** direkt beim Kunden, oder **Kopieren**. Das geht nur, wenn im Vorgang eine Handynummer steht.
- „Anders formulieren“: kürzer, förmlicher oder persönlicher.

**Ein Vorgang im Detail.** „Was ist bei Vorgang AB1234 diese Woche passiert?“ oder „Was war bei Familie Müller?“

**Konten und Anmeldung.** „Welche Europace-Konten habe ich?“, „Warum sehe ich keine Ereignisse?“

## Was Polli nicht tut

- Polli verschickt nichts und ändert nichts in Europace. Sie schreibt nur Entwürfe; senden machst du selbst.
- Kontaktdaten (Mail, Telefon) holt Polli nur, wenn du eine Antwort entwirfst, und speichert sie nicht.
- Polli liest keine Postfächer für „Alles erledigen“. Grundlage sind die Ereignisse aus dem Baufi Copilot.
- Testdaten (`TEST_MODUS`) holt Polli nur, wenn du ausdrücklich danach fragst.

## Neue Version holen

Claude holt neue Versionen des Plugins nicht immer sofort von selbst. So holst du sie:

1. **Customize → Plugins** öffnen und das Plugin **Baufi copilot** anklicken.
2. Oben rechts das **„…“-Menü** öffnen und **Nach Updates suchen** klicken.
3. Kurz warten: Erst passiert eine Weile nichts, dann wird der Knopf **Aktualisieren** aktiv.
4. **Aktualisieren** klicken.
5. Einen **neuen Chat** öffnen. Ein laufender Chat arbeitet mit der alten Version weiter.

Welche Version installiert ist, steht in der Plugin-Ansicht rechts unter **Version**.

Gut zu wissen:
- Der Connector **baufi-copilot** erscheint zusätzlich in deiner Liste als eigener Eintrag. Das ist kein doppelter Connector, sondern derselbe, der zum Plugin gehört. **Nicht entfernen:** Wer den Connector entfernt, trennt damit auch das Plugin.
- Neue Tools des Baufi Copilot (zum Beispiel „Alles erledigen“) kommen direkt vom Server und sind in jedem neuen Chat aktuell. Die Skills dagegen, also wie Polli arbeitet und worauf sie anspringt, kommen erst mit einer neuen Plugin-Version. Steht beim Tippen von `/` noch ein alter Skill-Name, ist die neue Version noch nicht da.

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
