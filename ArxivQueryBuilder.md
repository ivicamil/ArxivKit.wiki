# ArxivQueryBuilder

A custom parameter attribute that constructs query list from closures.

``` swift
@_functionBuilder public struct ArxivQueryBuilder
```

## Methods

### `buildBlock(_:_:)`

``` swift
public static func buildBlock(_ first: ArxivQuery, _ tail: ArxivQuery) -> ArxivQueryList
```
