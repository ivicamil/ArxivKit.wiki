# ArxivQuery

Defines search criteria for arXiv request.

``` swift
public struct ArxivQuery
```

`ArxivQuery` represents either a search term in specified article field,
a query for retrieving articles published or updated in specified date interval or articles categorised under specified subject.
Queries can be combined to construct arbitrarily complex queries by using `allOf` and `anyOf` combinators.
It is also possible to exclude articles matching a query by using `excluding` combinator.

Use `search(in: Arxivrequest.SearchScope)` method to transform a query into an `ArxivRequest`.

## Properties

### `empty`

``` swift
var empty: ArxivQuery
```

### `string`

Returns a string representation of the query.

``` swift
var string: String
```

## Methods

### `term(_:in:)`

Returns a query for retrieving the articles containing provided term in the specified field.

``` swift
static func term(_ term: String, in field: Field) -> ArxivQuery
```

``` 
- Parameter term: A string to search for.
- Parameter in: A field too search for provided term.
```

Folowing infomration regarding the term string was copied from [arXiv.org](https://arxiv.org/search/)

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

### `submitted(_:)`

Returns a query for retrieving the articles whose first version was published in provided date interval.

``` swift
static func submitted(_ interval: DateInterval) -> ArxivQuery
```

#### Parameters

  - interval: A date interval.

### `lastUpdated(_:)`

Returns a query for retrieving the articles whose most recent version was published in provided date interval.

``` swift
static func lastUpdated(_ interval: DateInterval) -> ArxivQuery
```

#### Parameters

  - interval: A date interval.

### `and(_:)`

``` swift
private func and(_ anotherQuery: ArxivQuery) -> ArxivQuery
```

### `or(_:)`

``` swift
private func or(_ anotherQuery: ArxivQuery) -> ArxivQuery
```

### `excluding(_:)`

Returns a query for retrieving the articles matching the query **AND NOT** the provided argument query.

``` swift
func excluding(_ anotherQuery: ArxivQuery) -> ArxivQuery
```

#### Parameters

  - anotherQuery: A query that retrieved articles do not match.

### `allOf(_:_:_:)`

Returns a query for retrieving the articles matching **ALL** of the provided subqueries.

``` swift
static func allOf(_ first: ArxivQuery, _ second: ArxivQuery, _ otherQueries: ArxivQuery) -> ArxivQuery
```

#### Parameters

  - first: The first subquery.
  - second: The second subquery.
  - otherQueries: Any number of subqueries.

### `anyOf(_:_:_:)`

Returns a query for retrieving the articles matching **ANY** of the provided subqueries.

``` swift
static func anyOf(_ first: ArxivQuery, _ second: ArxivQuery, _ otherQueries: ArxivQuery) -> ArxivQuery
```

#### Parameters

  - first: The first subquery.
  - second: The second subquery.
  - otherQueries: Any number of subqueries.

### `makeRequest(scope:)`

Creates a request for retrieving the articles matching the query and belonging to the optional ID list.

``` swift
func makeRequest(scope: ArxivRequest.SearchScope = .anyArticle) -> ArxivRequest
```

If `articlesWithIDs([Strng])` scope is provided, only the articles with specified IDs will be matched againt the query.

To retrieve a specific version of an article, end the corresponding ID with`vN` suffix where `N` is the desired version number. If an identifier without the suffix is provided,
the most recent version will be retrieved. `ArxivEntry` type has a few  properties for getting the version and and different versioned IDs of the corresponing article.
For detailed explanation of arXiv identifiers refer to [this link](https://arxiv.org/help/arxiv_identifier).

#### Parameters

  - scope: Search scope for matching the query. Default value is `.anyArticle`
