# ArxivFetchTask

A task used for fetching and parsing articles specified by `ArxivRequest`.

``` swift
public final class ArxivFetchTask
```

Instances of the class are created indirectly, by `ArxivSession` object.
The session retains created tasks and releases them upon completion.

## Nested Type Aliases

### `CompetionHandler`

``` swift
public typealias CompetionHandler = (Result<ArxivResponse, ArxivKitError>) -> ()
```

## Properties

### `request`

Returns request specifying articles to be fetched by the task.

``` swift
let request: ArxivRequest
```

## Methods

### `run()`

Runs the task.

``` swift
public func run()
```

> 

### `cancel()`

Cancels the task.

``` swift
public func cancel()
```

After the task is canceled, its completion handler
is called with `.failure(ArxivKitError.taskCanceled)`.
