# all(\_:)

Returns a new query for retrieving the articles matching **ALL** of the provided subqueries.

``` swift
public func all(_ queries: () -> [ArxivQuery]) -> ArxivQuery
```

## Parameters

  - queries: A query builder that creates list of subqueries of `all`.
