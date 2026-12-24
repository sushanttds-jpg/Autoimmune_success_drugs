# Autoimmune Medicine Success Rates (first version)

[![CI](https://github.com/sushanttds-jpg/Autoimmune_success_drugs/actions/workflows/ci.yml/badge.svg)](https://github.com/sushanttds-jpg/Autoimmune_success_drugs/actions)

My first version of a six-panel Matplotlib chart comparing reported success rates of 20 medicines used for autoimmune conditions, grouped by drug class (DMARDs, biologics, JAK inhibitors, corticosteroids, immunosuppressants, antimalarials).

> The cleaner, maintained version is [autoimmune_medicine_and_successrate](https://github.com/sushanttds-jpg/autoimmune_medicine_and_successrate). It uses the same 20 medicines and figures. This repo is kept as the earlier draft.

![Drug success rate charts](assets/drug_response_chart.png)

## What it shows

1. Success rate of each medicine
2. Medicines sorted by success rate
3. Share of medicines in each drug class (pie)
4. Spread of success rates within each class (box plot)
5. How many medicines fall at each success rate (histogram)
6. Average success rate per class

## About the data

The success rates are approximate figures typed into the script for practice. They are not from one cited clinical source, they mix different conditions and different trial definitions of "success", and they should not be used for any medical decision.

## How to run

```bash
pip install -r requirements.txt
python autoimmune_drugs.py
```

The chart opens in a window and is saved to `assets/drug_response_chart.png`.

## What I practised

Grouping data with `defaultdict`, and laying out several Matplotlib chart types (bar, line, pie, box, histogram) in one figure with `subplot`.
