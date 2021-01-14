# submitted(in:)

Returns a query for retrieving the articles whose first version was published in provided interval.

``` swift
public func submitted(in interval: DateInterval) -> ArxivQuery
```

## Parameters

  - interval: Desired date interval.

# submitted(in:)

Returns a query for retrieving the articles whose most recent version was published in provided interval.

``` swift
public func submitted(in period: PastPeriodFromNow) -> ArxivQuery
```

## Parameters

  - interval: Desired date interval.
