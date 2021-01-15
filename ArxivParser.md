# ArxivParser

A parser for arXiv API atom feed.

``` swift
public final class ArxivParser
```

## Initializers

### `init()`

Creates a parser.

``` swift
public init()
```

## Methods

### `parse(responseData:)`

Parses provided response data into `ArxivResponse`.

``` swift
func parse(responseData: Data) throws -> ArxivResponse
```

#### Parameters

  - responseData: Raw data of arXiv API response.

#### Throws

Throws  `ArxivKitError.parseError(_)`, `ArxivKitError.validationError(_)` or `ArxivKitError.unexpectedParseError`.
