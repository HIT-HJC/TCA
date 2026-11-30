# TCA data archive

This archive accompanies `TCA_Software.zip`. Extract both archives into the same
directory, preserving all relative paths. Run the checks from that common root:

```bash
sha256sum -c SHA256SUMS
sha256sum -c data/SHA256SUMS
```

## Frozen training inputs

- `data/tau2_train.parquet`: 92 tasks (66 retail and 26 airline).
- `data/tau2_dev.parquet`: 12 tasks (8 retail and 4 airline).
- `data/metadata.json`: split seed and task counts.

The split seed is `20260608`. The original parquet bytes and hashes are retained;
see `PROVENANCE.md` in the companion software archive. Official benchmark test
tasks are not included in these training/development splits.

## Benchmark environment state

The following JSON files are needed by the unchanged environment loaders in the
software archive:

- `framework/verl/tools/taubench_airline/data/flights.json`
- `framework/verl/tools/taubench_airline/data/reservations.json`
- `framework/verl/tools/taubench_airline/data/users.json`
- `framework/verl/tools/taubench_retail/data/orders.json`
- `framework/verl/tools/taubench_retail/data/products.json`
- `framework/verl/tools/taubench_retail/data/users.json`

Customer names, addresses, and `example.com` emails are benchmark scenario
records. They are preserved because environment behavior and task references
depend on them. Upstream attribution and license notices are retained in the
companion software archive.

All nine original data files are byte-for-byte unchanged. `data/SHA256SUMS`
also covers this README, with paths relative to the common extraction root.
