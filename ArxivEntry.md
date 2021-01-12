# ArxivEntry

A single parsed `entry` element from arXiv API reponse.

``` swift
public struct ArxivEntry: Hashable, Identifiable
```

## Inheritance

`CustomStringConvertible`, `Hashable`, `Identifiable`

## Properties

### `id`

Returns arXiv identifier of the article.

``` swift
var id: String
```

For detailed explanation of arXiv identifiers see [arXiv.org help](https://arxiv.org/help/arxiv_identifier).

### `title`

Returnes article's title.

``` swift
var title: String
```

### `submissionDate`

Returnes the date in which the first version of the article was submitted and processed.

``` swift
var submissionDate: Date
```

### `lastUpdateDate`

Returned the date on which the current version of the article  was submitted and processed.

``` swift
var lastUpdateDate: Date
```

### `summary`

Returnes article's abstract.

``` swift
var summary: String
```

### `authors`

Returnes an array of article's authors.

``` swift
var authors: [Author]
```

### `categories`

Returns an array of all arXiv, ACM, or MSC category symbols describing article's classification.

``` swift
var categories: [String]
```

For detailed explanation of article categorisation see [arXiv.org help](https://arxiv.org/help/prep).

If an element from the returned list is arXiv category symbol,
it can be used as the argument for `ArxivSubject.init?(symbol:)`.
Constructed value can then be used for retrieving articles belonging to the subject.

### `primaryCategory`

Returns a symbol of article's primary category.

``` swift
var primaryCategory: String
```

For detailed explanation of article categorisation see [arXiv.org help](https://arxiv.org/help/prep).

If the returned value is arXiv category symbol,
it can be used as the argument for `ArxivSubject.init?(symbol:)`.
Constructed value can then be used for retrieving articles belonging to the subject.

### `abstractURL`

Returns URL to article's abstract page.

``` swift
var abstractURL: URL
```

### `pdfURL`

Returns URL to article's full text PDF file.

``` swift
var pdfURL: URL
```

### `doiURL`

Returns URL to article's resolved DOI page if available, or `nil` otherwise.

``` swift
var doiURL: URL?
```

### `comment`

Returns authors' comment of the article.

``` swift
var comment: String
```

### `journalReference`

Returnes a  journal reference for the article

``` swift
var journalReference: String
```

### `doi`

Returnes a  DOI for the article if one is provided or empty string otherwise.

``` swift
var doi: String
```

### `description`

``` swift
var description: String
```

### `example`

Returns an example of parsed arXiv API response `entry` element.

``` swift
var example: ArxivEntry
```

### `version`

Returns version number of the article or `nil` if the `id` is without verrsion suffix.

``` swift
var version: Int?
```

### `latestVersionID`

Returns `id` without version suffix.

``` swift
var latestVersionID: String
```

Returned value can be used for fetching the latest version of the article.

### `allVersionsIDs`

Returns an array of IDs for all available versions of the article in ascending order.

``` swift
var allVersionsIDs: [String]
```
