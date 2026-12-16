# Ablauf: kundenprofile-aufbauen

Vorgänge derselben Person zu einem Kunden zusammenführen, Kredite und Interaktionen übernehmen.

Legende: grau gestrichelt = Polli arbeitet ohne Rückfrage · orange = Berater entscheidet oder handelt · grün = Polli im Gespräch · doppelter Rand = übergibt an einen anderen Skill · Raute = Entscheidung.

```mermaid
flowchart TD
    A([Bau mir N Kundenprofile auf /<br/>Profil für ... / Aktualisiere Kunde ...]) --> B{Team klar?}
    B -- mehrere Teams --> C[Einmal nach dem Team fragen]
    C --> D
    B -- ja --> D{Ausgangspunkt}
    D -- Durchgang --> E[list_unprocessed_cases]
    D -- bestimmter Kunde --> F[find_cases_by_person]
    D -- Kunde aktualisieren --> Q
    E --> G[Je Vorgang: find_matching_cases]
    F --> G
    G --> H[Hauptperson bestimmen:<br/>Anträge, Mehrheit, neuester Vorgang]
    H --> I{Zuordnung klar?}
    I -- nein --> J[Berater fragen]
    J --> K
    I -- ja --> K[save_customer mit Vorgängen<br/>und Sicherheit]
    K --> L[get_case_loans, Vertrauensregel,<br/>Dubletten zusammenführen]
    L --> M[save_customer_loans]
    M --> Q[Mails, Mitschriften und Dateiliste<br/>des Kundenordners seit letzter Prüfung]
    Q --> R[save_customer_interactions,<br/>Kredite aus Mails]
    R --> S[update_customer_summary:<br/>KI-Notiz, Kurzfassung, geprüft am]
    S --> T{Weitere Vorgänge<br/>im Durchgang?}
    T -- ja --> G
    T -- nein --> Z([Bericht: Kunden, Kredite,<br/>Interaktionen, offen])
    classDef auto fill:#f1f5f9,stroke:#64748b,stroke-dasharray:4 3
    classDef berater fill:#ffedd5,stroke:#ea580c,stroke-width:2px
    classDef polli fill:#dcfce7,stroke:#16a34a
    class E,F,G,H,K,L,M,Q,R,S auto
    class B,C,J berater
    class A,D,I,T,Z polli
```
