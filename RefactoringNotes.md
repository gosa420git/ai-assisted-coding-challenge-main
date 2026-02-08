## Refactoring Summary

The refactor focuses on enabling upsert semantics for exchange rates while preserving all existing GetRate behavior.

### What was changed
- Updated `IExchangeRateDataStore` documentation to explicitly require upsert behavior.
- Modified `InMemoryExchangeRateDataStore.SaveExchangeRatesAsync` to update an existing rate when the same (Date, CurrencyId, Source, Frequency) already exists.
- Updated `ExchangeRateRepository.AddRateToDictionaries` to replace differing rates instead of throwing an exception.
- Rate corrections are now treated as an expected scenario and logged at Information level.

### What was not changed
- GetRate / GetFxRate logic
- Pegged currency handling
- Cross-currency calculation logic
- Provider behavior

### Scope clarification

- Phase 2 (On-demand fetching) was not implemented because the behavior already existed and was verified through existing tests. The refactor ensures that newly fetched or corrected rates are now reliably persisted via upsert semantics.
- Phases 3 and 4 were intentionally not implemented, as they were marked optional in the plan and are not required to satisfy the core business requirements of the task.

### Project structure clarification

The refactor intentionally preserves the existing project structure.

The repository description outlines a reference structure, but the provided codebase already deviates from it in several places:
- `ExchangeRate.Tests` does not contain a `TestDoubles/` folder; the in-memory data store is implemented in `ExchangeRate.Api` and reused by integration tests.
- `ExchangeRateRepository` and `ExchangeRateProviderFactory` are located in the root of `ExchangeRate.Core`, without an explicit `Services` or `Repositories` folder.
- An `ExchangeRate.Api` project exists in the solution, although it is not listed in the reference structure.
- The `Interfaces/Providers` subfolder extends the described structure but does not violate it.

These differences were treated as part of the given baseline. No folder reorganization was performed, as structural changes were not required by the task and would represent unnecessary refactoring risk.


### Verification
- All tests executed using `dotnet test`
- Result: 38 passed, 1 skipped (expected)
