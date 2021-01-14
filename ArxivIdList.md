# ArxivIdList

A list of arXiv article identifiers.

``` swift
public struct ArxivIdList: ArxivRequest
```

The type conforms to `ArxivRequest` and can be used for fetching the articles with specified IDs.

## Inheritance

[`ArxivRequest`](./ArxivRequest)

## Initializers

### `init(_:_:)`

Creates an ID list.

``` swift
public init(_ firstID: String, _ otherIDs: String)
```

To retrieve a specific version of an article, end the corresponding ID with `vN` suffix where `N` is the desired version number. If an identifier without the suffix is provided,
the most recent version will be retrieved. `ArxivEntry` type has properties for getting the version and versioned IDs of the corresponing article.

For detailed explanation of arXiv identifiers see [arXiv help](https://arxiv.org/help/arxiv_identifier).

#### Parameters

  - firstID: An arXiv article IDs.
  - otherIDs: Other optional IDs.

### `init(ids:)`

Creates an ID list.

``` swift
public init(ids: [String])
```

To retrieve a specific version of an article, end the corresponding ID with `vN` suffix where `N` is the desired version number. If an identifier without the suffix is provided,
the most recent version will be retrieved. `ArxivEntry` type has properties for getting the version and versioned IDs of the corresponing article.

For detailed explanation of arXiv identifiers see [arXiv help](https://arxiv.org/help/arxiv_identifier).

#### Parameters

  - idList: An array of arXiv article IDs.

## Properties

### `idList`

Returns identifiers from the list.

``` swift
let idList: [String]
```

### `requestSpecification`

Returns `ArxivRequestSpecification(idList:​ idList)`.

``` swift
var requestSpecification: ArxivRequestSpecification
```
