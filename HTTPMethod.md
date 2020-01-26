# HTTPMethod

Type representing HTTP methods. Raw `String` value is stored and compared case-sensitively, so
`HTTPMethod.get != HTTPMethod(rawValue: "get")`.

``` swift
public struct HTTPMethod: RawRepresentable, Equatable, Hashable
```

See https://tools.ietf.org/html/rfc7231\#section-4.3

`RawRepresentable`, `Equatable`, `Hashable`

## Initializers

## init(rawValue:)

``` swift
public init(rawValue: String)
```

## Properties

## connect

`CONNECT` method.

``` swift
let connect = HTTPMethod(rawValue: "CONNECT")
```

## delete

`DELETE` method.

``` swift
let delete = HTTPMethod(rawValue: "DELETE")
```

## get

`GET` method.

``` swift
let get = HTTPMethod(rawValue: "GET")
```

## head

`HEAD` method.

``` swift
let head = HTTPMethod(rawValue: "HEAD")
```

## options

`OPTIONS` method.

``` swift
let options = HTTPMethod(rawValue: "OPTIONS")
```

## patch

`PATCH` method.

``` swift
let patch = HTTPMethod(rawValue: "PATCH")
```

## post

`POST` method.

``` swift
let post = HTTPMethod(rawValue: "POST")
```

## put

`PUT` method.

``` swift
let put = HTTPMethod(rawValue: "PUT")
```

## trace

`TRACE` method.

``` swift
let trace = HTTPMethod(rawValue: "TRACE")
```

## rawValue

``` swift
let rawValue: String
```
