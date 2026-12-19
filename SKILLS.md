# Polli-Skills: Landkarte

<!-- Erzeugt von `npm run plugin-map:generate` (apps/assistant/backend) aus dem Frontmatter der SKILL.md. Nicht von Hand ändern. -->

Welche Skills es gibt, wie sie aufeinander verweisen und welche Tools des Baufi Copilot sie nutzen. Den Ablauf eines Skills zeigt die Datei `flow.md` in seinem Ordner.

```mermaid
flowchart LR
    alles_erledigen[alles-erledigen]
    antwort_entwerfen[antwort-entwerfen]
    eingang_einsortieren([⏱ eingang-einsortieren])
    erstgespraech_nachbereiten[erstgespraech-nachbereiten]
    kundenportal_verwalten[kundenportal-verwalten]
    kundenprofile_aufbauen[kundenprofile-aufbauen]
    neue_anfrage_bearbeiten[neue-anfrage-bearbeiten]
    polli_einrichten[polli-einrichten]
    polli_status[polli-status]
    prolongation[prolongation]
    vorgang_verlauf[vorgang-verlauf]
    alles_erledigen --> antwort_entwerfen
    alles_erledigen --> kundenprofile_aufbauen
    alles_erledigen --> neue_anfrage_bearbeiten
    alles_erledigen --> erstgespraech_nachbereiten
    alles_erledigen --> kundenportal_verwalten
    eingang_einsortieren --> kundenprofile_aufbauen
    eingang_einsortieren --> neue_anfrage_bearbeiten
    erstgespraech_nachbereiten --> antwort_entwerfen
    erstgespraech_nachbereiten --> kundenportal_verwalten
    kundenportal_verwalten --> alles_erledigen
    kundenportal_verwalten --> erstgespraech_nachbereiten
    neue_anfrage_bearbeiten --> antwort_entwerfen
    neue_anfrage_bearbeiten --> erstgespraech_nachbereiten
    polli_einrichten --> polli_status
    polli_einrichten --> eingang_einsortieren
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
| [alles-erledigen](plugins/polli/skills/alles-erledigen/SKILL.md) | auf Zuruf | antwort-entwerfen, kundenprofile-aufbauen, neue-anfrage-bearbeiten, erstgespraech-nachbereiten, kundenportal-verwalten | get_case_events, get_profile, list_recent_events, list_tasks, mark_portal_seen, save_task | [flow.md](plugins/polli/skills/alles-erledigen/flow.md) |
| [antwort-entwerfen](plugins/polli/skills/antwort-entwerfen/SKILL.md) | auf Zuruf | — | create_mail_draft, get_case_contacts, get_case_events, get_customer, get_profile, save_setting | [flow.md](plugins/polli/skills/antwort-entwerfen/flow.md) |
| [eingang-einsortieren](plugins/polli/skills/eingang-einsortieren/SKILL.md) | geplant | kundenprofile-aufbauen, neue-anfrage-bearbeiten | find_cases_by_person, finish_intake, get_customer, get_mail, get_profile, list_opportunities, list_recent_events, save_customer, save_opportunity, save_task, search_mail, start_intake | [flow.md](plugins/polli/skills/eingang-einsortieren/flow.md) |
| [erstgespraech-nachbereiten](plugins/polli/skills/erstgespraech-nachbereiten/SKILL.md) | auf Zuruf | antwort-entwerfen, kundenportal-verwalten | get_customer, get_opportunity, get_profile, list_case_documents, list_tasks, save_customer_interactions, save_opportunity, save_task | [flow.md](plugins/polli/skills/erstgespraech-nachbereiten/flow.md) |
| [kundenportal-verwalten](plugins/polli/skills/kundenportal-verwalten/SKILL.md) | auf Zuruf | alles-erledigen, erstgespraech-nachbereiten | create_case_from_self_disclosure, get_opportunity, get_profile, list_tasks, mark_portal_seen, save_task | [flow.md](plugins/polli/skills/kundenportal-verwalten/flow.md) |
| [kundenprofile-aufbauen](plugins/polli/skills/kundenprofile-aufbauen/SKILL.md) | auf Zuruf | — | find_cases_by_person, find_matching_cases, get_case_loans, get_customer, get_customer_interaction, get_mail, get_profile, list_customer_interactions, list_unprocessed_cases, save_customer, save_customer_interactions, save_customer_loans, save_opportunity, save_setting, search_mail, update_customer_summary | [flow.md](plugins/polli/skills/kundenprofile-aufbauen/flow.md) |
| [neue-anfrage-bearbeiten](plugins/polli/skills/neue-anfrage-bearbeiten/SKILL.md) | auf Zuruf | antwort-entwerfen, erstgespraech-nachbereiten | get_customer, get_opportunity, get_profile, list_tasks, save_customer_interactions, save_opportunity, save_task | [flow.md](plugins/polli/skills/neue-anfrage-bearbeiten/flow.md) |
| [polli-einrichten](plugins/polli/skills/polli-einrichten/SKILL.md) | auf Zuruf | polli-status, eingang-einsortieren, alles-erledigen | get_profile, save_setting | [flow.md](plugins/polli/skills/polli-einrichten/flow.md) |
| [polli-status](plugins/polli/skills/polli-status/SKILL.md) | auf Zuruf | alles-erledigen, polli-einrichten | get_profile, list_recent_events, save_setting | [flow.md](plugins/polli/skills/polli-status/flow.md) |
| [prolongation](plugins/polli/skills/prolongation/SKILL.md) | auf Zuruf | kundenprofile-aufbauen | create_mail_draft, get_case_contacts, get_customer, get_mail, get_opportunity, get_profile, list_customer_interactions, list_opportunities, list_tasks, save_customer_interactions, save_opportunity, save_setting, save_task, search_mail | [flow.md](plugins/polli/skills/prolongation/flow.md) |
| [vorgang-verlauf](plugins/polli/skills/vorgang-verlauf/SKILL.md) | auf Zuruf | — | get_case_events, get_profile | [flow.md](plugins/polli/skills/vorgang-verlauf/flow.md) |

## Tools

| Tool | Genutzt von |
| --- | --- |
| create_case_from_self_disclosure | kundenportal-verwalten |
| create_mail_draft | antwort-entwerfen, prolongation |
| find_cases_by_person | eingang-einsortieren, kundenprofile-aufbauen |
| find_matching_cases | kundenprofile-aufbauen |
| finish_intake | eingang-einsortieren |
| get_case_contacts | antwort-entwerfen, prolongation |
| get_case_events | alles-erledigen, antwort-entwerfen, vorgang-verlauf |
| get_case_loans | kundenprofile-aufbauen |
| get_customer | antwort-entwerfen, eingang-einsortieren, erstgespraech-nachbereiten, kundenprofile-aufbauen, neue-anfrage-bearbeiten, prolongation |
| get_customer_interaction | kundenprofile-aufbauen |
| get_mail | eingang-einsortieren, kundenprofile-aufbauen, prolongation |
| get_opportunity | erstgespraech-nachbereiten, kundenportal-verwalten, neue-anfrage-bearbeiten, prolongation |
| get_profile | alles-erledigen, antwort-entwerfen, eingang-einsortieren, erstgespraech-nachbereiten, kundenportal-verwalten, kundenprofile-aufbauen, neue-anfrage-bearbeiten, polli-einrichten, polli-status, prolongation, vorgang-verlauf |
| list_case_documents | erstgespraech-nachbereiten |
| list_customer_interactions | kundenprofile-aufbauen, prolongation |
| list_opportunities | eingang-einsortieren, prolongation |
| list_recent_events | alles-erledigen, eingang-einsortieren, polli-status |
| list_tasks | alles-erledigen, erstgespraech-nachbereiten, kundenportal-verwalten, neue-anfrage-bearbeiten, prolongation |
| list_unprocessed_cases | kundenprofile-aufbauen |
| mark_portal_seen | alles-erledigen, kundenportal-verwalten |
| save_customer | eingang-einsortieren, kundenprofile-aufbauen |
| save_customer_interactions | erstgespraech-nachbereiten, kundenprofile-aufbauen, neue-anfrage-bearbeiten, prolongation |
| save_customer_loans | kundenprofile-aufbauen |
| save_opportunity | eingang-einsortieren, erstgespraech-nachbereiten, kundenprofile-aufbauen, neue-anfrage-bearbeiten, prolongation |
| save_setting | antwort-entwerfen, kundenprofile-aufbauen, polli-einrichten, polli-status, prolongation |
| save_task | alles-erledigen, eingang-einsortieren, erstgespraech-nachbereiten, kundenportal-verwalten, neue-anfrage-bearbeiten, prolongation |
| search_mail | eingang-einsortieren, kundenprofile-aufbauen, prolongation |
| start_intake | eingang-einsortieren |
| update_customer_summary | kundenprofile-aufbauen |
