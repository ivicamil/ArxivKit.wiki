# URLSession Extension Methods

Convenience methods for creating URL data tasks for arXiv requests.

``` swift
public extension URLSession
```

## Methods

### `fetchTask(with:completion:)`

Returns a task for fetching and parsing articles specified by provided request.

``` swift
public func fetchTask(with request: ArxivRequest, completion: @escaping ArxivFetchTaskCompetionHandler) -> URLSessionDataTask
```

The completion handler takes a single `Result` argument, which is either a succesfuly
parsed `ArxivResponse` or an error,  if one occurs.
The error is either `ArxivURLError`, `ArxivServerError`, `ArxivParserError` or `ArxivAPIError`.

If multiple tasks are programatically run in a raw,
a 3 seconds delay between the tasks is recomended by [arxiv API manual](https://arxiv.org/help/api/user-manual).

> 

#### Parameters

  - request: An `ArxivRequest` value that specifies the articles to be fetched by the task.
  - completion: A function to be called after the task finishes.

### `fetchTask(with:assignResultTo:on:)`

Returns a task for fetching and parsing articles specified by provided request.

``` swift
public func fetchTask<Root>(with request: ArxivRequest, assignResultTo keyPath: ArxivFetchResultKeypath<Root>, on object: Root) -> URLSessionDataTask
```

When the task completes, a result is assigned to property indicated by`keyPath` on the provided object.

The  result is either a succesfuly
parsed `ArxivResponse` or an error,  if one occurs.
The error is either `ArxivURLError`, `ArxivServerError`, `ArxivParserError` or `ArxivAPIError`.

If multiple tasks are programatically run in a raw,
a 3 seconds delay between the tasks is recomended by [arxiv API manual](https://arxiv.org/help/api/user-manual).

> 

#### Parameters

  - request: An `ArxivRequest` value that specifies the articles to be fetched by the task.
  - keyPath: A key path that indicates the property to assign.
  - object: The object that contains the property.
