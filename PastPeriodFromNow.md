# PastPeriodFromNow

Represents a period from point in the past to now, defined in days,weeks, months or years.

``` swift
public struct PastPeriodFromNow: Hashable, Codable
```

## Inheritance

`Codable`, `Hashable`

## Properties

### `unit`

Returns a calendar unit of the period.

``` swift
let unit: CalendarUnit
```

### `value`

Returns number of calendar units in the period.

``` swift
let value: Int
```

## Methods

### `past(_:)`

Returns a period from one `unit` component in the past to now.

``` swift
public static func past(_ unit: CalendarUnit) -> PastPeriodFromNow
```

#### Parameters

  - unit: Calendar unit of desired period.

### `past(_:unit:)`

Returns a period from `value * unit` components in the past to now.

``` swift
public static func past(_ value: Int, unit: CalendarUnit) -> PastPeriodFromNow
```

#### Parameters

  - value: Number calendar units in desired period.
  - unit: Calendar unit of desired period.
