# ArxivQuery.Field

`ArxivQuery.Field` is used to restrict term search to specific article field.

``` swift
struct Field
```

To search given term in any field, use `ArxivQuery.Field.any`.

## Initializers

### `init(_:)`

``` swift
private init(_ field: Value)
```

## Properties

### `value`

``` swift
let value: Value
```

### `title`

Used to define a query for retrieving the articles containing a term in the title.

``` swift
var title
```

### `abstract`

Used to define a query for retrieving the articles containing a term in the abstract (summary).

``` swift
var abstract
```

### `author`

Used to define a query for retrieving the articles containing a term in the authors' names.

``` swift
var author
```

### `comment`

Used to define a query for retrieving the articles containing a term in the comment.

``` swift
var comment
```

### `journalReference`

Used to define a query for retrieving the articles containing a term in the journal reference.

``` swift
var journalReference
```

### `reportNumber`

Used to define a query for retrieving the articles containing a term in the report number.

``` swift
var reportNumber
```

### `any`

Used to define a query for retrieving the articles containing a term in any field.

``` swift
var any
```
