# ArxivEntry

`ArxivEntry` is a single parsed `entry` element from arXiv API reponse.

``` swift
public struct ArxivEntry: Hashable, Identifiable
```

## Inheritance

`CustomStringConvertible`, `Hashable`, `Identifiable`

## Properties

### `id`

Returns arXiv identifier of the article.

``` swift
var id = ""
```

For detailed explanation of arXiv identifiers refer to [this link](https://arxiv.org/help/arxiv_identifier).

### `title`

Returnes article's title.

``` swift
var title = ""
```

### `published`

``` swift
var published
```

### `updated`

Returned date on which the version of article described by this ebtry was submitted and processed.

``` swift
var updated
```

### `summary`

Returnes article's abstract.

``` swift
var summary = ""
```

### `authors`

Returnes an array of article's authors.

``` swift
var authors: [Author] = []
```

### `categories`

Returns an array of all arXiv, ACM, or MSC category symbols describing article's classification.

``` swift
var categories: [String] = []
```

For detailed explanation of article categorisation reffer to [this link](https://arxiv.org/help/prep).

If an element from the returned list is arXiv category symbol,
it can be used as the argument for `ArxivSubject.init?(symbol:)`.
Constructed value can then be used for retrieving articles belonging to the subject.

### `primaryCategory`

Returns a symbol of articles primary category.

``` swift
var primaryCategory = ""
```

For detailed explanation of article categorisation reffer to [this link](https://arxiv.org/help/prep).

If the returned value is arXiv category symbol,
it can be used as the argument for `ArxivSubject.init?(symbol:)`.
Constructed value can then be used for retrieving articles belonging to the subject.

### `abstractURL`

Returns URL to article's abstract page.

``` swift
var abstractURL = URL(string: "https://arxiv.org/")!
```

### `pdfURL`

Returns URL to article's full text PDF file.

``` swift
var pdfURL = URL(string: "https://arxiv.org/")!
```

### `doiURL`

Returns URL to article's resolved DOI page if available, or `nil` otherwise.

``` swift
var doiURL: URL? = nil
```

### `comment`

Returns authors' comment of the article.

``` swift
var comment = ""
```

### `journalReference`

Returnes a  journal reference for the article. If the reference is not prvoded, empty string is returned.

``` swift
var journalReference = ""
```

### `doi`

Returnes a  DOI for the article. If the DOI is not prvoded, empty string is returned.

``` swift
var doi = ""
```

### `description`

``` swift
var description: String
```

### `example`

Returns an example of parsed arXiv entry.

``` swift
var example: ArxivEntry
```

### `version`

Returns version of the article represented by the entry or `nil` if the `id` is without verrsion suffix.

``` swift
var version: Int?
```

### `latestVersionID`

Returns the `id` without version suffix,  which can be used for fetching the latest version of the article.

``` swift
var latestVersionID: String
```

### `allVersionsIDs`

Returns an array of IDs for all available versions in ascending order.

``` swift
var allVersionsIDs: [String]
```
