# HTTPMethod

Type representing HTTP methods. Raw `String` value is stored and compared case-sensitively, so
`HTTPMethod.get != HTTPMethod(rawValue:​ "get")`.

``` swift
public struct HTTPMethod:​ RawRepresentable, Equatable, Hashable
```

See https:​//tools.ietf.org/html/rfc7231\#section-4.3

## Inheritance

`Equatable`, `Hashable`, `RawRepresentable`

## Initializers

### `init(rawValue:​)`

``` swift
public init(rawValue:​ String)
```

## Properties

### `connect`

`CONNECT` method.

``` swift
let connect
```

### `delete`

`DELETE` method.

``` swift
let delete
```

### `get`

`GET` method.

``` swift
let get
```

### `head`

`HEAD` method.

``` swift
let head
```

### `options`

`OPTIONS` method.

``` swift
let options
```

### `patch`

`PATCH` method.

``` swift
let patch
```

### `post`

`POST` method.

``` swift
let post
```

### `put`

`PUT` method.

``` swift
let put
```

### `trace`

`TRACE` method.

``` swift
let trace
```

### `rawValue`

``` swift
let rawValue:​ String
```
