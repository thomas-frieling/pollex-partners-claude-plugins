# Ablauf: prolongation

Anstehende Prolongationen finden und Kunden rechtzeitig ansprechen.

Legende: grau gestrichelt = Polli arbeitet ohne Rückfrage · orange = Berater entscheidet oder handelt · grün = Polli im Gespräch · doppelter Rand = übergibt an einen anderen Skill · Raute = Entscheidung.

```mermaid
flowchart TD
    A([Welche Prolongationen stehen an?]) --> B[list_opportunities, typ renewal,<br/>nächste 60 Monate]
    B --> C[Gesendete Mails abgleichen:<br/>contacted, resolved, Interaktionen]
    C --> D[Liste nach Jahr: Termin, Kunde,<br/>Bank, Restschuld, Status]
    D --> E{{Berater wählt}}
    E --> F[Mail entwerfen im Stil<br/>der bisherigen Kommunikation]
    E --> G[Zuständigkeit ändern]
    E --> H[Aufgabe / Wiedervorlage<br/>save_task]
    E --> I[Status setzen<br/>z. B. im Gespräch]
    F --> J[Chance anlegen, Aufgabe<br/>Mail senden, Entwurfskarte]
    J --> K{Berater sendet?}
    K -- ja --> L[contacted, sobald die Mail<br/>in Gesendet steht]
    K -- nein --> Z
    D -. Vorgänge ohne Profil .-> M[[kundenprofile-aufbauen]]
    G --> Z([Weiter mit nächstem Kunden])
    H --> Z
    I --> Z
    L --> Z
    classDef auto fill:#f1f5f9,stroke:#64748b,stroke-dasharray:4 3
    classDef berater fill:#ffedd5,stroke:#ea580c,stroke-width:2px
    classDef polli fill:#dcfce7,stroke:#16a34a
    class B,C,J,L auto
    class E,G,H,I,K berater
    class A,D,F,M,Z polli
```
