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

`Codable`

## Properties

### `string`

Returns a string representation of the query.

``` swift
var string: String
```

## Methods

### `term(_:in:)`

Returns a query for retrieving the articles containing provided term in the specified field.

``` swift
static func term(_ term: String, in field: Field = .any) -> ArxivQuery
```

``` 
- Parameter term: A string to search for.
- Parameter field: An article field to be searched for provided term.
```

Default value of `field` parameter isis `.any`.

From [arxiv API manual](https://arxiv.org/help/api/user-manual):

**Wildcards:**

  - Use ? to replace a single character or \* to replace any number of characters.
    Can be used in any field, but not in the first character position. See Journal References tips for exceptions.

**Expressions:**

  - TeX expressions can be searched, enclosed in single $ characters.

**Phrases:**

  - Enclose phrases in double quotes for exact matches in title, abstract, and comments.

**Journal References:**

  - If a journal reference search contains a wildcard, matches will be made using wildcard matching as expected. For example, math\* will match math, maths, mathematics.

  - If a journal reference search does not contain a wildcard, only exact phrases entered will be matched. For example, math would match math or math and science but not maths or mathematics.

  - All journal reference searches that do not contain a wildcard are literal searches: a search for Physica A will match all papers with journal references containing Physica A, but a search for Physica A, 245 (1997) 181 will only return the paper with journal reference Physica A, 245 (1997) 181.

### `subject(_:)`

Returns a query for retrieving  the articles categorised under provided arXiv subject.

``` swift
static func subject(_ subject: ArxivSubject) -> ArxivQuery
```

#### Parameters

  - subject: An arXive subject. Possible values are defined under `ArxivSubjects` namespace.

### `sumbitted(in:)`

Returns a query for retrieving the articles whose first version was published in provided date interval.

``` swift
static func sumbitted(in interval: DateInterval) -> ArxivQuery
```

#### Parameters

  - interval: Desired time interval.

### `sumbitted(in:)`

Returns a query for retrieving the articles whose first version was published in provided date interval.

``` swift
static func sumbitted(in interval: DateInterval?) -> ArxivQuery?
```

#### Parameters

  - interval: Desired time interval.

### `lastUpdated(in:)`

Returns a query for retrieving the articles whose most recent version was published in provided date interval.

``` swift
static func lastUpdated(in interval: DateInterval) -> ArxivQuery
```

#### Parameters

  - interval: Desired time interval.

### `lastUpdated(in:)`

Returns a query for retrieving the articles whose most recent version was published in provided date interval.

``` swift
static func lastUpdated(in interval: DateInterval?) -> ArxivQuery?
```

#### Parameters

  - interval: Desired time interval.

### `excluding(_:)`

Returns a new query for retrieving the articles matching the query **AND NOT** the provided argument query.

``` swift
func excluding(_ anotherQuery: ArxivQuery) -> ArxivQuery
```

#### Parameters

  - anotherQuery: A query that retrieved articles do not match.

### `allOf(_:_:_:)`

Returns a new query for retrieving the articles matching **ALL** of the provided subqueries.

``` swift
static func allOf(_ firstQuery: ArxivQuery, _ secondQuery: ArxivQuery, _ otherQueries: ArxivQuery) -> ArxivQuery
```

#### Parameters

  - firstQuery: The first subquery.
  - secondQuery: The second subquery.
  - otherQueries: Additional optional subqueries.

### `anyOf(_:_:_:)`

Returns a query for retrieving the articles matching **ANY** of the provided subqueries.

``` swift
static func anyOf(_ firstQuery: ArxivQuery, _ secondQuery: ArxivQuery, _ otherQueries: ArxivQuery) -> ArxivQuery
```

#### Parameters

  - firstQuery: The first subquery.
  - secondQuery: The second subquery.
  - otherQueries: Additional optional subqueries.

### `makeRequest(scope:)`

Creates a request for retrieving the articles matching the query and belonging to the optional ID list.

``` swift
func makeRequest(scope: ArxivRequest.SearchScope = .anyArticle) -> ArxivRequest
```

If `specificArticles(idList:)` scope is provided, only the articles with specified IDs will be matched againt the query.

To retrieve a specific version of an article, end the corresponding ID with `vN` suffix where `N` is the desired version number. If an identifier without the suffix is provided,
the most recent version will be retrieved. `ArxivEntry` type has properties for getting the version and versioned IDs of the corresponing article.

For detailed explanation of arXiv identifiers see [arXiv help](https://arxiv.org/help/arxiv_identifier).

#### Parameters

  - scope: Search scope for matching the query. Default value is `.anyArticle`
