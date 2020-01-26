# ParameterEncoding

A type used to define how a set of parameters are applied to a `URLRequest`.

``` swift
public protocol ParameterEncoding
```

## Conforming Types

\[\`JSONEncoding\`\](JSONEncoding), \[\`URLEncoding\`\](URLEncoding)

## Required Methods

## encode(\_:with:)

Creates a `URLRequest` by encoding parameters and applying them on the passed request.

``` swift
func encode(_ urlRequest: URLRequestConvertible, with parameters: Parameters?) throws  -> URLRequest
```

### Parameters

  - urlRequest: `URLRequestConvertible` value onto which parameters will be encoded.
  - parameters: `Parameters` to encode onto the request.

### Throws

Any `Error` produced during parameter encoding.

### Returns

The encoded `URLRequest`.
