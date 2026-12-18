# Ablauf: neue-anfrage-bearbeiten

Startet, wenn der Berater die Aufgabe „Neue Anfrage bearbeiten“ öffnet (angelegt von eingang-einsortieren). Endet am Erstgespräch; danach erstgespraech-nachbereiten.

Legende: grau gestrichelt = Polli arbeitet ohne Rückfrage · orange = Berater entscheidet oder handelt · grün = Polli im Gespräch · doppelter Rand = übergibt an einen anderen Skill · Raute = Entscheidung · ★ = neu.

```mermaid
flowchart TD
    A([Berater öffnet Aufgabe<br/>„Neue Anfrage bearbeiten“]) --> B[get_opportunity, get_customer, get_profile<br/>Polli fasst zusammen: wer, was, Tippgeber, Partner,<br/>was schon vorliegt]
    B --> F{{Berater wählt den Einstieg}}
    F --> G[Termin zuerst<br/>Calendly-Link mit chance_id im Tracking]
    F --> SA[Selbstauskunft zuerst<br/>Einladungslink ins Kundenportal,<br/>Calendly-Link optional dazu]
    F --> H[Termin steht schon<br/>Kunde oder Partner hat angerufen]
    F --> I[Nicht weiter verfolgen]
    G --> VVI[Erinnerung: VVI anhängen<br/>bei jeder ersten Mail]
    SA --> VVI
    VVI --> J[[Mail entwerfen, Partner optional in Cc<br/>antwort-entwerfen]]
    J --> K[Nach dem Senden festhalten:<br/>Interaktion, Chance „angesprochen“ mit Datum,<br/>Aufgabe erledigt]
    K --> L[Wiedervorlage<br/>Datum wählt der Berater]
    L -- keine Reaktion --> NF{Nachfassen<br/>oder parken?}
    NF -- nachfassen --> NM[Kurze Mail mit Terminlink]
    NM --> L
    NF -- parken bis Datum --> L
    NF -- aufgeben --> I
    L -- Termin gebucht<br/>Calendly-Connector oder Kalender --> R
    H -- kurze Mail mit VVI --> VVI
    H --> R
    R[Chance „im Gespräch“<br/>Erstgespräch]
    R --> X[[erstgespraech-nachbereiten ★]]
    L -- Selbstauskunft übergeben,<br/>kein Gespräch nötig --> X
    I --> M{Absage an Tippgeber<br/>und/oder Kunde?}
    M -- ja --> N[[Absage entwerfen<br/>antwort-entwerfen]]
    M -- nein --> S
    N --> S([Ende: Chance „kein Interesse“,<br/>offene Aufgaben abgebrochen])

    classDef auto fill:#f1f5f9,stroke:#64748b,stroke-dasharray:4 3
    classDef berater fill:#ffedd5,stroke:#ea580c,stroke-width:2px
    classDef polli fill:#dcfce7,stroke:#16a34a
    class B,K,L,VVI auto
    class F,G,SA,H,I,NF,M,R berater
    class A,J,NM,N,S,X polli
```
