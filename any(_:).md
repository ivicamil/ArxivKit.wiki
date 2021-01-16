# any(\_:)

Returns a query for retrieving the articles matching **ANY** of the provided subqueries.

``` swift
public func any(_ queries: () -> [ArxivQuery]) -> ArxivQuery
```

## Parameters

  - queries: A query builder that creates list of subqueries oaf `any`.
