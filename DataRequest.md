# DataRequest

`Request` subclass which handles in-memory `Data` download using `URLSessionDataTask`.

``` swift
public class DataRequest: Request
```

[`Request`](Request), `Hashable`, `Equatable`, `CustomStringConvertible`

## Nested Types

  - Request.MIMEType

## Nested Type Aliases

## ValidationResult

Used to represent whether a validation succeeded or failed.

``` swift
Typealias(context: Optional("Request"), attributes: [], modifiers: [public], keyword: "typealias", name: "ValidationResult", initializedType: Optional("Result<Void, Error>"), genericParameters: [], genericRequirements: [])
```

## Validation

A closure used to validate a request that takes a URL request, a URL response and data, and returns whether the
request was valid.

``` swift
Typealias(context: Optional("DataRequest"), attributes: [], modifiers: [public], keyword: "typealias", name: "Validation", initializedType: Optional("(URLRequest?, HTTPURLResponse, Data?) -> ValidationResult"), genericParameters: [], genericRequirements: [])
```

## Properties

## convertible

`URLRequestConvertible` value used to create `URLRequest`s for this instance.

``` swift
let convertible: URLRequestConvertible
```

## data

`Data` read from the server so far.

``` swift
var data: Data?
```

## description

A textual representation of this instance, including the `HTTPMethod` and `URL` if the `URLRequest` has been
created, as well as the response status code, if a response has been received.

``` swift
var description: String
```

## Methods

## validate(\_:)

Validates the request, using the specified closure.

``` swift
@discardableResult public func validate(_ validation: @escaping Validation) -> Self
```

> Note: If validation fails, subsequent calls to response handlers will have an associated error.

  - Parameter validation: `Validation` closure used to validate the response.

### Returns

The instance.

## cURLDescription()

cURL representation of the instance.

``` swift
public func cURLDescription() -> String
```

### Returns

The cURL equivalent of the instance.

## hash(into:)

``` swift
public func hash(into hasher: inout Hasher)
```

## response(queue:completionHandler:)

Adds a handler to be called once the request has finished.

``` swift
@discardableResult public func response(queue: DispatchQueue = .main, completionHandler: @escaping (AFDataResponse<Data?>) -> Void) -> Self
```

### Parameters

  - queue: The queue on which the completion handler is dispatched. `.main` by default.
  - completionHandler: The code to be executed once the request has finished.

### Returns

The request.

## response(queue:responseSerializer:completionHandler:)

Adds a handler to be called once the request has finished.

``` swift
@discardableResult public func response<Serializer: DataResponseSerializerProtocol>(queue: DispatchQueue = .main, responseSerializer: Serializer, completionHandler: @escaping (AFDataResponse<Serializer.SerializedObject>) -> Void) -> Self
```

### Parameters

  - queue: The queue on which the completion handler is dispatched. `.main` by default
  - responseSerializer: The response serializer responsible for serializing the request, response, and data.
  - completionHandler: The code to be executed once the request has finished.

### Returns

The request.

## responseData(queue:completionHandler:)

Adds a handler to be called once the request has finished.

``` swift
@discardableResult public func responseData(queue: DispatchQueue = .main, completionHandler: @escaping (AFDataResponse<Data>) -> Void) -> Self
```

### Parameters

  - queue: The queue on which the completion handler is dispatched. `.main` by default.
  - completionHandler: The code to be executed once the request has finished.

### Returns

The request.

## responseString(queue:encoding:completionHandler:)

Adds a handler to be called once the request has finished.

``` swift
@discardableResult public func responseString(queue: DispatchQueue = .main, encoding: String.Encoding? = nil, completionHandler: @escaping (AFDataResponse<String>) -> Void) -> Self
```

### Parameters

  - queue: The queue on which the completion handler is dispatched. `.main` by default.
  - encoding: The string encoding. Defaults to `nil`, in which case the encoding will be determined from the server response, falling back to the default HTTP character set, `ISO-8859-1`.
  - completionHandler: A closure to be executed once the request has finished.

### Returns

The request.

## responseJSON(queue:options:completionHandler:)

Adds a handler to be called once the request has finished.

``` swift
@discardableResult public func responseJSON(queue: DispatchQueue = .main, options: JSONSerialization.ReadingOptions = .allowFragments, completionHandler: @escaping (AFDataResponse<Any>) -> Void) -> Self
```

### Parameters

  - queue: The queue on which the completion handler is dispatched. `.main` by default.
  - options: The JSON serialization reading options. `.allowFragments` by default.
  - completionHandler: A closure to be executed once the request has finished.

### Returns

The request.

## responseDecodable(of:queue:decoder:completionHandler:)

Adds a handler to be called once the request has finished.

``` swift
@discardableResult public func responseDecodable<T: Decodable>(of type: T.Type = T.self, queue: DispatchQueue = .main, decoder: DataDecoder = JSONDecoder(), completionHandler: @escaping (AFDataResponse<T>) -> Void) -> Self
```

### Parameters

  - type: `Decodable` type to decode from response data.
  - queue: The queue on which the completion handler is dispatched. `.main` by default.
  - decoder: `DataDecoder` to use to decode the response. `JSONDecoder()` by default.
  - completionHandler: A closure to be executed once the request has finished.

### Returns

The request.

## validate(statusCode:)

Validates that the response has a status code in the specified sequence.

``` swift
@discardableResult public func validate<S: Sequence>(statusCode acceptableStatusCodes: S) -> Self where S.Iterator.Element == Int
```

If validation fails, subsequent calls to response handlers will have an associated error.

  - parameter range: The range of acceptable status codes.

### Returns

The request.

## validate(contentType:)

Validates that the response has a content type in the specified sequence.

``` swift
@discardableResult public func validate<S: Sequence>(contentType acceptableContentTypes: @escaping @autoclosure () -> S) -> Self where S.Iterator.Element == String
```

If validation fails, subsequent calls to response handlers will have an associated error.

  - parameter contentType: The acceptable content types, which may specify wildcard types and/or subtypes.

### Returns

The request.

## validate()

Validates that the response has a status code in the default acceptable range of 200...299, and that the content
type matches any specified in the Accept HTTP header field.

``` swift
@discardableResult public func validate() -> Self
```

If validation fails, subsequent calls to response handlers will have an associated error.

### Returns

The request.

## \==(lhs:rhs:)

``` swift
public static func ==(lhs: Request, rhs: Request) -> Bool
```
