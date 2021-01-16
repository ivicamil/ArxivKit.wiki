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

Restricts search to title.

``` swift
var title
```

### `abstract`

Restricts search to abstract (summary).

``` swift
var abstract
```

### `authors`

Restricts search to authors' names.

``` swift
var authors
```

### `comment`

Restricts search to comment.

``` swift
var comment
```

### `journalReference`

Restricts search to journal reference.

``` swift
var journalReference
```

### `reportNumber`

Restricts search to report number.

``` swift
var reportNumber
```

### `any`

Used for searching inside any of the above fields.

``` swift
var any
```
