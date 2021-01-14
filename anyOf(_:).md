# anyOf(\_:)

Returns a query for retrieving the articles matching **ANY** of the provided subqueries.

``` swift
public func anyOf(_ content: () -> ArxivQueryList) -> ArxivQuery
```

## Parameters

  - firstQuery: The first subquery.
  - otherQueries: Additional optional subqueries.
