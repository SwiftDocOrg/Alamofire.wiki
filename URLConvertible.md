# URLConvertible

Types adopting the `URLConvertible` protocol can be used to construct `URL`s, which can then be used to construct
`URLRequests`.

``` swift
public protocol URLConvertible
```

## Conforming Types

\`String\`, \`URL\`, \`URLComponents\`

## Required Methods

## asURL()

Returns a `URL` from the conforming instance or throws.

``` swift
func asURL() throws  -> URL
```

### Throws

Any error thrown while creating the `URL`.

### Returns

The `URL` created from the instance.
