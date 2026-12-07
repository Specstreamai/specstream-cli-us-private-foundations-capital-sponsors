# US Private Foundations Capital Sponsors CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US Private Fund and Capital Sponsor v2 Directory** (256,342 total rows across US SEC private fund, foundation, and capital sponsor lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
python3 cli.py --catalog-search "verified" --limit 5
```

Search live slices without an API key via `https://api.specstream.ai/v1/data/lists/slices/search?family=us-private-fund-v2-lists&limit=10`, or query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "US Private Foundations Capital Sponsors"
```

## Sample Schema

Columns: `entity_name`, `capital_category`, `focus_label`, `sponsor_name`, `location_label`, `domicile_label`, `assets_display`, `service_provider`, `source_url`

## Full Dataset and Pricing Guide

* Buyable CSV slice: https://specstream.ai/data/us-private-fund-v2-lists/private-foundation-under-10m
* Browse the complete family catalog: https://specstream.ai/data/us-private-fund-v2-lists
* Pricing comparison (Private Fund Custodian Data Preqin Alternative 2026): https://specstream.ai/private-fund-custodian-data-preqin-alternative-2026.md
* All buyable datasets (52.49M+ CSV and Excel lists across 282+ families): https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
