# ArxivFetchTask

A task used for fetching and parsing given `ArxivRequest`.

``` swift
public final class ArxivFetchTask
```

Instances of the class are created indirectly, by `ArxivSession` object,
which retains created tasks and releases them upon completion.

## Properties

### `request`

Returns request used for creating the task.

``` swift
let request: ArxivRequest
```

## Methods

### `run()`

Runs the task.

``` swift
public func run()
```

### `cancel()`

Cancels the task.

``` swift
public func cancel()
```

After the task is canceled, its completion handler
is called with `.failure(ArxivKitError.taskCanceled)`.
