# ArxivSubject

Representation of a single searchable arXiv subject.

``` swift
public struct ArxivSubject: Hashable, Codable, CustomStringConvertible
```

Use `Subject` values with `ArxivQuery.subject` to retrieve articles belonging to the subject.

All available subject constants are defined under `ArxivSubjects` namespace.

## Inheritance

`Codable`, `CustomStringConvertible`, `Hashable`

## Initializers

### `init?(symbol:)`

Constructs `ArxivSubject` for provideed symbol, or `nil` if provided string is not a valid arXiv category symbol.

``` swift
public init?(symbol: String)
```

#### Parameters

  - symbol: A valid arXivCategory symbol.

## Properties

### `symbol`

Returns arXive category symbol of the subject.

``` swift
let symbol: String
```

### `name`

Returns human-readable arXiv subject name.

``` swift
var name: String
```

### `children`

Returns an array of child subjects or empty array if the given subject does not have any chidlren.

``` swift
var children: [ArxivSubject]
```

### `description`

``` swift
var description: String
```
