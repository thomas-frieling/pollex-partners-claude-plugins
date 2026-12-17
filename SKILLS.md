# Polli-Skills: Landkarte

<!-- Erzeugt von `npm run plugin-map:generate` (apps/assistant/backend) aus dem Frontmatter der SKILL.md. Nicht von Hand ändern. -->

Welche Skills es gibt, wie sie aufeinander verweisen und welche Tools des Baufi Copilot sie nutzen. Den Ablauf eines Skills zeigt die Datei `flow.md` in seinem Ordner.

```mermaid
flowchart LR
    alles_erledigen[alles-erledigen]
    antwort_entwerfen[antwort-entwerfen]
    eingang_einsortieren([⏱ eingang-einsortieren])
    kundenprofile_aufbauen[kundenprofile-aufbauen]
    polli_einrichten[polli-einrichten]
    polli_status[polli-status]
    prolongation[prolongation]
    vorgang_verlauf[vorgang-verlauf]
    alles_erledigen --> antwort_entwerfen
    alles_erledigen --> kundenprofile_aufbauen
    eingang_einsortieren --> kundenprofile_aufbauen
    polli_einrichten --> polli_status
    polli_einrichten --> alles_erledigen
    polli_status --> alles_erledigen
    polli_status --> polli_einrichten
    prolongation --> kundenprofile_aufbauen
    classDef auto fill:#f1f5f9,stroke:#64748b,stroke-dasharray:4 3
    class eingang_einsortieren auto
```

Grau gestrichelt mit ⏱ = läuft als geplante Aufgabe, ohne Rückfragen. Pfeil = übergibt an diesen Skill.

## Skills

| Skill | Auslöser | Verweist auf | Tools | Ablauf |
| --- | --- | --- | --- | --- |
| [alles-erledigen](plugins/polli/skills/alles-erledigen/SKILL.md) | auf Zuruf | antwort-entwerfen, kundenprofile-aufbauen | get_case_events, get_profile, list_recent_events, list_tasks, mark_portal_seen, save_task | [flow.md](plugins/polli/skills/alles-erledigen/flow.md) |
| [antwort-entwerfen](plugins/polli/skills/antwort-entwerfen/SKILL.md) | auf Zuruf | — | get_case_contacts, get_case_events, get_customer, get_profile, save_setting | [flow.md](plugins/polli/skills/antwort-entwerfen/flow.md) |
| [eingang-einsortieren](plugins/polli/skills/eingang-einsortieren/SKILL.md) | geplant | kundenprofile-aufbauen | find_cases_by_person, get_customer, get_profile, list_opportunities, list_recent_events, save_customer, save_opportunity, save_task | [flow.md](plugins/polli/skills/eingang-einsortieren/flow.md) |
| [kundenprofile-aufbauen](plugins/polli/skills/kundenprofile-aufbauen/SKILL.md) | auf Zuruf | — | find_cases_by_person, find_matching_cases, get_case_loans, get_customer, get_customer_interaction, get_profile, list_customer_interactions, list_unprocessed_cases, save_customer, save_customer_interactions, save_customer_loans, save_opportunity, save_setting, update_customer_summary | [flow.md](plugins/polli/skills/kundenprofile-aufbauen/flow.md) |
| [polli-einrichten](plugins/polli/skills/polli-einrichten/SKILL.md) | auf Zuruf | polli-status, alles-erledigen | get_profile, save_setting | [flow.md](plugins/polli/skills/polli-einrichten/flow.md) |
| [polli-status](plugins/polli/skills/polli-status/SKILL.md) | auf Zuruf | alles-erledigen, polli-einrichten | get_profile, list_recent_events, save_setting | [flow.md](plugins/polli/skills/polli-status/flow.md) |
| [prolongation](plugins/polli/skills/prolongation/SKILL.md) | auf Zuruf | kundenprofile-aufbauen | get_case_contacts, get_customer, get_opportunity, get_profile, list_customer_interactions, list_opportunities, list_tasks, save_customer_interactions, save_opportunity, save_setting, save_task | [flow.md](plugins/polli/skills/prolongation/flow.md) |
| [vorgang-verlauf](plugins/polli/skills/vorgang-verlauf/SKILL.md) | auf Zuruf | — | get_case_events, get_profile | [flow.md](plugins/polli/skills/vorgang-verlauf/flow.md) |

## Tools

| Tool | Genutzt von |
| --- | --- |
| find_cases_by_person | eingang-einsortieren, kundenprofile-aufbauen |
| find_matching_cases | kundenprofile-aufbauen |
| get_case_contacts | antwort-entwerfen, prolongation |
| get_case_events | alles-erledigen, antwort-entwerfen, vorgang-verlauf |
| get_case_loans | kundenprofile-aufbauen |
| get_customer | antwort-entwerfen, eingang-einsortieren, kundenprofile-aufbauen, prolongation |
| get_customer_interaction | kundenprofile-aufbauen |
| get_opportunity | prolongation |
| get_profile | alles-erledigen, antwort-entwerfen, eingang-einsortieren, kundenprofile-aufbauen, polli-einrichten, polli-status, prolongation, vorgang-verlauf |
| list_customer_interactions | kundenprofile-aufbauen, prolongation |
| list_opportunities | eingang-einsortieren, prolongation |
| list_recent_events | alles-erledigen, eingang-einsortieren, polli-status |
| list_tasks | alles-erledigen, prolongation |
| list_unprocessed_cases | kundenprofile-aufbauen |
| mark_portal_seen | alles-erledigen |
| save_customer | eingang-einsortieren, kundenprofile-aufbauen |
| save_customer_interactions | kundenprofile-aufbauen, prolongation |
| save_customer_loans | kundenprofile-aufbauen |
| save_opportunity | eingang-einsortieren, kundenprofile-aufbauen, prolongation |
| save_setting | antwort-entwerfen, kundenprofile-aufbauen, polli-einrichten, polli-status, prolongation |
| save_task | alles-erledigen, eingang-einsortieren, prolongation |
| update_customer_summary | kundenprofile-aufbauen |
