# ArxivSession

Enapsulates network communication and keeps track of individual fetch tasks.

``` swift
public final class ArxivSession
```

It is strongly recomended to reuse a single session instance for multiple related tasks
or even a single instance for the entire app or command line tool.

> 

## Initializers

### `init(urlSessionConfiguration:)`

Creates a session using provided configuration.

``` swift
public init(urlSessionConfiguration: URLSessionConfiguration = .default)
```

If no configuration is provided, `URLSessionConfiguration.default` is used.

> 

## Methods

### `fethTask(with:completion:)`

Returns a task for fetching and parsing articles specified by provided request.

``` swift
public func fethTask(with request: ArxivRequest, completion: @escaping (Result<ArxivResponse, ArxivKitError>) -> ()) -> ArxivFetchTask
```

The completion handler takes a single `Result` argument, which is either a succesfuly
parsed `ArxivResponse`, or an `ArxivKitError`, if one occurs.

> 

#### Parameters

  - request: An `ArxivRequest` value that specifies the articles to be fetched by the task.
  - completion: A function to be called after the task finishes.
