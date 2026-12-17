# Ablauf: alles-erledigen

Überblick, was ansteht, dann Punkt für Punkt abarbeiten.

Legende: grau gestrichelt = Polli arbeitet ohne Rückfrage · orange = Berater entscheidet oder handelt · grün = Polli im Gespräch · doppelter Rand = übergibt an einen anderen Skill · Raute = Entscheidung.

```mermaid
flowchart TD
    A([Hi Polli / Was gibt es zu tun?]) --> B[list_recent_events, letzte 24 Stunden]
    B --> C[Übersicht: Ereignisse nach Wichtigkeit,<br/>fällige Aufgaben, Neu im Kundenportal]
    C --> D{Nur Begrüßung und<br/>Vorgänge ohne Profil?}
    D -- ja --> E[Angebot: 10 Kundenprofile anlegen]
    E -. Berater sagt ja .-> K[[kundenprofile-aufbauen]]
    D -- nein --> F
    E --> F{Berater wählt einen Punkt}
    F --> G[Punkt kurz zeigen:<br/>Kunde, Vorgang, nächster Schritt]
    G --> H{{Berater wählt, was passt}}
    H --> I[[Antwort an den Kunden<br/>antwort-entwerfen]]
    H --> J[Vollständiger Verlauf<br/>get_case_events]
    H --> L[Aufgabe abhaken<br/>save_task]
    H --> M[Kundenportal: im Copilot ansehen,<br/>dann mark_portal_seen]
    I --> N{Weiter mit<br/>nächstem Punkt?}
    J --> N
    L --> N
    M --> N
    N -- ja --> G
    N -- nein --> Z([Ende])
    classDef auto fill:#f1f5f9,stroke:#64748b,stroke-dasharray:4 3
    classDef berater fill:#ffedd5,stroke:#ea580c,stroke-width:2px
    classDef polli fill:#dcfce7,stroke:#16a34a
    class B,C,D auto
    class F,H,N berater
    class A,E,G,I,J,K,L,M,Z polli
```
