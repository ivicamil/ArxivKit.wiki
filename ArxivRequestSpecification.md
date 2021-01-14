# ArxivRequestSpecification

A full sppecification of an arXiv API request.

``` swift
public struct ArxivRequestSpecification: Codable
```

## Inheritance

[`ArxivRequest`](./ArxivRequest), `Codable`, `CustomStringConvertible`

## Initializers

### `init(query:idList:)`

Creates a request for retrieving the articles matching provided query and belonging to optionally provided ID list.

``` swift
public init(query: ArxivQuery, idList: [String] = [])
```

If a non-empty `idList` is provided, only the articles with specified IDs will be matched againt the `query`.

To retrieve a specific version of an article, end the corresponding ID with `vN` suffix where `N` is the desired version number. If an identifier without the suffix is provided,
the most recent version will be retrieved. `ArxivEntry` type has properties for getting the version versioned IDs of the corresponing article.

For detailed explanation of arXiv identifiers see [arXiv help](https://arxiv.org/help/arxiv_identifier).

#### Parameters

  - query: A specification of search criteria for the request.
  - iDlist: Search scope for matching the query. Default value is empty list.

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

### `requestSpecification`

Returns `self`.

``` swift
var requestSpecification: ArxivRequestSpecification
```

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

Returns sorting criterion for returned articles. Set using `sorted(by:​)` method. Default value is `.lastUpdateDate`.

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

### `description`

``` swift
var description: String
```
