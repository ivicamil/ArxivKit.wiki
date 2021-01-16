# ArxivQueryBuilder

A custom parameter attribute that constructs query list from closures.

``` swift
@_functionBuilder public struct ArxivQueryBuilder
```

## Methods

### `buildExpression(_:)`

``` swift
public static func buildExpression(_ query: ArxivQuery) -> [ArxivQuery]
```

### `buildExpression(_:)`

``` swift
public static func buildExpression<S: Sequence>(_ queries: S) -> [ArxivQuery] where S.Element == ArxivQuery
```

### `buildBlock(_:)`

``` swift
public static func buildBlock(_ queries: [ArxivQuery]) -> [ArxivQuery]
```

### `buildLimitedAvailability(_:)`

``` swift
public static func buildLimitedAvailability(_ queries: [ArxivQuery]) -> [ArxivQuery]
```

### `buildArray(_:)`

``` swift
public static func buildArray(_ queries: [[ArxivQuery]]) -> [ArxivQuery]
```

### `buildOptional(_:)`

``` swift
public static func buildOptional(_ maybeQuery: [ArxivQuery]?) -> [ArxivQuery]
```

### `buildEither(first:)`

``` swift
public static func buildEither(first queries: [ArxivQuery]) -> [ArxivQuery]
```

### `buildEither(second:)`

``` swift
public static func buildEither(second queries: [ArxivQuery]) -> [ArxivQuery]
```
