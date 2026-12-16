# Ablauf: antwort-entwerfen

Antwort an einen Kunden als Entwurf, gesendet wird nur durch den Berater.

Legende: grau gestrichelt = Polli arbeitet ohne Rückfrage · orange = Berater entscheidet oder handelt · grün = Polli im Gespräch · doppelter Rand = übergibt an einen anderen Skill · Raute = Entscheidung.

```mermaid
flowchart TD
    A([Entwirf eine Mail / WhatsApp an ...]) --> B[Kanal und Empfänger klären<br/>get_case_contacts, get_customer]
    B --> C{Adresse bzw.<br/>Nummer da?}
    C -- nein --> D[Beim Berater nachfragen]
    D --> E
    C -- ja --> E[Entwurf schreiben, nur Fakten,<br/>Platzhalter für Fehlendes]
    E --> F{Kanal}
    F -- Mail --> G[Entwurfskarte im Thread,<br/>sonst Outlook-Entwurf]
    F -- WhatsApp/SMS --> H[Text zum Kopieren]
    G --> I{Berater ändert,<br/>sendet oder verwirft}
    H --> I
    I -- ändern --> E
    I -- senden --> Z([Senden nur durch Klick<br/>oder ausdrückliches Okay])
    classDef auto fill:#f1f5f9,stroke:#64748b,stroke-dasharray:4 3
    classDef berater fill:#ffedd5,stroke:#ea580c,stroke-width:2px
    classDef polli fill:#dcfce7,stroke:#16a34a
    class B auto
    class C,D,F,I berater
    class A,E,G,H,Z polli
```
