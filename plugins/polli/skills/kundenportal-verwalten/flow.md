# Ablauf: kundenportal-verwalten

Startet bei einer übergebenen oder geänderten Selbstauskunft (aus alles-erledigen oder erstgespraech-nachbereiten) oder auf Zuruf des Beraters. Weitere Portal-Aufgaben kommen später dazu.

Legende: grau gestrichelt = Polli arbeitet ohne Rückfrage · orange = Berater entscheidet oder handelt · grün = Polli im Gespräch · doppelter Rand = übergibt an einen anderen Skill · Raute = Entscheidung.

```mermaid
flowchart TD
    A([Selbstauskunft übergeben/geändert<br/>oder Berater fragt]) --> B[get_opportunity<br/>Block „Selbstauskunft“]
    B --> C{Selbstauskunft da?}
    C -- keine --> I[[Einladungslink anbieten<br/>erstgespraech-nachbereiten]]
    C -- ja --> D[Stand zeigen: übergeben, % ausgefüllt,<br/>fehlende Pflichtangaben, Vorgänge daraus]
    D --> E{Schon ein Vorgang<br/>aus der Selbstauskunft?}
    E -- nein --> F{{Berater: anlegen?<br/>bei mehreren Konten: welches}}
    F -- ja --> G[create_case_from_self_disclosure<br/>Echtgeschäft, hängt an die Chance]
    G --> H[Vorgangsnummer nennen]
    F -- erst ergänzen --> K[Kunden um Ergänzung bitten]
    E -- ja, Kunde hat geändert --> L[Link zur Chance im Baufi Copilot]
    L --> M{{Berater gleicht von Hand ab<br/>und sagt „erledigt“}}
    M --> N[get_opportunity neu laden,<br/>bestätigen]
    H --> P[mark_portal_seen, Aufgabe abhaken]
    N --> P
    K --> P
    P --> Z([zurück zu alles-erledigen<br/>oder erstgespraech-nachbereiten])

    classDef auto fill:#f1f5f9,stroke:#64748b,stroke-dasharray:4 3
    classDef berater fill:#ffedd5,stroke:#ea580c,stroke-width:2px
    classDef polli fill:#dcfce7,stroke:#16a34a
    class B,G,N,P auto
    class F,M berater
    class A,D,H,K,L,I,Z polli
```
