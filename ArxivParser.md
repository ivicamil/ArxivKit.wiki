# ArxivParser

A parser for arXiv API atom feed.

``` swift
public final class ArxivParser
```

## Nested Type Aliases

### `CompetionHandler`

``` swift
public typealias CompetionHandler = (Result<ArxivResponse, ArxivKitError>) -> ()
```

## Initializers

### `init()`

Creates a parser.

``` swift
public init()
```

## Methods

### `parse(responseData:completion:)`

Parses provided response data into `ArxivResponse`.

``` swift
func parse(responseData: Data, completion: @escaping CompetionHandler)
```

The completion handler takes a single `Result` argument, which is either a succesfuly
parsed `ArxivResponse`, or an `ArxivKitError`, if one occurs.

#### Parameters

  - responseData: Raw data of arXiv API response.
  - completion: A function to be called after the parsing finishes.

### `abort()`

Aborts parsing.

``` swift
func abort()
```

After parsing is aborted, completion handler provided to `parse(responseData:completion:)`
is called with `.failure(ArxivKitError.parsingCanceled)`.
