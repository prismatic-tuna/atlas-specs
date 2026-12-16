# Tenant-write fence micro-benchmark

Set `ATLAS_TEST_MONGODB_URI` to a disposable Mongo replica set. The benchmark creates isolated databases and drops them on exit. It times 4,000 conditional replacements on one tenant after warm-up, at one and eight concurrent writers, with one record per writer. It aborts on any failed write.

```sh
dotnet run -c Release --project scripts/tenant-fence-bench
```

For fence-off numbers, run the same benchmark against a checkout of pre-fence main (`b624180`) using `AtlasDataSource=/absolute/path/to/baseline/packages/dotnet`. Clean the benchmark project between runs so its build does not reuse references from the other checkout. Fence-off is a historical baseline, not a runtime bypass. The comparison includes the cost of moving direct Mongo writes into transactions and does not predict production or multi-node throughput.
