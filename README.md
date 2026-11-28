# nsw-planning-compliance-engine (small public extract)

A small extract from a larger, private NSW planning-data system. **The full system, its data and its apps are not in this repository.** What is here is a handful of self-contained modules that show how the system is built to fail closed: a value that cannot be shown to come from the source is held back, not guessed.

Built and maintained by one person. Deployed, with no paying customers.

## What is in it

| Module | What it does | Tests here |
|---|---|---|
| `services/extracted_data_integrity.py` | Generic checks for any table of values extracted from source text: a value that is not in the source sentence, or two contradictory values for the same thing. | Yes |
| `services/address_identity.py` | A gate for the NSW Planning Portal's fuzzy address search: a result for a different street or number is rejected instead of being treated as the requested parcel. | Yes |
| `services/geometry_checks.py` | Entry checks for coordinates and units (for example a latitude/longitude pair fed in the wrong way round). Returns `None` when plausible, otherwise a short reason. | No |
| `services/arcgis_client.py` | A shared client for government ArcGIS REST endpoints, with retry and a circuit breaker. | No |
| `services/nsw_planning_api.py` | An async client for NSW Planning Portal APIs. | No |
| `services/clause_number_cleaner.py` | Fixes PDF-extraction artefacts in clause numbers. | No |

## Run the tests

```
pip install -r requirements.txt
python -m pytest
```

24 tests collected on 2026-11-29. The modules marked "No" above have no tests in this repository.

## What this is not

- Not legal or planning advice, and not a statement that any development complies with any rule.
- No accuracy figure is claimed for anything here.
- No data is included: no extracted planning rules, council documents or credentials.

## Related public repositories

- [proof-layer](https://github.com/lmcdo/proof-layer): checks that a number an AI took from a document is on the cited page.
- [truth-ratchet](https://github.com/lmcdo/truth-ratchet): an executable data-quality ledger.
- [ndis-amendment-log](https://github.com/lmcdo/ndis-amendment-log): a public, hash-chained record of NDIS amendments.

The live app is at https://verify.plotdetect.com.au.

## Licence

Apache-2.0. Copyright 2026 Lawrence McDonell.
