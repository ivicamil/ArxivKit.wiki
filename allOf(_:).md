# allOf(\_:)

Returns a new query for retrieving the articles matching **ALL** of the provided subqueries.

``` swift
public func allOf(_ content: () -> ArxivQueryList) -> ArxivQuery
```

## Parameters

  - firstQuery: The first subquery.
  - otherQueries: Additional optional subqueries.
