# ArxivKitError

Defines errors that can be returned from `ArxivKit` APIs.

``` swift
public enum ArxivKitError
```

## Inheritance

`Error`

## Enumeration Cases

### `invalidRequest`

Returned if `ArxivReqeust` URL cannot be constructed.

``` swift
case invalidRequest
```

> 

### `taskCanceled`

Returned when`ArxivFetchTask` is explicitly canceled.

``` swift
case taskCanceled
```

### `parsingCanceled`

Returned when`ArxivParser` is explicitly aborted.

``` swift
case parsingCanceled
```

### `urlDomainError`

Any neworking-related error that caused failure of a fetch task.
Provided argument is from [NSURLErrorDomain](https:​//developer.apple.com/documentation/foundation/nsurlerrordomain).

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
Provided argument has a codes  from [XMLParser.ErrorCode](https:​//developer.apple.com/documentation/foundation/xmlparser/errorcode)

``` swift
case parseError(: Error)
```

### `validationError`

Returned when XML parser reports a validation error.
Provided argument has a codes  from [XMLParser.ErrorCode](https:​//developer.apple.com/documentation/foundation/xmlparser/errorcode)

``` swift
case validationError(: Error)
```
