# JSONResponseSerializer

A `ResponseSerializer` that decodes the response data using `JSONSerialization`. By default, a request returning
`nil` or no data is considered an error. However, if the response is has a status code valid for empty responses
(`204`, `205`), then an `NSNull`  value is returned.

``` swift
public final class JSONResponseSerializer: ResponseSerializer
```

[`ResponseSerializer`](ResponseSerializer)

## Initializers

## init(dataPreprocessor:emptyResponseCodes:emptyRequestMethods:options:)

Creates an instance with the provided values.

``` swift
public init(dataPreprocessor: DataPreprocessor = JSONResponseSerializer.defaultDataPreprocessor, emptyResponseCodes: Set<Int> = JSONResponseSerializer.defaultEmptyResponseCodes, emptyRequestMethods: Set<HTTPMethod> = JSONResponseSerializer.defaultEmptyRequestMethods, options: JSONSerialization.ReadingOptions = .allowFragments)
```

### Parameters

  - dataPreprocessor: `DataPreprocessor` used to prepare the received `Data` for serialization.
  - emptyResponseCodes: The HTTP response codes for which empty responses are allowed. `[204, 205]` by default.
  - emptyRequestMethods: The HTTP request methods for which empty responses are allowed. `[.head]` by default.
  - options: The options to use. `.allowFragments` by default.

## Properties

## dataPreprocessor

``` swift
let dataPreprocessor: DataPreprocessor
```

## emptyResponseCodes

``` swift
let emptyResponseCodes: Set<Int>
```

## emptyRequestMethods

``` swift
let emptyRequestMethods: Set<HTTPMethod>
```

## options

`JSONSerialization.ReadingOptions` used when serializing a response.

``` swift
let options: JSONSerialization.ReadingOptions
```

## defaultDataPreprocessor

Default `DataPreprocessor`. `PassthroughPreprocessor` by default.

``` swift
var defaultDataPreprocessor: DataPreprocessor
```

## defaultEmptyRequestMethods

Default `HTTPMethod`s for which empty response bodies are considered appropriate. `[.head]` by default.

``` swift
var defaultEmptyRequestMethods: Set<HTTPMethod>
```

## defaultEmptyResponseCodes

HTTP response codes for which empty response bodies are considered appropriate. `[204, 205]` by default.

``` swift
var defaultEmptyResponseCodes: Set<Int>
```

## dataPreprocessor

``` swift
var dataPreprocessor: DataPreprocessor
```

## emptyRequestMethods

``` swift
var emptyRequestMethods: Set<HTTPMethod>
```

## emptyResponseCodes

``` swift
var emptyResponseCodes: Set<Int>
```

## Methods

## serialize(request:response:data:error:)

``` swift
public func serialize(request: URLRequest?, response: HTTPURLResponse?, data: Data?, error: Error?) throws  -> Any
```

## requestAllowsEmptyResponseData(\_:)

Determines whether the `request` allows empty response bodies, if `request` exists.

``` swift
public func requestAllowsEmptyResponseData(_ request: URLRequest?) -> Bool?
```

  - Parameter request: `URLRequest` to evaluate.

### Returns

`Bool` representing the outcome of the evaluation, or `nil` if `request` was `nil`.

## responseAllowsEmptyResponseData(\_:)

Determines whether the `response` allows empty response bodies, if `response` exists\`.

``` swift
public func responseAllowsEmptyResponseData(_ response: HTTPURLResponse?) -> Bool?
```

  - Parameter response: `HTTPURLResponse` to evaluate.

### Returns

`Bool` representing the outcome of the evaluation, or `nil` if `response` was `nil`.

## emptyResponseAllowed(forRequest:response:)

Determines whether `request` and `response` allow empty response bodies.

``` swift
public func emptyResponseAllowed(forRequest request: URLRequest?, response: HTTPURLResponse?) -> Bool
```

### Parameters

  - request: `URLRequest` to evaluate.
  - response: `HTTPURLResponse` to evaluate.

### Returns

`true` if `request` or `response` allow empty bodies, `false` otherwise.
