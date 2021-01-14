# ArxivRequestSpecification.SortingCriterion

Specifies sorting criteria for  articles returned by API calls.

``` swift
public struct SortingCriterion: Codable, CustomStringConvertible
```

## Inheritance

`Codable`, `CustomStringConvertible`

## Properties

### `relevance`

Sort returned articles by relevance.

``` swift
var relevance
```

### `lastUpdateDate`

Sort returned articles by submission date of the most recent version.

``` swift
var lastUpdateDate
```

### `submissionDate`

Sort returned articles by submission date of the first version.

``` swift
var submissionDate
```

### `description`

``` swift
var description: String
```
