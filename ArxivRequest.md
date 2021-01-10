# ArxivRequest

`ArxivRequest` is a full sppecification of an arXiv API request.

``` swift
public struct ArxivRequest
```

`ArxivRequest` is used for constructing `ArxivFetchTask`.

## Initializers

### `init(scope:_:)`

Creates a request for retrieving the articles matching the provided query and belonging to the optional ID list.

``` swift
public init(scope: SearchScope = .anyArticle, _ query: ArxivQuery)
```

If `articlesWithIDs([Strng])` scope is provided, only the articles with specified IDs will be matched againt the `query`.

To retrieve a specific version of an article, end the corresponding ID with`vN` suffix where `N` is the desired version number. If an identifier without the suffix is provided,
the most recent version will be retrieved. `ArxivEntry` type has a few  properties for getting the version and and different versioned IDs of the corresponing article.
For detailed explanation of arXiv identifiers refer to [this link](https://arxiv.org/help/arxiv_identifier).

A fluent alternative to using this initaliser is `makeRequest(scope ArxivRequest.SearchScope)` method on `ArxivQuery`.

#### Parameters

  - scope: Search scope for matching the query. Default value is `.anyArticle`
  - query: An `ArxivQuery` value.

### `init(idList:)`

Creates a request for retrieving the articles specified by provided IDs.

``` swift
public init(idList: [String])
```

To retrieve a specific version of an article, end the corresponding ID with`vN` suffix where `N` is the desired version number. If an identifier without the suffix is provided,
the most recent version will be retrieved. `ArxivEntry` type has a few  properties for getting the version and and different versioned IDs of the corresponing article.
For detailed explanation of arXiv identifiers refer to [this link](https://arxiv.org/help/arxiv_identifier).

#### Parameters

  - idList: A list of arXiv article IDs.

## Properties

### `query`

Returns a query used for constucting the request or `nil` if the request consists of `idList` only.

``` swift
let query: ArxivQuery?
```

### `idList`

Returns a list od article ids. If the list is non-empty, the search will be limmited to the provided articles.

``` swift
var idList: [String]
```

### `startIndex`

Returns zero-based index in the list of all the articles matching the `query` and belonging to `idList`,
of the first article returned by the API call made with the request. It is set by `startIndex(Int)` method.

``` swift
var startIndex: Int = 0
```

It can be used to imlement paging. For example, if `itemsPerPage` is 20, the first page corresponds to `startIndex` 0,
the second page to `startIndex` 20, the third page to `startIndex` 60 etc.
`ArxivReponse` values can be used for getting various page indicies for given response.

### `itemsPerPage`

Returns maximum number of articles to be returned from a single API call set by `itemsPerPage(Int)` method. Default value is 50.

``` swift
var itemsPerPage: Int
```

### `sortingCriterion`

Returns sorting criterion for returned articles set by `sortedBy(SortingCriterion)` method. Default value is `.lastUpdatedDate`.

``` swift
var sortingCriterion: SortingCriterion
```

### `sortingOrder`

Returns sorting order for returned articles set by `sortingOrder(SortingOrder)` method. Default value is `.descending`.

``` swift
var sortingOrder: SortingOrder
```

### `url`

The url for making an arXiv API call specified by the request or `nil` if the request is not valid.

``` swift
var url: URL?
```

## Methods

### `fetch(using:completion:)`

Returns and runs an `ArxiveFetchTask` using provided session.

``` swift
@discardableResult func fetch(using session: ArxivSession, completion: @escaping (Result<ArxivResponse, ArxivKitError>) -> ()) -> ArxivFetchTask
```

The completion handler takes a single `Result` argument, which is either a succesfuly
parsed response, or an error if one occurs.

Created task is retained by the session and released upon completion.

#### Parameters

  - session: An `ArxivSession` object used for creating and running the task.
  - completion: A function to be called after the task finishes.

### `sortedBy(_:)`

Returns a new request with provided sorting criterion for returned articles. Default value is `.lastUpdatedDate`.

``` swift
func sortedBy(_ sortingCriterion: SortingCriterion) -> ArxivRequest
```

#### Parameters

  - sortCriterion: A sorting criterion.

### `sortingOrder(_:)`

Returns a new request with provided sorting order for returned articles. Default value is `.descending`.

``` swift
func sortingOrder(_ sortingOrder: SortingOrder) -> ArxivRequest
```

#### Parameters

  - sortingOrder: A sorting order.

### `startIndex(_:)`

Returns a new request with provided zero-based index in the list of all the articles matching the `query` and belonging to the `idList`,
of the first article returned by the API call made with the request.

``` swift
func startIndex(_ i: Int) -> ArxivRequest
```

Use to imlement paging. For example, if `itemsPerPage` is 20, the first page corresponds to `startIndex` 0,
the second page to `startIndex` 20, the third page to `startIndex` 60 etc.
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

Returns a new request with provided  maximum number of articles to be returned from a single API call. Default value is 50.

``` swift
func itemsPerPage(_ n: Int) -> ArxivRequest
```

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

  - n: Maximum number of article per response.
