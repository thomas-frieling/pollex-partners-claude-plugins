# Ablauf: polli-status

Profil, Konten, Konfiguration und warum keine Ereignisse ankommen.

Legende: grau gestrichelt = Polli arbeitet ohne Rückfrage · orange = Berater entscheidet oder handelt · grün = Polli im Gespräch · doppelter Rand = übergibt an einen anderen Skill · Raute = Entscheidung.

```mermaid
flowchart TD
    A([Polli-Status / Bin ich angemeldet?]) --> B[get_profile]
    B --> C{Frage}
    C -- Status --> D[Profil, Konten, Konfiguration,<br/>Server-Version zeigen]
    C -- keine Ereignisse --> E[Ursache aus den Feldern ableiten]
    C -- Einstellung nennen --> F[save_setting<br/>Calendly-Link, Postfach, Aufnahmen]
    E --> G{Berater will<br/>Ereignisse sehen?}
    G -- ja --> H[[alles-erledigen]]
    G -- nein --> Z([Ende])
    D --> Z
    F --> Z
    classDef auto fill:#f1f5f9,stroke:#64748b,stroke-dasharray:4 3
    classDef berater fill:#ffedd5,stroke:#ea580c,stroke-width:2px
    classDef polli fill:#dcfce7,stroke:#16a34a
    class B,E auto
    class C,G berater
    class A,D,F,H,Z polli
```
