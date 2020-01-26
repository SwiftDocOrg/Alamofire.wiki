# ResponseSerializer

A serializer that can handle both data and download responses.

``` swift
public protocol ResponseSerializer: DataResponseSerializerProtocol & DownloadResponseSerializerProtocol
```

`DataResponseSerializerProtocol & DownloadResponseSerializerProtocol`

## Conforming Types

\[\`DataResponseSerializer\`\](DataResponseSerializer), \[\`DecodableResponseSerializer\`\](DecodableResponseSerializer), \[\`JSONResponseSerializer\`\](JSONResponseSerializer), \[\`StringResponseSerializer\`\](StringResponseSerializer)

## Required Properties

## dataPreprocessor

`DataPreprocessor` used to prepare incoming `Data` for serialization.

``` swift
var dataPreprocessor: DataPreprocessor
```

## emptyRequestMethods

`HTTPMethod`s for which empty response bodies are considered appropriate.

``` swift
var emptyRequestMethods: Set<HTTPMethod>
```

## emptyResponseCodes

HTTP response codes for which empty response bodies are considered appropriate.

``` swift
var emptyResponseCodes: Set<Int>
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

## Required Methods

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
