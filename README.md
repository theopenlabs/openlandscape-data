# OpenLandscape drug lists (free)

Drug pipeline lists from [OpenLandscape](https://openlandscape.app), as CSV: four drug landscapes, one row per drug, and a calendar of
upcoming FDA decisions and trial results. Every stage and date has a source link.

- [`obesity.csv`](obesity.csv): Every obesity drug in Phase 2 or later. 102 drugs, 89 of them checked by a person. Same list as https://openlandscape.app/landscapes/obesity
- [`lung-cancer-nsclc.csv`](lung-cancer-nsclc.csv): Every non-small cell lung cancer (NSCLC) drug in Phase 3 or later. 149 drugs, 88 of them checked by a person. Same list as https://openlandscape.app/landscapes/nsclc
- [`pd1-vegf-bispecifics.csv`](pd1-vegf-bispecifics.csv): Every PD-(L)1 x VEGF bispecific antibody in Phase 2 or later. 17 drugs, 15 of them checked by a person. Same list as https://openlandscape.app/landscapes/pd1-vegf
- [`in-vivo-car-t.csv`](in-vivo-car-t.csv): Every in vivo CAR-T drug (CAR-T made inside the body) in Phase 1 or later. 16 drugs, 16 of them checked by a person. Same list as https://openlandscape.app/landscapes/invivo-cart
- [`drug-calendar.csv`](drug-calendar.csv): The next six months of US FDA decisions (PDUFA dates), EU decisions and large Phase 3 results. 125 dates, 24 of them FDA decisions. Same list as https://openlandscape.app/calendar

Updated 5 December 2026. Refreshed on the 1st of each month. The same files: [GitHub](https://github.com/theopenlabs/openlandscape-data),
[Hugging Face](https://huggingface.co/datasets/openlandscape/drug-pipeline-lists), [Kaggle](https://www.kaggle.com/datasets/openlandscape/obesity-and-lung-cancer-drug-pipeline-lists).

## Columns of the drug lists

| Column | What it is |
|---|---|
| drug | The drug's name |
| aliases | Other names: codes, brand names (checked) |
| unconfirmed_aliases | Other names not yet checked |
| company | The companies developing it |
| mechanism | How it works |
| mechanism_confirmed | yes if the mechanism was checked |
| phase | Furthest stage reached, e.g. "Phase 3", "Approved (US)" |
| phase_source | Where the stage comes from |
| phase_from_news | yes if the stage comes from news rather than a trial registry |
| next_catalyst_date | Next expected date: a day, a month (2027-02) or a year |
| next_catalyst | What is expected then, e.g. "Primary completion, Phase 3" or an FDA decision |
| next_catalyst_source | Where the date comes from |
| catalyst_from_news | yes if the date comes from news rather than a trial registry |
| financing | Whether each company is public or private ("Not yet researched" if we have not looked) |
| tickers | Stock tickers of the companies |
| lead_trial | The trial furthest along |
| active_trials | ClinicalTrials.gov IDs of its active trials |
| reviewed_by_hand | yes if a person checked this row |
| openlandscape_page | The drug's page on openlandscape.app |

## Columns of the calendar

| Column | What it is |
|---|---|
| date | The day, or the month (2027-03) when only the month is known |
| type | FDA decision, EU decision (estimated: the European Commission usually decides about 67 days after the CHMP says yes), or Phase 3 result (the trial's planned finish) |
| drug | The drug's name |
| with | Drugs given with it in the trial |
| company | The company |
| for | The disease, and for trials the number of patients |
| source | Where the date comes from: a company filing, company guidance, the CHMP opinion, or the trial's ClinicalTrials.gov ID |
| source_url | Link to that source |
| checked_by_hand | For FDA decisions: yes if a person checked the date |
| openlandscape_page | The drug's page on openlandscape.app, where there is one |

Sources: ClinicalTrials.gov, the EU trials register (CTIS), FDA, EMA, company news and SEC filings.

## Licence

[CC BY 4.0](LICENSE). Use, share and change it, for any purpose including paid work, if you credit:

> Source: OpenLandscape (openlandscape.app)

with a link to https://openlandscape.app where you can.

## More

Every other disease, target and company, daily updates and alerts: [openlandscape.app](https://openlandscape.app).
Something wrong in a row? Open an issue on GitHub or write to us from the site.
