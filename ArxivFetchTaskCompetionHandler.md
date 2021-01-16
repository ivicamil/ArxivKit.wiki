# ArxivFetchTaskCompetionHandler

Fetch task completion handler.

``` swift
public typealias ArxivFetchTaskCompetionHandler = (Result<ArxivResponse, Error>) -> ()
```

The completion handler takes a single `Result` argument, which is either a succesfuly
parsed `ArxivResponse` or an error,  if one occurs.
The error is either `ArxivURLError`, `ArxivServerError`, `ArxivParserError` or `ArxivAPIError`.
