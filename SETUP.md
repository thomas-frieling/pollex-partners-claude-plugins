# Polli einrichten – Schritt für Schritt

Diese Anleitung ist für die Einrichtung von Polli bei einem neuen Partner, am besten gemeinsam im Termin mit Pollex Partners (Bildschirm teilen, ca. 20 Minuten). Gehe die Schritte der Reihe nach durch und fang erst mit dem nächsten an, wenn der vorige geklappt hat.

Den Überblick, wie du danach mit Polli arbeitest, findest du im [README](README.md).

## Vorher

Pollex Partners hat für dich vorbereitet:

- dein Konto im Baufi Copilot als Finanzierungsmakler, freigeschaltet und im richtigen Team,
- mindestens ein Europace-Konto im Baufi Copilot.

Du brauchst:

- ein Claude-Konto (Pro oder höher) in der Claude-App für Mac/Windows oder auf claude.ai, Sprache Deutsch (diese Anleitung nutzt die deutschen Begriffe),
- deinen Login für den Baufi Copilot,
- die **Client-ID** und das **Client-Secret** für den Konnektor. Du bekommst beides von Pollex Partners über einen sicheren Link, der sich nur einmal öffnen lässt. Gib die Werte nicht weiter und schick sie nicht per Mail.

Einmal vorab in der Copilot-App anmelden und alle rechtlichen Dokumente bestätigen. Sonst klappt Schritt 3 nicht.

## 1. Konnektor anlegen

1. In Claude links **Plugins** öffnen.
2. **Hinzufügen** → **Benutzerdefinierten Konnektor hinzufügen**.
3. **Server-URL:** `https://mcp.app.pollex-partners.de/mcp` → weiter.

## 2. Name und OAuth-Client

1. **Name:** `Pollex-Partners MCP` steht schon da, so lassen.
2. Bei **Anmeldemethode** steht „OAuth erkannt“. **Eigenen OAuth-Client** wählen.
3. **Client-ID** und **Client-Secret** aus dem Link von Pollex Partners einfügen.
4. **Hinzufügen** klicken.

## 3. Beim Baufi Copilot anmelden

1. Claude leitet direkt zur Anmeldung weiter.
2. Mit **demselben Login wie in der Copilot-App** anmelden und die Berechtigungen bestätigen.
3. Danach steht der Konnektor auf **verbunden**.

## 4. Marktplatz hinzufügen

1. **Plugins** → **Hinzufügen** → **Marketplace hinzufügen** → **Aus einem Repository hinzufügen**.
2. URL eintragen: `https://github.com/thomas-frieling/pollex-partners-claude-plugins`
3. **Automatisch synchronisieren** ausgeschaltet lassen (braucht Zugriff auf GitHub). Updates holst du wie im [README](README.md#neue-version-holen) beschrieben.
4. **Synchronisieren** klicken.

## 5. Plugin installieren

1. Oben in **Plugins** nach **Polli** suchen.
2. **Hinzufügen** klicken. Polli steht dann unter **Weitere Plugins**.

Hattest du vorher das Plugin **baufi-copilot** installiert? Dann dieses zuerst entfernen.

## 6. Berechtigungen auf „Immer erlauben“

Claude fragt sonst vor jedem Zugriff auf den Baufi Copilot nach.

1. **Plugins** → **Pollex-Partners MCP** öffnen.
2. Reiter **Berechtigungen** wählen.
3. Oben bei jeder Gruppe (interaktive Tools, schreibgeschützte Tools, Schreib- und Lösch-Tools) von **Genehmigung erforderlich** auf **Immer erlauben** stellen.

## 7. Projekt „Polli“ anlegen

1. Links **Neu** wählen.
2. Unter dem Chatfenster das Menü **Projekt** (bzw. Ordner) öffnen → **+ Neues Projekt**.
3. **Name:** `Polli`
4. **Woran möchtest du arbeiten?:** `Polli assistiert mir bei allen Abläufen rund um die Baufinanzierung.` (Hier nicht die Anweisungen eintragen.)
5. **Kontext** leer lassen, Projekt anlegen.
6. Im Projekt die **Einstellungen** öffnen, dort bei den **Anweisungen** diesen Text einfügen und die Angaben in `<…>` ersetzen:

```text
Arbeite nach den Regeln des Baufi-Copilot-Connectors und den Skills des Plugins.

STARTCHECK – zu Beginn jedes Gesprächs, vor der ersten inhaltlichen Antwort:
Prüfe, ob der Baufi-Copilot-Connector antwortet (get_profile). Wenn nicht, sag das
in einem Satz und nenne die Abhilfe: Konnektor „Pollex-Partners MCP“ in Claude verbinden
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

## Optional: Mail-Konnektor

Verbinde in Claude unter **Plugins** auch dein Postfach (Microsoft 365 oder Gmail). Dann kann Polli Mail-Entwürfe direkt in deinem Postfach ablegen.

## Wenn etwas nicht klappt

| Was passiert | Was du tust |
|---|---|
| Anmeldung bricht ab oder zeigt einen Fehler | Schritt 1 und 2 prüfen: Server-URL, Client-ID und Secret genau so eintragen. |

Weitere Hilfe steht im [README](README.md#wenn-etwas-nicht-klappt). Bei Fragen: Pollex Partners, mit der Server-Version aus „Polli-Status“.
