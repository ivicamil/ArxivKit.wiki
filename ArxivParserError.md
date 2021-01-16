# ArxivParserError

An `ArxivParser` error.

``` swift
public enum ArxivParserError
```

## Inheritance

`Error`

## Enumeration Cases

### `parseError`

Thrown when XML parser reports a parsing error.
The associated value is an [XMLParser](https:​//developer.apple.com/documentation/foundation/xmlparser) error.

``` swift
case parseError(: Error)
```

### `validationError`

Thrown when XML parser reports a validation error.
The associated value is an [XMLParser](https:​//developer.apple.com/documentation/foundation/xmlparser) error.

``` swift
case validationError(: Error)
```

### `unexpectedParseError`

Another parsing error.

``` swift
case unexpectedParseError
```
