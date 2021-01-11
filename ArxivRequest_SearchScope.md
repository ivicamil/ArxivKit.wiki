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

### `specificArticles`

Match a query only against the articles specified by provided IDs.

``` swift
case specificArticles(idList: [String])
```

## Properties

### `idList`

A list of arXiv IDs defining the scope or empty list if `self == .anyArticle`.

``` swift
var idList: [String]
```
