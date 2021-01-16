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

`ArxivParserError` or `ArxivAPIError`.

### `parse(_:)`

Parses provided `URLSessionDataTask` result into `ArxivResponse`.

``` swift
func parse(_ result: (data: Data, response: URLResponse)) throws -> ArxivResponse
```

This is a convenience method that can be used to process `URLSession.DataTaskPublisher` result.

#### Parameters

  - result: A tuple containing `URLSessionDataTask` data and URL response.

#### Throws

`ArxivServerError`, `ArxivParserError` or `ArxivAPIError`.
