# OpenLandscape drug lists (free)

Drug pipeline lists from [OpenLandscape](https://openlandscape.app), as CSV. One row per drug: its names, companies, how it works, stage,
next expected date, active trials, and a link to its page on openlandscape.app. Every stage and date has a source link.

- [`obesity.csv`](obesity.csv): Every obesity drug in Phase 2 or later. 102 drugs, 89 of them checked by a person. Same list as https://openlandscape.app/landscapes/obesity
- [`lung-cancer-nsclc.csv`](lung-cancer-nsclc.csv): Every non-small cell lung cancer (NSCLC) drug in Phase 3 or later. 149 drugs, 88 of them checked by a person. Same list as https://openlandscape.app/landscapes/nsclc

Updated 5 December 2026. Refreshed on the 1st of each month. The same files: [GitHub](https://github.com/theopenlabs/openlandscape-data),
[Hugging Face](https://huggingface.co/datasets/openlandscape/drug-pipeline-lists), [Kaggle](https://www.kaggle.com/datasets/openlandscape/obesity-and-lung-cancer-drug-pipeline-lists).

## Columns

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

Sources: ClinicalTrials.gov, the EU trials register (CTIS), FDA, company news and SEC filings.

## Licence

[CC BY 4.0](LICENSE). Use, share and change it, for any purpose including paid work, if you credit:

> Source: OpenLandscape (openlandscape.app)

with a link to https://openlandscape.app where you can.

## More

Every other disease, target and company, daily updates and alerts: [openlandscape.app](https://openlandscape.app).
Something wrong in a row? Open an issue here or write to us from the site.
