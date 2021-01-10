# ArxivKitError

`ArxivKit` error.

``` swift
public enum ArxivKitError
```

## Inheritance

`Error`

## Enumeration Cases

### `invalidRequest`

Returned if `ArxivReqeust` URL can not be constructed.

``` swift
case invalidRequest
```

This error should never occur, but it is included as `Error` rather than precondition for future comptaibility.

### `taskCanceled`

Returned when`ArxivFetchTask` is explicitely canceled.

``` swift
case taskCanceled
```

### `parsingCanceled`

Returned when`ArxivParser` is explicitely aborted.

``` swift
case parsingCanceled
```

### `urlDomainError`

Any URL related error. Provided argument is from [NSURLErrorDomain](https:​//developer.apple.com/documentation/foundation/nsurlerrordomain).

``` swift
case urlDomainError(: Error)
```

### `apiError`

A description of an error returned by arXiv API call.

``` swift
case apiError(: String)
```

### `parseError`

Returned when XML parser reports a parsing error.
Provided argument has a code listed in [XMLParser.ErrorCode](https:​//developer.apple.com/documentation/foundation/xmlparser/errorcode)

``` swift
case parseError(: Error)
```

### `validationError`

Returned when XML parser reports a validation error.
Provided argument has a code listed in [XMLParser.ErrorCode](https:​//developer.apple.com/documentation/foundation/xmlparser/errorcode)

``` swift
case validationError(: Error)
```

This error should never occur, but it is included as `Error` rather than precondition for future comptaibility.
