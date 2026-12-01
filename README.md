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

Damit sind der Connector und die Skills installiert. Neue Versionen kommen über den Marktplatz, du musst nichts neu installieren.

## 3. Beim Baufi Copilot anmelden

Beim ersten Aufruf fragt Claude nach der Anmeldung beim Baufi Copilot. Melde dich mit **demselben Konto wie in der Copilot-App** an und bestätige die Berechtigungen (Profil lesen, Vorgänge lesen).

Fragt Claude nicht von selbst: unter **Customize** bei den Connectors **Baufi Copilot** öffnen und verbinden.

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
- **„Hi Polli“** – Polli zeigt **„Alles erledigen“**: deine offenen Fälle, nach Bereichen sortiert.

## So arbeitest du mit Polli

**Alles erledigen.** Sag „Hi Polli“, „Alles erledigen“, „Was gibt's zu tun?“, „Lass mal abarbeiten“ oder „Was gibt's Neues?“. Du siehst die Bereiche mit offenen Fällen, zum Beispiel „Bank fordert nach“ oder „Zusage“. Tippst du auf einen Bereich, gehst du Fall für Fall durch:

- Eine **Aktion** (zum Beispiel „Mail entwerfen“) schickt den Auftrag in den Chat, Polli schreibt dort den Entwurf. Danach geht es mit „Weiter mit …“ beim selben Fall weiter.
- **Erledigt** und **Später** haken den Fall ab bzw. legen ihn zurück. Mit ‹ und › blätterst du.
- Am Ende eines Bereichs siehst du die Bilanz und springst zum nächsten Bereich.
- Unter **Läuft · nur zur Info** steht, was nichts von dir braucht.

Erledigt, Später und Gelesen merkt sich Polli im Moment nur, solange die Ansicht offen ist.

**Ein Vorgang im Detail.** „Was ist bei Vorgang AB1234 diese Woche passiert?“ oder „Was war bei Familie Müller?“

**Konten und Anmeldung.** „Welche Europace-Konten habe ich?“, „Warum sehe ich keine Ereignisse?“

## Was Polli nicht tut

- Polli verschickt nichts und ändert nichts in Europace. Sie schreibt nur Entwürfe im Chat.
- Polli liest keine Postfächer für „Alles erledigen“. Grundlage sind die Ereignisse aus dem Baufi Copilot.
- Testdaten (`TEST_MODUS`) holt Polli nur, wenn du ausdrücklich danach fragst.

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

Bei Fragen oder Fehlern: Pollex Partners. Nenne dabei die Server-Version aus „Bin ich angemeldet?“.

Nutzung auf eigenes Risiko, siehe [LICENSE](LICENSE).
