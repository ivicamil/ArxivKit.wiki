# all(\_:)

Returns a new query for retrieving the articles matching **ALL** of the provided subqueries.

``` swift
public func all(_ content: () -> ArxivQueryList) -> ArxivQuery
```

## Parameters

  - firstQuery: The first subquery.
  - otherQueries: Additional optional subqueries.
