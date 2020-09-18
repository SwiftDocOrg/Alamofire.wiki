# URLRequestConvertible

Types adopting the `URLRequestConvertible` protocol can be used to safely construct `URLRequest`s.

``` swift
public protocol URLRequestConvertible
```

## Requirements

## asURLRequest()

Returns a `URLRequest` or throws if an `Error` was encountered.

``` swift
func asURLRequest() throws -> URLRequest
```

### Throws

Any error thrown while constructing the `URLRequest`.

### Returns

A `URLRequest`.
