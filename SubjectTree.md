# SubjectTree

Recursive tree structure used for grouping arXiv subjects.

``` swift
public indirect enum SubjectTree
```

Use for making arbitrary groups of arXiv subjects. For example, [arXiv.org](https://arxiv.org) organises
multiple subjects under umbrella term Physics. To represent such groups together with regular subjects, this library uses `SubjectTree`.
`SubjectTree.allSubjects` returns a `SubjectTree` that can be used to recursively enumerate all available subjects and their groupings as organised on [arXiv.org](https://arxiv.org).

Other arbitrary groupings can be constructed, depending on particular needs.

## Inheritance

`Hashable`

## Enumeration Cases

### `subject`

Leaf node, a single arXive suject.

``` swift
case subject(: ArxivSubject)
```

### `grouping`

Arbitrary grouping of arXive subjects.

``` swift
case grouping(name: String, children: [SubjectTree])
```

## Properties

### `name`

Returns group name. If the node is single subject, group name is the subject's name.

``` swift
var name: String
```

### `children`

Retunrs child nodes of the given node.

``` swift
var children: [SubjectTree]
```

### `subject`

Returns node's subject if the node is `.subject(_)` or `nil` otherwise.

``` swift
var subject: ArxivSubject?
```

### `allSubjects`

Returns a tree that can be used to recursively enumerate all available subjects
and their groupings as organised on [arXiv.org](https:​//arxiv.org).

``` swift
var allSubjects
```
