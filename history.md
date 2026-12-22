# Project history

This history follows the technical work visible in the Git histories of [COMP0016---Team-18](https://github.com/isaiahchan1405/COMP0016---Team-18) and [IFRC-TEAM0018](https://github.com/isaiahchan1405/IFRC-TEAM0018), including their available branches. Dates are commit dates. 

## November 2026: collecting and structuring operational learning data

### Initial datasets and API extraction — 17–18 November

The project began with sample operational learning data in CSV and JSON, alongside an additional `DataForHuman` dataset. The initial data was reorganised under `data/small`, while a Python extractor was added under `tools/extract` ([fetcher](https://github.com/isaiahchan1405/COMP0016---Team-18/commit/3f5f1ea), [reorganisation](https://github.com/isaiahchan1405/COMP0016---Team-18/commit/8cf1ca7)).

The extractor requests the IFRC GO Ops Learning API in pages of 50, follows each response's `next` link, checks HTTP errors, and writes each result as a UTF-8 JSON Lines record. It reports progress and pauses between requests. A full snapshot of 20,054 records was committed under `data/big/ops_learning.jsonl` ([data snapshot](https://github.com/isaiahchan1405/COMP0016---Team-18/commit/de5c2b3)); the earlier root-level sample files were removed after the restructuring. A subsequent merge combined the extraction work with the separately uploaded dataset ([merge](https://github.com/isaiahchan1405/COMP0016---Team-18/commit/fc7f5be)). These numbers describe the committed snapshot, not necessarily the current API.

### Separating appeals and events — 22–24 November

The next work focused on the nested relationships in learning records. Scripts were added to extract unique appeals and replace embedded appeal objects in learning records with their IDs ([75fe711](https://github.com/isaiahchan1405/COMP0016---Team-18/commit/75fe711)). The ID conversion uses a temporary file before replacing its input, and its comments specify extracting appeal details first.

On 24 November, the data was reorganised into `learnings.jsonl`, `appeals.jsonl`, and `event_details.jsonl`, and an event extraction script was added ([7dbf619](https://github.com/isaiahchan1405/COMP0016---Team-18/commit/7dbf619)). The event extractor deduplicates nested event objects by ID. The repository README records 1,063 appeal records, 15 missing event details, and 1,030 unique events for that snapshot. The scripts capture the intended processing steps, though the final branch versions have path inconsistencies: `appeal_to_id.py` still refers to `ops_learning.jsonl`, while the committed file is `learnings.jsonl`; `fetch_appeal.py` writes to `test.jsonl` rather than `appeals.jsonl`. Those details should be reconciled before treating the scripts as a reproducible pipeline.

### SQLite representation — 24 November

A conversion script and generated SQLite database were added ([ba65393](https://github.com/isaiahchan1405/COMP0016---Team-18/commit/ba65393)). The script turns the JSON Lines snapshot into tables for events, countries, appeals, and learnings, with linking tables for event countries and validated learning organisations, sectors, and PER components. It stores multilingual learning text and adds indexes for appeal-to-event and learning-to-appeal relationships. This made the extracted data available in a relational form for queries rather than only as nested JSON.

## November–December 2026: PER labels and HumBERT experiments

### Lookup tables and model integration — 24 November

The `humbert` branch contains lookup CSVs for learning types, organisation types, sectors, and Preparedness for Effective Response (PER) components ([378ce7c](https://github.com/isaiahchan1405/COMP0016---Team-18/commit/378ce7c)). Their documentation explains that GO's component database IDs are not always the same as the human-facing PER component numbers; consumers should join using the ID and display the component code. The lookup documentation records the GO API sources and a 24 November retrieval date.

Model exploration initially added scripts for a similarly named HuBERT model ([4deece3](https://github.com/isaiahchan1405/COMP0016---Team-18/commit/4deece3)). A separate integration added a loader for the humanitarian language model `nlp-thedeep/humbert` and a small inference test ([f590214](https://github.com/isaiahchan1405/COMP0016---Team-18/commit/f590214), [24ea932](https://github.com/isaiahchan1405/COMP0016---Team-18/commit/24ea932)). That integration was merged into the line of work containing the lookup tables ([2398421](https://github.com/isaiahchan1405/COMP0016---Team-18/commit/2398421)). The unrelated HuBERT download and loading scripts were subsequently removed on the `humbert` branch and in the later experimental line ([3c93121](https://github.com/isaiahchan1405/COMP0016---Team-18/commit/3c93121), [e59d6e6](https://github.com/isaiahchan1405/COMP0016---Team-18/commit/e59d6e6)). These changes are on branches of the first repository, not its `main` branch.

### Fine-tuning a multi-label classifier — 1 December

The `isaiah-playground` branch added `models/tag_learnings.py` and committed split, prediction, and metrics files ([caf8ad2](https://github.com/isaiahchan1405/COMP0016---Team-18/commit/caf8ad2)). The script fine-tunes HumBERT to predict validated PER components from learning text as a multi-label classification task. It prefers validated English text and falls back to other available text fields.

The implementation groups records by appeal before assigning approximately 70% of appeals to training, 10% to validation, and 20% to a held-out reserve. Grouping is intended to reduce leakage from similar learnings belonging to the same appeal. It uses weighted binary cross-entropy to give rare components more influence, tunes per-component thresholds on validation data when support permits, and selects a checkpoint using validation macro-F1. At prediction time, it keeps the highest-scoring tag even if no score crosses its threshold. Outputs include predicted and validated tags, split membership, and aggregate and per-component reserve metrics; model weights are ignored by Git.

The committed metrics report 14,086 training rows, 2,073 validation rows, and 3,895 reserve rows. A baseline metrics file is also committed. These are saved experimental results, not independent verification of a deployed system. The later evaluation README notes that reserve record ID 2410 appears twice and is counted twice, which matters when interpreting the reported scores.

### Re-evaluating saved predictions — 15 December

The `evaluation` branch builds on the playground work with a standalone evaluation script and unit tests ([5b84d05](https://github.com/isaiahchan1405/COMP0016---Team-18/commit/5b84d05)). It evaluates saved predictions without loading or retraining the model, checks for overlapping split IDs, missing or conflicting predictions, incorrect reserve labels, and invalid tags, and reports top-one accuracy, exact match, micro precision/recall/F1, macro-F1, and per-component counts and scores. It explicitly reports duplicate rows and accepts identical duplicate predictions when their counts match the split. Tests cover multi-label scoring, missing and duplicate predictions, wrong split membership, and the documented duplicate case. The README provides commands for running the tests and writing a JSON report.
