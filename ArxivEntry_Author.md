# ArxivEntry.Author

A single parsed `author` element from arXiv API reponse.

``` swift
public struct Author: Hashable, Codable
```

## Inheritance

`Codable`, `Hashable`

## Properties

### `name`

Returns author's name.

``` swift
var name: String
```

### `affiliation`

Returns author's affiliation.

``` swift
var affiliation: String
```
