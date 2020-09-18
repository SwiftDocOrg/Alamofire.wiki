# HTTPHeaders

An order-preserving and case-insensitive representation of HTTP headers.

``` swift
public struct HTTPHeaders
```

## Inheritance

`Collection`, `CustomStringConvertible`, `ExpressibleByArrayLiteral`, `ExpressibleByDictionaryLiteral`, `Sequence`

## Initializers

### `init()`

Creates an empty instance.

``` swift
public init()
```

### `init(_:​)`

Creates an instance from an array of `HTTPHeader`s. Duplicate case-insensitive names are collapsed into the last
name and value encountered.

``` swift
public init(_ headers:​ [HTTPHeader])
```

### `init(_:​)`

Creates an instance from a `[String:​ String]`. Duplicate case-insensitive names are collapsed into the last name
and value encountered.

``` swift
public init(_ dictionary:​ [String:​ String])
```

### `init(dictionaryLiteral:​)`

``` swift
public init(dictionaryLiteral elements:​ (String, String))
```

### `init(arrayLiteral:​)`

``` swift
public init(arrayLiteral elements:​ HTTPHeader)
```

## Properties

### `dictionary`

The dictionary representation of all headers.

``` swift
var dictionary:​ [String:​ String]
```

This representation does not preserve the current order of the instance.

### `startIndex`

``` swift
var startIndex:​ Int
```

### `endIndex`

``` swift
var endIndex:​ Int
```

### `description`

``` swift
var description:​ String
```

### `` `default` ``

The default set of `HTTPHeaders` used by Alamofire. Includes `Accept-Encoding`, `Accept-Language`, and
`User-Agent`.

``` swift
let `default`:​ HTTPHeaders = [.defaultAcceptEncoding,
                                         .defaultAcceptLanguage,
                                         .defaultUserAgent]
```

## Methods

### `add(name:​value:​)`

Case-insensitively updates or appends an `HTTPHeader` into the instance using the provided `name` and `value`.

``` swift
public mutating func add(name:​ String, value:​ String)
```

#### Parameters

  - name:​ The `HTTPHeader` name.
  - value:​ The \`HTTPHeader value.

### `add(_:​)`

Case-insensitively updates or appends the provided `HTTPHeader` into the instance.

``` swift
public mutating func add(_ header:​ HTTPHeader)
```

#### Parameters

  - header:​ The `HTTPHeader` to update or append.

### `update(name:​value:​)`

Case-insensitively updates or appends an `HTTPHeader` into the instance using the provided `name` and `value`.

``` swift
public mutating func update(name:​ String, value:​ String)
```

#### Parameters

  - name:​ The `HTTPHeader` name.
  - value:​ The \`HTTPHeader value.

### `update(_:​)`

Case-insensitively updates or appends the provided `HTTPHeader` into the instance.

``` swift
public mutating func update(_ header:​ HTTPHeader)
```

#### Parameters

  - header:​ The `HTTPHeader` to update or append.

### `remove(name:​)`

Case-insensitively removes an `HTTPHeader`, if it exists, from the instance.

``` swift
public mutating func remove(name:​ String)
```

#### Parameters

  - name:​ The name of the `HTTPHeader` to remove.

### `sort()`

Sort the current instance by header name.

``` swift
public mutating func sort()
```

### `sorted()`

Returns an instance sorted by header name.

``` swift
public func sorted() -> HTTPHeaders
```

#### Returns

A copy of the current instance sorted by name.

### `value(for:​)`

Case-insensitively find a header's value by name.

``` swift
public func value(for name:​ String) -> String?
```

#### Parameters

  - name:​ The name of the header to search for, case-insensitively.

#### Returns

The value of header, if it exists.

### `makeIterator()`

``` swift
public func makeIterator() -> IndexingIterator<[HTTPHeader]>
```

### `index(after:​)`

``` swift
public func index(after i:​ Int) -> Int
```
