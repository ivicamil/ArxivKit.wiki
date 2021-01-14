# ArxivQuery

Specifies search criteria for arXiv request.

``` swift
public struct ArxivQuery: Codable
```

`ArxivQuery` represents either a search term in specified article field,
a date intervarl in which desired articles were published or updated or an arXive subject.

Queries can be combined to construct arbitrarily complex queries by using `allOf` and `anyOf` combinators.
It is also possible to exclude articles matching a query by using `excluding` combinator.

## Inheritance

[`ArxivRequest`](./ArxivRequest), `Codable`, `CustomStringConvertible`

## Properties

### `string`

Returns a string representation of the query.

``` swift
var string: String
```

### `description`

``` swift
var description: String
```

### `requestSpecification`

Returns `ArxivRequestSpecification(query:​ self)`.

``` swift
var requestSpecification: ArxivRequestSpecification
```

## Methods

### `excluding(_:)`

Returns a new query for retrieving the articles matching the query **AND NOT** the provided subqueries.

``` swift
func excluding(_ content: () -> ArxivQueryList) -> ArxivQuery
```

Semantics of the returned query is to exclude all the articles that match any of the provided subqueries.
In other words, `.excluding { q1; q2; q3 }` is equivalent to `.excluding { anyOf { q1; q2; q3 } }`.
Providing `.allOf` as the only subquery has no effect and doesn't filter out any result.
`.excluding { allOf { q1; q2; q; } }` gives the same results as a query without calling `excluding`.

#### Parameters

  - firstExcluded: A subqeuery to exclude.
  - otherExcluded: Other optional subqueries to exclude.

### `scopedTo(_:otherIDs:)`

Creates a request for retrieving the articles matching the query and belonging to provided ID list.

``` swift
func scopedTo(_ firstID: String, otherIDs: String) -> ArxivRequestSpecification
```

To retrieve a specific version of an article, end the corresponding ID with `vN` suffix where `N` is the desired version number. If an identifier without the suffix is provided,
the most recent version will be retrieved. `ArxivEntry` type has properties for getting the version and versioned IDs of the corresponing article.

For detailed explanation of arXiv identifiers see [arXiv help](https://arxiv.org/help/arxiv_identifier).

#### Parameters

  - firstID: An arXiv artile IDs.
  - otherIDs: Other optional IDs.
