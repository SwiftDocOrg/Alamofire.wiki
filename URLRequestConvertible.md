# URLRequestConvertible

Types adopting the `URLRequestConvertible` protocol can be used to safely construct `URLRequest`s.

``` swift
public protocol URLRequestConvertible
```

## Conforming Types

\[\`Session.ParameterlessRequestConvertible\`\](Session\_ParameterlessRequestConvertible), \[\`Session.RequestConvertible\`\](Session\_RequestConvertible), \[\`Session.RequestEncodableConvertible\`\](Session\_RequestEncodableConvertible), \`URLRequest\`

## Required Properties

## urlRequest

The `URLRequest` returned by discarding any `Error` encountered.

``` swift
var urlRequest: URLRequest?
```

## Required Methods

## asURLRequest()

Returns a `URLRequest` or throws if an `Error` was encountered.

``` swift
func asURLRequest() throws  -> URLRequest
```

### Throws

Any error thrown while constructing the `URLRequest`.

### Returns

A `URLRequest`.
