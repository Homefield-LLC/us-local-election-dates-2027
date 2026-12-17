# Data dictionary

All files are UTF-8. CSV files follow RFC 4180 (comma separated, double-quoted fields where needed, a header row). Each JSON file carries the same rows as its CSV under `rows`, plus `columns`, `license`, `attribution` and `data_updated`. Dates are `YYYY-MM-DD`. Empty cells mean no verified value.

## 2027 US local election and filing deadlines

`data/2027-us-local-election-deadlines.csv`, `data/2027-us-local-election-deadlines.json` (124 rows, 38 states)

Headline 2027 local election dates and candidate filing dates or windows for every state where Groundgame is open, each read from an official statute or election office page and linked to it. States that set no single 2027 local date carry one row quoting their first verified calendar rule.

| Column | Description |
| --- | --- |
| `state_code` | Two-letter USPS code of the state or district, lower case. |
| `state_name` | Name of the state or district. |
| `fact_type` | election_date (a 2027 election day), filing_date (a 2027 candidate filing, petition or qualifying date or window) or no_single_state_date (the state sets no single 2027 local date; the row quotes its first verified calendar rule). |
| `fact_id` | Stable identifier of the fact in the source record. |
| `label` | Short label of the fact. |
| `date_2027` | As YYYY-MM-DD. Election rows: the first full 2027 date the fact names. Filing rows: the filing date itself, never the election date the text mentions: the last day of a filing window (to, through or closes), else the single opening or deadline date the fact names. Empty when the fact names no single full 2027 date or the filing date is ambiguous. |
| `description` | The fact as read from its official source, with dates written out. |
| `source_url` | Official source (statute, Secretary of State or local election office page) the fact was read from. |
| `source_status` | verified_statute, derived_statute (worked out from a statute's rule, such as the first Tuesday after the first Monday) or verified_official_page. |
| `verified_on` | Date the state's record was last checked against its sources, YYYY-MM-DD. |
| `guide_url` | The state's 2027 local election calendar guide on candidate.gg. |
| `finder_url` | The state in the free 2027 Filing Deadline Finder on candidate.gg. |

## US state voter list costs

`data/us-state-voter-file-costs.csv`, `data/us-state-voter-file-costs.json` (38 rows, 38 states)

The official fee for a state's voter list, quoted from official state or county election pages, forms or statutes with the date read, for every state where Groundgame is open, plus each state's official request page.

| Column | Description |
| --- | --- |
| `state_code` | Two-letter USPS code of the state or district, lower case. |
| `state_name` | Name of the state or district. |
| `official_fee` | The official voter list fee, quoted from the official source (or summarized in the source's own numbers when fee_is_summary is true). Empty when no fee has been read on an official page. |
| `fee_is_summary` | true when official_fee condenses a long fee schedule, false when it quotes the source. |
| `fee_note` | A short note on the fee from the same source, when there is one. |
| `fee_source_url` | Official page, form or statute the fee was read from. |
| `fee_source_label` | Name of the official source. |
| `fee_verified_on` | Date the fee was read on its official source, YYYY-MM-DD. |
| `official_portal_url` | Official election office page for requesting the list (.gov, .us or the District's board of elections). |
| `groundgame_list_availability` | preloaded (Groundgame has voter data loaded in this state for the Candidate plan) or bring_your_own (use your own list on the Free plan). |
| `citation_url` | The state voter list costs table on candidate.gg. |
| `state_page_url` | The state's page on candidate.gg. |

## manifest.json

Dataset ids, titles, row counts, file sizes, SHA-256 checksums, license and attribution, updated 2026-12-15.
