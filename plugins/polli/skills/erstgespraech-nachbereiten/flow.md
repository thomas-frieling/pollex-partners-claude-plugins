# Ablauf: erstgespraech-nachbereiten

Startet nach dem Erstgespräch (oder wenn eine Selbstauskunft ohne Gespräch übergeben wurde). Endet, wenn die Unterlagen da sind und der Vorgang angelegt ist.

Legende: grau gestrichelt = Polli arbeitet ohne Rückfrage · orange = Berater entscheidet oder handelt · grün = Polli im Gespräch · doppelter Rand = übergibt an einen anderen Skill · Raute = Entscheidung · ★ = neu.

```mermaid
flowchart TD
    A([Erstgespräch vorbei<br/>oder Selbstauskunft übergeben]) --> B[Polli sammelt: Mitschrift, Profil, Chance,<br/>Dateien des aktiven Vorgangs, Mails, Kundenordner,<br/>Selbstauskunft im Kundenportal]
    B --> C[Unterlagenliste wählen und abgleichen:<br/>liegt vor, fehlt, unklar, Auffälligkeiten]
    C --> VV{VVI vor dem Gespräch<br/>rausgegangen?}
    VV -- nein --> VH[Hinweis an den Berater:<br/>mit Mail 1 nachholen, er hängt sie an]
    VV -- ja --> D
    VH --> D
    D{{Berater wählt, was rausgeht}}
    D --> M1[[Mail 1 „Unser Gespräch heute“<br/>Festgehaltenes, Varianten aus dem Gespräch,<br/>Förderung, wichtigste Unterlagen, nächste Schritte<br/>Partner in Cc]]
    D --> M2[[Mail 2 „Unterlagen“<br/>Liste nur mit dem Fehlenden,<br/>Einladung zur Selbstauskunft]]
    M1 --> K
    M2 --> K
    K[Nach dem Senden festhalten:<br/>Interaktion, Notiz an der Chance,<br/>Status bleibt „im Gespräch“]
    D -. optional .-> TD[[Dank an Tippgeber<br/>antwort-entwerfen]]
    D -. optional .-> FO[Förderung vorschlagen<br/>Förderplan anbieten]
    K --> W{Wartet auf Kunde?}
    W -- ja --> WV[Wiedervorlage „Unterlagen da?“<br/>Standard eine Woche]
    WV --> NF[Neu abgleichen, locker nachfassen]
    NF --> W
    W -- nein, alles da --> FB{Sonderfall?}
    FB -- ja --> FV[Zusammenfassung an Fachberater<br/>zur Vorprüfung, mit Okay des Kunden]
    FV --> V
    FB -- nein --> V[[Vorgang anlegen: aus der Selbstauskunft<br/>kundenportal-verwalten, sonst der Berater]]
    V --> U([weiter: Bankvarianten, Auswertung, Antrag])

    classDef auto fill:#f1f5f9,stroke:#64748b,stroke-dasharray:4 3
    classDef berater fill:#ffedd5,stroke:#ea580c,stroke-width:2px
    classDef polli fill:#dcfce7,stroke:#16a34a
    class B,C,K,WV auto
    class D,VV,W,FB,FV,FO berater
    class A,VH,M1,M2,TD,NF,U,V polli
```
