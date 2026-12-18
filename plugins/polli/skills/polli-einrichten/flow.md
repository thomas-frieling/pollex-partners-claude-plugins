# Ablauf: polli-einrichten

Einmal durch die ganze Einrichtung führen und die Projektanweisung aktuell halten.

Legende: grau gestrichelt = Polli arbeitet ohne Rückfrage · orange = Berater entscheidet oder handelt · grün = Polli im Gespräch · doppelter Rand = übergibt an einen anderen Skill · Raute = Entscheidung.

```mermaid
flowchart TD
    A([Polli, richte mich ein]) --> B[get_profile]
    U([Startcheck: neuere Projektvorlage]) --> P
    B --> C{Konto, Rolle,<br/>Konten ok?}
    C -- nein --> S[[polli-status<br/>Ursache nennen]]
    C -- ja --> D[Rolle, Anrede, Ton abfragen]
    D --> P[Projektanweisung aus Vorlage bauen]
    P --> H{Von Hand geändert<br/>oder unklar?}
    H -- ja --> Q[Berater fragen]
    H -- nein --> E{Anweisungen<br/>selbst änderbar?}
    Q --> E
    E -- ja --> F[Eintragen]
    E -- nein --> G[Text zum Einfügen ausgeben]
    F --> M[save_setting<br/>claude_project mit Version und Text]
    G --> M
    M --> K{Einrichten oder<br/>Aktualisieren?}
    K -- Aktualisieren --> Z([weiter mit dem Anliegen])
    K -- Einrichten --> N[Fehlende Konfiguration einzeln<br/>abfragen, save_setting]
    N --> O[Mail-Konnektor prüfen]
    O --> T{Hintergrundlauf<br/>so anlegen?}
    T -- ja --> W[Vorhandene prüfen,<br/>zwei geplante Aufgaben<br/>eingang-einsortieren selbst anlegen]
    T -- später --> V[Plugin-Version prüfen]
    W --> V
    V --> R[[alles-erledigen<br/>Hi Polli vorschlagen]]
    classDef auto fill:#f1f5f9,stroke:#64748b,stroke-dasharray:4 3
    classDef berater fill:#ffedd5,stroke:#ea580c,stroke-width:2px
    classDef polli fill:#dcfce7,stroke:#16a34a
    class B,P,F,M,O,V auto
    class C,H,E,K,Q,T berater
    class A,U,D,G,N,S,R,Z,W polli
```
