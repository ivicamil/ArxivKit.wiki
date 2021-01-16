# ArxivFetchResultKeypath

A keypath for storing fetch task results.

``` swift
public typealias ArxivFetchResultKeypath<Root> = ReferenceWritableKeyPath<Root, Result<ArxivResponse, Error>>
```

The  result is either a succesfuly
parsed `ArxivResponse` or an error,  if one occurs.
The error is either `ArxivURLError`, `ArxivServerError`, `ArxivParserError` or `ArxivAPIError`.
