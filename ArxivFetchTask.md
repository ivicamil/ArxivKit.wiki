# ArxivFetchTask

A task used for fetching and parsing articles specified by `ArxivRequest`.

``` swift
public final class ArxivFetchTask
```

Instances of the class are created indirectly, by `ArxivSession` object.
The session retains created tasks and releases them upon completion.

## Properties

### `request`

Returns request specifying articles to be fetched by the task.

``` swift
let request: ArxivRequest
```

## Methods

### `run(delay:)`

Runs the task.

``` swift
public func run(delay: Double = 0.0)
```

Default value of the delay is 0 seconds. Provided negative values are ignorred. If multiple tasks are programatically run in a raw,
a 3 seconds delay between the tasks is recomended by [arxiv API manual](https://arxiv.org/help/api/user-manual).

#### Parameters

  - delay: Minimal number of seconds before the task starts.

### `cancel()`

Cancels the task.

``` swift
public func cancel()
```

After the task is canceled, its completion handler
is called with `.failure(ArxivKitError.taskCanceled)`.
