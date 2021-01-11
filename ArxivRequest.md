# ArxivRequest

A full sppecification of an arXiv API request.

``` swift
public struct ArxivRequest
```

## Initializers

### `init(scope:_:)`

Creates a request for retrieving the articles matching provided query and belonging to optionally provided ID list.

``` swift
public init(scope: SearchScope = .anyArticle, _ query: ArxivQuery)
```

If `specificArticles(idList:)` scope is provided, only the articles with specified IDs will be matched againt the `query`.

To retrieve a specific version of an article, end the corresponding ID with `vN` suffix where `N` is the desired version number. If an identifier without the suffix is provided,
the most recent version will be retrieved. `ArxivEntry` type has properties for getting the version versioned IDs of the corresponing article.

For detailed explanation of arXiv identifiers see [arXiv help](https://arxiv.org/help/arxiv_identifier).

> 

#### Parameters

  - scope: Search scope for matching the query. Default value is `.anyArticle`
  - query: A specification of search criteria for the request.

### `init(idList:)`

Creates a request for retrieving the articles specified by provided IDs.

``` swift
public init(idList: [String])
```

To retrieve a specific version of an article, end the corresponding ID with `vN` suffix where `N` is the desired version number. If an identifier without the suffix is provided,
the most recent version will be retrieved. `ArxivEntry` type has properties for getting the version and versioned IDs of the corresponing article.

For detailed explanation of arXiv identifiers see [arXiv help](https://arxiv.org/help/arxiv_identifier).

#### Parameters

  - idList: A list of arXiv article IDs.

## Properties

### `query`

Returns a query used for  the request or `nil` if the request consists of `idList` only.

``` swift
let query: ArxivQuery?
```

### `idList`

Returns an array od article ids. If the array is non-empty, qyery matching is limmited to specified articles.

``` swift
var idList: [String]
```

### `startIndex`

Returns zero-based index of the first article in the response. Set using `startIndex(_)` method.
Default value is `0`.

``` swift
var startIndex: Int
```

The index can be used to implement paging. For example, if `itemsPerPage` is 20, the first page is with `startIndex == 0` ,
the second with `startIndex == 20`, the third with `startIndex == 60` etc.

`ArxivReponse` values can be used for getting various page indicies for given response.

### `itemsPerPage`

Returns maximum number of articles to be returned from a single API call. Set using `itemsPerPage(_)` method. Default value is 50.

``` swift
var itemsPerPage: Int
```

### `sortingCriterion`

Returns sorting criterion for returned articles. Set using `sortedBy(_)` method. Default value is `.lastUpdatedDate`.

``` swift
var sortingCriterion: SortingCriterion
```

### `sortingOrder`

Returns sorting order for returned articles. Set using `sortingOrder(_)` method. Default value is `.descending`.

``` swift
var sortingOrder: SortingOrder
```

### `url`

A URL for making arXiv API calls specified by the request or `nil` if the request is not valid.

``` swift
var url: URL?
```

## Methods

### `fetch(using:delay:completion:)`

Returns and runs a task for fetching and parsing articles described by the request, by using provided session.

``` swift
@discardableResult func fetch(using session: ArxivSession, delay: Double = 0, completion: @escaping (Result<ArxivResponse, ArxivKitError>) -> ()) -> ArxivFetchTask
```

The completion handler takes a single `Result` argument, which is either a succesfuly
parsed `ArxivResponse`, or an `ArxivKitError`, if one occurs.

Default value of the delay is 0 seconds. Provided negative values are ignorred. If multiple tasks are programatically run in a raw,
a 3 seconds delay between the tasks is recomended by [arxiv API manual](https://arxiv.org/help/api/user-manual).

> 

#### Parameters

  - session: An `ArxivSession` object used for creating and running the task.
  - completion: A function to be called after the task finishes.
  - delay: Minimal number of seconds before the task starts.

### `sortedBy(_:)`

Returns a new request specifying sorting criterion for returned articles.

``` swift
func sortedBy(_ sortingCriterion: SortingCriterion) -> ArxivRequest
```

#### Parameters

  - sortCriterion: A sorting criterion.

### `sortingOrder(_:)`

Returns a new request specifying sorting order for returned articles.

``` swift
func sortingOrder(_ sortingOrder: SortingOrder) -> ArxivRequest
```

#### Parameters

  - sortingOrder: A sorting order.

### `startIndex(_:)`

Returns a new request specifying zero-based index of the first article in the response..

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
ArxivQuery.term("electron", in: .any)
    .makeRequest()
    .startIndex(6000)
    .itemsPerPage(8000)
```

Large result sets put considerable load on the server and also take a long time to render.
We recommend to refine queries which return more than 1,000 results, or at least request smaller slices.
For bulk metadata harvesting or set information, etc., the OAI-PMH interface is more suitable.
A request with `itemsPerPage` \> 30,000 will result in an HTTP 400 error code with appropriate explanation.
A request for 30000 results will typically take a little over 2 minutes to return a response of over 15MB.
Requests for fewer results are much faster and correspondingly smaller.

#### Parameters

  - i: Start index of the request.

### `itemsPerPage(_:)`

Returns a new request specifying maximum number of articles to be returned from a single API call.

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
ArxivQuery.term("electron", in: .any)
    .makeRequest()
    .startIndex(6000)
    .itemsPerPage(8000)
```

Large result sets put considerable load on the server and also take a long time to render.
We recommend to refine queries which return more than 1,000 results, or at least request smaller slices.
For bulk metadata harvesting or set information, etc., the OAI-PMH interface is more suitable.
A request with `itemsPerPage > 30000` will result in an `HTTP 400` error code with appropriate explanation.
A request for `30000` results will typically take a little over 2 minutes to return a response of over 15MB.
Requests for fewer results are much faster and correspondingly smaller.

#### Parameters

  - n: Maximum number of articles per response.
