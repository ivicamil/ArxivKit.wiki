# ArxivSession

`ArxivSession`enapsulates network communication and keeps track of individual fetch tasks.

``` swift
public final class ArxivSession
```

Due to internal implementation details, It is more efficient to reuse a single session instance for all requests inside the app or command line tool.
Currently, only  `ArxivSession.default` instance is available. Future `ArxivKit` versions may include configurable initialisers.
Construct and retain a session object by calling its constructor:

``` swift
let session = ArxivSession.default
```

## Properties

### `` `default` ``

Returnes a preconfigured arxive session object.

``` swift
var `default`
```

## Methods

### `fethTask(with:completion:)`

Returns an `ArxiveFetchTask` for provided request.

``` swift
public func fethTask(with request: ArxivRequest, completion: @escaping (Result<ArxivResponse, ArxivKitError>) -> ()) -> ArxivFetchTask
```

The completion handler takes a single `Result` argument, which is either a succesfuly
parsed response, or an error if one occurs.

Created task is retained by the session and released upon completion.

#### Parameters

  - request: An `ArxivRequest` value.
  - completion: A function to be called after the task finishes.
