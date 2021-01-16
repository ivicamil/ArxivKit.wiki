# ArxivRequest

A type providing specification of aXiv API request.

``` swift
public protocol ArxivRequest
```

## Requirements

### requestSpecification

Returns full specification of the request.

``` swift
var requestSpecification: ArxivRequestSpecification
```

Conformig types decide and document configuration of the returned specification.


## Properties

### `url`

Returns arXiv API URL for the request.

``` swift
var url: URL
```

## Methods

### `sorted(by:)`

Returns a new request changing the sorting criterion in `requestSpecification`.

``` swift
func sorted(by sortingCriterion: ArxivRequestSpecification.SortingCriterion) -> ArxivRequest
```

#### Parameters

  - sortCriterion: A sorting criterion.

### `sortingOrder(_:)`

Returns a new request changing the sorting order in `requestSpecification`.

``` swift
func sortingOrder(_ sortingOrder: ArxivRequestSpecification.SortingOrder) -> ArxivRequest
```

#### Parameters

  - sortingOrder: A sorting order.

### `startIndex(_:)`

Returns a new request changing the start index in `requestSpecification`.

``` swift
func startIndex(_ i: Int) -> ArxivRequest
```

Use to imlement paging. For example, if `itemsPerPage == 20`, the first page corresponds to `startIndex == 0`,
the second page to `startIndex == 40`, the third page to `startIndex == 60` etc.

`ArxivReponse` values can be used for getting various page indicies for given response.

From [arxiv API manual](https://arxiv.org/help/api/user-manual):

In cases where the API needs to be called multiple times in a row, we encourage you to play nice and incorporate a 3 second delay in your code.

Because of speed limitations in our implementation of the API,
the maximum number of results returned from a single call (`itemsPerPage`) is limited to 30000 in slices of at most 2000 at a time,
using the `itemsPerPage` and `startIndex` query parameters.

For example to retrieve matches 6001-8000:

``` 
term("electron", in: .any)
    .startIndex(6000)
    .itemsPerPage(8000)
```

Large result sets put considerable load on the server and also take a long time to render.
We recommend to refine queries which return more than 1,000 results, or at least request smaller slices.
For bulk metadata harvesting or set information, etc., the OAI-PMH interface is more suitable.
A request with `itemsPerPage` \> 30,000 will result in an HTTP 400 error code with appropriate explanation.
A request for 30000 results will typically take a little over 2 minutes to return a response of over 15MB.
Requests for fewer results are much faster and correspondingly smaller.

> 

#### Parameters

  - i: Start index of the request.

### `itemsPerPage(_:)`

Returns a new request changing the number of items per single response page in `requestSpecification`.

``` swift
func itemsPerPage(_ n: Int) -> ArxivRequest
```

From [arxiv API manual](https://arxiv.org/help/api/user-manual):

In cases where the API needs to be called multiple times in a row, we encourage you to play nice and incorporate a 3 second delay in your code.

Because of speed limitations in our implementation of the API,
the maximum number of results returned from a single call (`itemsPerPage`) is limited to 30000 in slices of at most 2000 at a time,
using the `itemsPerPage` and `startIndex` parameters.

For example to retrieve matches 6001-8000:

``` 
term("electron", in: .any)
    .startIndex(6000)
    .itemsPerPage(8000)
```

Large result sets put considerable load on the server and also take a long time to render.
We recommend to refine queries which return more than 1,000 results, or at least request smaller slices.
For bulk metadata harvesting or set information, etc., the OAI-PMH interface is more suitable.
A request with `itemsPerPage > 30000` will result in an `HTTP 400` error code with appropriate explanation.
A request for `30000` results will typically take a little over 2 minutes to return a response of over 15MB.
Requests for fewer results are much faster and correspondingly smaller.

> 

#### Parameters

  - n: Maximum number of articles per response.

### `fetchTask(using:completion:)`

Uses provided session to create and return a task described by the request.

``` swift
func fetchTask(using session: URLSession, completion: @escaping ArxivFetchTaskCompetionHandler) -> URLSessionDataTask
```

The completion handler takes a single `Result` argument, which is either a succesfuly
parsed `ArxivResponse` or an error,  if one occurs.
The error is either `ArxivURLError`, `ArxivServerError`, `ArxivParserError` or `ArxivAPIError`.

If multiple tasks are programatically run in a raw,
a 3 seconds delay between the tasks is recomended by [arxiv API manual](https://arxiv.org/help/api/user-manual).

> 

#### Parameters

  - session: An `URLSession` object used for creating and running the task.
  - completion: A function to be called after the task finishes.

### `fetch(using:completion:)`

Uses provided session to create and and run a task described by the request. Method returns the task after it starts running.

``` swift
@discardableResult func fetch(using session: URLSession, completion: @escaping ArxivFetchTaskCompetionHandler) -> URLSessionDataTask
```

The completion handler takes a single `Result` argument, which is either a succesfuly
parsed `ArxivResponse`, or an `ArxivKitError`, if one occurs.

If multiple tasks are programatically run in a raw,
a 3 seconds delay between the tasks is recomended by [arxiv API manual](https://arxiv.org/help/api/user-manual).

> 

#### Parameters

  - session: An `URLSession` object used for creating and running the task.
  - completion: A function to be called after the task finishes.

### `fetchTask(using:assignResultTo:on:)`

Uses provided session to create and return a task described by the request.

``` swift
func fetchTask<Root>(using session: URLSession, assignResultTo keyPath: ArxivFetchResultKeypath<Root>, on object: Root) -> URLSessionDataTask
```

When the task completes, a result is assigned to property indicated by`keyPath` on the provided object.

The  result is either a succesfuly
parsed `ArxivResponse` or an error,  if one occurs.
The error is either `ArxivURLError`, `ArxivServerError`, `ArxivParserError` or `ArxivAPIError`.

> 

#### Parameters

  - session: An `URLSession` object used for creating and running the task.
  - keyPath: A key path that indicates the property to assign.
  - object: The object that contains the property.

### `fetch(using:assignResultTo:on:)`

Uses provided session to create and and run a task described by the request. Method returns the task after it starts running.

``` swift
@discardableResult func fetch<Root>(using session: URLSession, assignResultTo keyPath: ArxivFetchResultKeypath<Root>, on object: Root) -> URLSessionDataTask
```

The  result is either a succesfuly
parsed `ArxivResponse` or an error,  if one occurs.
The error is either `ArxivURLError`, `ArxivServerError`, `ArxivParserError` or `ArxivAPIError`.

> 

#### Parameters

  - session: An `URLSession` object used for creating and running the task.
  - keyPath: A key path that indicates the property to assign.
  - object: The object that contains the property.

