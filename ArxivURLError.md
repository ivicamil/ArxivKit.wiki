# ArxivURLError

A URL error that can be passed to arXiv fetch task completion handler.

``` swift
public enum ArxivURLError
```

## Inheritance

`Error`

## Enumeration Cases

### `urlError`

`URLSessionDataTask` error.
The associated value is an [URLError](https:​//developer.apple.com/documentation/foundation/urlerror).

``` swift
case urlError(: Error)
```

### `unexpectedURLError`

Returned when a `URLSessionDataTask` completion handler
returns no error and returns a succesful HTTP response, but no data.

``` swift
case unexpectedURLError
```

This should never happen, but it is included to guard against crashes in corner cases,
