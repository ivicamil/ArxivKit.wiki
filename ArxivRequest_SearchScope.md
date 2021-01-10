# ArxivRequest.SearchScope

Defines scope of the articles to be matched against an `ArxivQuery`.

``` swift
enum SearchScope
```

## Enumeration Cases

### `anyArticle`

Match a query against all available articles.

``` swift
case anyArticle
```

### `articlesWithIDs`

Match a query only against the articles specified by provided IDs.

``` swift
case articlesWithIDs(: [String])
```

## Properties

### `idList`

``` swift
var idList: [String]
```
