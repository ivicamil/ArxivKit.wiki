# lastUpdated(in:)

Returns a query for retrieving the articles whose most recent version was published in provided interval.

``` swift
public func lastUpdated(in interval: DateInterval) -> ArxivQuery
```

## Parameters

  - interval: Desired date interval.

# lastUpdated(in:)

Returns a query for retrieving the articles whose most recent version was published in provided time period.

``` swift
public func lastUpdated(in period: PastPeriodFromNow) -> ArxivQuery
```

## Parameters

  - period: Desired time period.
