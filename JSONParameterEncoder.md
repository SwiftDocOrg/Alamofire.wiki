# JSONParameterEncoder

A `ParameterEncoder` that encodes types as JSON body data.

``` swift
open class JSONParameterEncoder:​ ParameterEncoder
```

If no `Content-Type` header is already set on the provided `URLRequest`s, it's set to `application/json`.

## Inheritance

[`ParameterEncoder`](./ParameterEncoder)

## Initializers

### `init(encoder:​)`

Creates an instance with the provided `JSONEncoder`.

``` swift
public init(encoder:​ JSONEncoder = JSONEncoder())
```

#### Parameters

  - encoder:​ The `JSONEncoder`. `JSONEncoder()` by default.

## Properties

### `` `default` ``

Returns an encoder with default parameters.

``` swift
var `default`:​ JSONParameterEncoder
```

### `prettyPrinted`

Returns an encoder with `JSONEncoder.outputFormatting` set to `.prettyPrinted`.

``` swift
var prettyPrinted:​ JSONParameterEncoder
```

### `sortedKeys`

Returns an encoder with `JSONEncoder.outputFormatting` set to `.sortedKeys`.

``` swift
var sortedKeys:​ JSONParameterEncoder
```

### `encoder`

`JSONEncoder` used to encode parameters.

``` swift
let encoder:​ JSONEncoder
```

## Methods

### `encode(_:​into:​)`

``` swift
open func encode<Parameters:​ Encodable>(_ parameters:​ Parameters?, into request:​ URLRequest) throws -> URLRequest
```
