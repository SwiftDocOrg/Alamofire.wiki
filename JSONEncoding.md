# JSONEncoding

Uses `JSONSerialization` to create a JSON representation of the parameters object, which is set as the body of the
request. The `Content-Type` HTTP header field of an encoded request is set to `application/json`.

``` swift
public struct JSONEncoding:​ ParameterEncoding
```

## Inheritance

[`ParameterEncoding`](./ParameterEncoding)

## Initializers

### `init(options:​)`

Creates an instance using the specified `WritingOptions`.

``` swift
public init(options:​ JSONSerialization.WritingOptions = [])
```

#### Parameters

  - options:​ `JSONSerialization.WritingOptions` to use.

## Properties

### `` `default` ``

Returns a `JSONEncoding` instance with default writing options.

``` swift
var `default`:​ JSONEncoding
```

### `prettyPrinted`

Returns a `JSONEncoding` instance with `.prettyPrinted` writing options.

``` swift
var prettyPrinted:​ JSONEncoding
```

### `options`

The options for writing the parameters as JSON data.

``` swift
let options:​ JSONSerialization.WritingOptions
```

## Methods

### `encode(_:​with:​)`

``` swift
public func encode(_ urlRequest:​ URLRequestConvertible, with parameters:​ Parameters?) throws -> URLRequest
```

### `encode(_:​withJSONObject:​)`

Encodes any JSON compatible object into a `URLRequest`.

``` swift
public func encode(_ urlRequest:​ URLRequestConvertible, withJSONObject jsonObject:​ Any? = nil) throws -> URLRequest
```

#### Parameters

  - urlRequest:​ `URLRequestConvertible` value into which the object will be encoded.
  - jsonObject:​ `Any` value (must be JSON compatible`to be encoded into the`URLRequest`. `nil\` by default.

#### Throws

Any `Error` produced during encoding.

#### Returns

The encoded `URLRequest`.
