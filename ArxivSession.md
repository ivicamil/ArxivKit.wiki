# ArxivSession

Enapsulates network communication and keeps track of individual fetch tasks.

``` swift
public final class ArxivSession
```

It is strongly recomended to reuse a single session instance for multiple related tasks
or even a single instance for the entire app or command line tool.

> 

## Initializers

### `init(minimalDelayBetweenTasks:)`

Creates a session with specified minimal delay between the tasks.

``` swift
public init(minimalDelayBetweenTasks: TimeInterval = 0)
```

Default value of the delay is 0 seconds. Provided negative values are ignorred. If multiple tasks are programatically run in a raw,
a 3 seconds delay between the tasks is recomended by [arxiv API manual](https://arxiv.org/help/api/user-manual).

> 

#### Parameters

  - minimalDelayBetweenTasks: Minimal number of seconds to wait before running the next queued task.

## Properties

### `minimalDelayBetweenTasks`

Minimal number of seconds to wait before starting the next queued task.

``` swift
let minimalDelayBetweenTasks: TimeInterval
```

Default value of this property is `0`, which is suitable for cases where tasks are manualy triggered by users (e.g. in apps).
If multiple tasks are programatically run in a raw,
a 3 seconds delay between the tasks is recomended by [arxiv API manual](https://arxiv.org/help/api/user-manual).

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
