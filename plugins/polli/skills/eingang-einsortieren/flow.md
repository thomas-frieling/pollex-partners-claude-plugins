# Ablauf: eingang-einsortieren

Läuft als geplante Aufgabe im Hintergrund, ohne Rückfragen. Danach übernimmt der Berater mit der Aufgabe „Neue Anfrage bearbeiten“.

Legende: grau gestrichelt = Polli arbeitet ohne Rückfrage · orange = Berater entscheidet oder handelt · grün = Polli im Gespräch · doppelter Rand = übergibt an einen anderen Skill · Raute = Entscheidung · ★ = neu.

```mermaid
flowchart TD
    A([⏱ Geplante Aufgabe, z. B. stündlich]) --> B[get_profile: Teams, Konfiguration]
    B --> S[start_intake: Zeitraum ab dem letzten<br/>erfolgreichen Lauf ★]
    S --> C[Alle Eingänge seit dem Zeitraum lesen:<br/>Ticker aus den Vorgängen, Kundenportal,<br/>jeder Eingang aus der Konfiguration:<br/>Postfächer, Mitschriften, Termine,<br/>neue Dateien im Kundenordner, später WhatsApp]
    C --> D{Neue Anfrage oder<br/>neuer Vorgang?}
    D -- nein --> Z([finish_intake ★ und Zusammenfassung])
    D -- ja --> E{Kundenprofil<br/>im Team da?}
    E -- ja --> F[[Profil aktualisieren<br/>kundenprofile-aufbauen, nur Quellen]]
    E -- nein, mit Vorgang --> G[[Profil anlegen<br/>kundenprofile-aufbauen]]
    E -- nein, nur Mail --> H[Profil nur aus der Mail ★]
    E -- unklar --> I[Aufgabe „Profil prüfen“]
    F --> J{Offene Chance<br/>Neue Finanzierung?}
    G --> J
    H --> J
    J -- ja --> Z
    J -- nein --> K[Chance Neue Finanzierung anlegen<br/>mit Anlass und Tippgeber]
    K --> L[Aufgabe „Neue Anfrage bearbeiten“<br/>fällig heute]
    L --> Z
    I --> Z
    Z -. Berater öffnet die Aufgabe .-> M[[neue-anfrage-bearbeiten]]
    classDef auto fill:#f1f5f9,stroke:#64748b,stroke-dasharray:4 3
    classDef berater fill:#ffedd5,stroke:#ea580c,stroke-width:2px
    classDef polli fill:#dcfce7,stroke:#16a34a
    class A,B,S,C,D,E,F,G,H,I,J,K,L,Z auto
    class M berater
```
