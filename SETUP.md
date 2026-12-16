# Polli einrichten – Schritt für Schritt

Diese Anleitung ist für die Einrichtung von Polli bei einem neuen Partner, am besten gemeinsam im Termin mit Pollex Partners (Bildschirm teilen, ca. 20 Minuten). Gehe die Schritte der Reihe nach durch und fang erst mit dem nächsten an, wenn der vorige geklappt hat.

Den Überblick, wie du danach mit Polli arbeitest, findest du im [README](README.md).

## Vorher

Pollex Partners hat für dich vorbereitet:

- dein Konto im Baufi Copilot als Finanzierungsmakler, freigeschaltet und im richtigen Team,
- mindestens ein Europace-Konto im Baufi Copilot.

Du brauchst:

- ein Claude-Konto (Pro oder höher) in der Claude-App für Mac/Windows oder auf claude.ai,
- deinen Login für den Baufi Copilot,
- die **Client-ID** und das **Client-Secret** für den Connector. Du bekommst beides von Pollex Partners über einen sicheren Link, der sich nur einmal öffnen lässt. Gib die Werte nicht weiter und schick sie nicht per Mail.

Einmal vorab in der Copilot-App anmelden und alle rechtlichen Dokumente bestätigen. Sonst klappt Schritt 3 nicht.

## 1. Connector anlegen

1. In Claude links **Customize** öffnen.
2. **Connectors** wählen.
3. **Add custom connector** klicken.
4. Name: `Baufi Copilot`
5. URL: `https://mcp.app.pollex-partners.de/mcp`

## 2. Client-ID und Secret eintragen

1. Im selben Fenster **Advanced settings** aufklappen.
2. **Client-ID** und **Client-Secret** aus dem Link von Pollex Partners einfügen.
3. **Add** klicken.

## 3. Beim Baufi Copilot anmelden

1. Beim Connector **Baufi Copilot** auf **Connect** klicken.
2. Mit **demselben Login wie in der Copilot-App** anmelden.
3. Die Berechtigungen (Profil lesen, Vorgänge lesen) bestätigen.

## 4. Marktplatz hinzufügen

1. **Customize → Plugins** öffnen.
2. **Add** klicken, dann **Add marketplace**.
3. Eintragen: `thomas-frieling/pollex-partners-claude-plugins`

## 5. Plugin installieren

1. Reiter **Discover** öffnen.
2. Im Marktplatz **pollex-partners** das Plugin **polli** auswählen.
3. **Add** klicken.

Hattest du vorher das Plugin **baufi-copilot** installiert? Dann dieses zuerst entfernen und danach **polli** hinzufügen.

## 6. Berechtigungen auf „Immer erlauben“

Claude fragt sonst vor jedem Zugriff auf den Baufi Copilot nach.

1. **Customize → Plugins → Polli** öffnen.
2. Reiter **Berechtigungen** wählen.
3. Bei den Tools **Fragen** auf **Immer erlauben** stellen.

## 7. Projekt „Polli“ anlegen

1. In Claude ein neues Projekt anlegen, Name: **Polli**.
2. Diesen Text in die Projektanweisungen kopieren und die Angaben in `<…>` ersetzen:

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

## 8. Testen

Im Projekt **Polli** einen neuen Chat öffnen und schreiben:

1. **„Polli-Status“** – Polli zeigt dein Profil, deine Europace-Konten und die Server-Version. Fragt Polli nach fehlenden Einstellungen (zum Beispiel Calendly-Link oder Gesprächsaufnahmen), beantworte sie gleich.
2. **„Hi Polli“** – Polli zeigt, was ansteht.

Klappt beides, ist Polli eingerichtet.

## Optional: Mail-Connector

Verbinde in Claude unter **Customize → Connectors** auch dein Postfach (Microsoft 365 oder Gmail). Dann kann Polli Mail-Entwürfe direkt in deinem Postfach ablegen.

## Wenn etwas nicht klappt

| Was passiert | Was du tust |
|---|---|
| Anmeldung bricht ab oder zeigt einen Fehler | Schritt 1 und 2 prüfen: URL, Client-ID und Secret genau so eintragen. |
| Unter Connectors stehen zwei Einträge „Baufi Copilot“ | Einer gehört zum Plugin. Den aus Schritt 1 verbunden lassen. Klappt etwas nicht, Pollex Partners Bescheid geben. |
| Kein Baufi-Copilot-Konto für dieses Login | Mit dem Login der Copilot-App anmelden. |
| Konto ist nicht freigegeben | Pollex Partners kontaktieren. |
| Rechtliche Zustimmung ist unvollständig | In der Copilot-App anmelden und die Dokumente bestätigen. |
| Dieses Tool steht nur Finanzierungsmaklern zur Verfügung | Pollex Partners kontaktieren. |
| Keine Ereignisse | „Warum sehe ich keine Ereignisse?“ fragen. |

Weitere Hilfe steht im [README](README.md#wenn-etwas-nicht-klappt). Bei Fragen: Pollex Partners, mit der Server-Version aus „Polli-Status“.
