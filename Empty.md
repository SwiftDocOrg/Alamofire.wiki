# Empty

Type representing an empty response. Use `Empty.value` to get the static instance.

``` swift
public struct Empty:​ Decodable
```

## Inheritance

`Decodable`, [`EmptyResponse`](./EmptyResponse)

## Properties

### `value`

Static `Empty` instance used for all `Empty` responses.

``` swift
let value
```

## Methods

### `emptyValue()`

``` swift
public static func emptyValue() -> Empty
```
