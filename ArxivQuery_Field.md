# ArxivQuery.Field

Used to restrict term search to specific article field.

``` swift
public struct Field: Codable
```

To search given term in any field, use `ArxivQuery.Field.any`.

## Inheritance

`Codable`

## Properties

### `title`

Search sor a term inside the title.

``` swift
var title
```

### `abstract`

Search sor a term inside the abstract (summary).

``` swift
var abstract
```

### `authors`

Search sor a term inside the authors' names.

``` swift
var authors
```

### `comment`

Search sor a term inside in the comment.

``` swift
var comment
```

### `journalReference`

Search sor a term inside the journal reference.

``` swift
var journalReference
```

### `reportNumber`

Search sor a term inside the report number.

``` swift
var reportNumber
```

### `any`

Search sor a term inside any field.

``` swift
var any
```
