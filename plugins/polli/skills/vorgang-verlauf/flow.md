# Ablauf: vorgang-verlauf

Verlauf eines Vorgangs oder einer Familie.

Legende: grau gestrichelt = Polli arbeitet ohne Rückfrage · orange = Berater entscheidet oder handelt · grün = Polli im Gespräch · doppelter Rand = übergibt an einen anderen Skill · Raute = Entscheidung.

```mermaid
flowchart TD
    A([Was ist bei Vorgang / Familie ... passiert?]) --> B{Nummer oder<br/>Name genannt?}
    B -- nein --> C[Einmal nachfragen]
    C --> D
    B -- ja --> D[get_case_events]
    D --> E{Ergebnis}
    E -- mehrere Kandidaten --> F[Kandidaten zeigen,<br/>Berater wählt]
    F --> D
    E -- gefunden --> G[Verlauf zeigen,<br/>auch wenn nichts passiert ist]
    E -- kein Treffer --> H[Satz des Tools wiedergeben]
    G --> Z([Ende])
    H --> Z
    classDef auto fill:#f1f5f9,stroke:#64748b,stroke-dasharray:4 3
    classDef berater fill:#ffedd5,stroke:#ea580c,stroke-width:2px
    classDef polli fill:#dcfce7,stroke:#16a34a
    class D auto
    class B,C,F berater
    class A,E,G,H,Z polli
```
