# Provider contract

Provider test projects reference this library and run the inherited xUnit tests. The library itself is not a test project.

An `Ok` result from `GetAsync` always carries a non-null versioned document and a non-null document inside it. A provider must return a non-`Ok` result if it cannot read or deserialize the document; it must never return `Ok` with a missing value.

Run `dotnet test packages/dotnet/Atlas.Data.Tests` from the repository root. The MongoDB run uses `ATLAS_TEST_MONGODB_URI` first, then `MONGODB_URI`; without either, xUnit reports the MongoDB tests as skipped. Use a disposable replica set (for example, MongoDB started with `--replSet rs0` and initialized with `rs.initiate()`), and an account allowed to create and drop the isolated test databases.

Never run these tests with an application URI that points to a shared or production cluster. Set `ATLAS_TEST_MONGODB_URI` to a disposable server, or unset both variables to skip MongoDB.
