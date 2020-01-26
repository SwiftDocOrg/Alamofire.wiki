# AFError

`AFError` is the error type returned by Alamofire. It encompasses a few different types of errors, each with
their own associated reasons.

``` swift
public enum AFError
```

`Error`, `LocalizedError`

## Nested Types

  - [AFError.MultipartEncodingFailureReason](AFError_MultipartEncodingFailureReason)
  - [AFError.ParameterEncodingFailureReason](AFError_ParameterEncodingFailureReason)
  - [AFError.ParameterEncoderFailureReason](AFError_ParameterEncoderFailureReason)
  - [AFError.ResponseValidationFailureReason](AFError_ResponseValidationFailureReason)
  - [AFError.ResponseSerializationFailureReason](AFError_ResponseSerializationFailureReason)
  - [AFError.ServerTrustFailureReason](AFError_ServerTrustFailureReason)
  - [AFError.URLRequestValidationFailureReason](AFError_URLRequestValidationFailureReason)

## Enumeration Cases

## createUploadableFailed

`UploadableConvertible` threw an error in `createUploadable()`.

``` swift
case createUploadableFailed(error: Error)
```

## createURLRequestFailed

`URLRequestConvertible` threw an error in `asURLRequest()`.

``` swift
case createURLRequestFailed(error: Error)
```

## downloadedFileMoveFailed

`SessionDelegate` threw an error while attempting to move downloaded file to destination URL.

``` swift
case downloadedFileMoveFailed(error: Error, source: URL, destination: URL)
```

## explicitlyCancelled

`Request` was explicitly cancelled.

``` swift
case explicitlyCancelled
```

## invalidURL

`URLConvertible` type failed to create a valid `URL`.

``` swift
case invalidURL(url: URLConvertible)
```

## multipartEncodingFailed

Multipart form encoding failed.

``` swift
case multipartEncodingFailed(reason: MultipartEncodingFailureReason)
```

## parameterEncodingFailed

`ParameterEncoding` threw an error during the encoding process.

``` swift
case parameterEncodingFailed(reason: ParameterEncodingFailureReason)
```

## parameterEncoderFailed

`ParameterEncoder` threw an error while running the encoder.

``` swift
case parameterEncoderFailed(reason: ParameterEncoderFailureReason)
```

## requestAdaptationFailed

`RequestAdapter` threw an error during adaptation.

``` swift
case requestAdaptationFailed(error: Error)
```

## requestRetryFailed

`RequestRetrier` threw an error during the request retry process.

``` swift
case requestRetryFailed(retryError: Error, originalError: Error)
```

## responseValidationFailed

Response validation failed.

``` swift
case responseValidationFailed(reason: ResponseValidationFailureReason)
```

## responseSerializationFailed

Response serialization failed.

``` swift
case responseSerializationFailed(reason: ResponseSerializationFailureReason)
```

## serverTrustEvaluationFailed

`ServerTrustEvaluating` instance threw an error during trust evaluation.

``` swift
case serverTrustEvaluationFailed(reason: ServerTrustFailureReason)
```

## sessionDeinitialized

`Session` which issued the `Request` was deinitialized, most likely because its reference went out of scope.

``` swift
case sessionDeinitialized
```

## sessionInvalidated

`Session` was explicitly invalidated, possibly with the `Error` produced by the underlying `URLSession`.

``` swift
case sessionInvalidated(error: Error?)
```

## sessionTaskFailed

`URLSessionTask` completed with error.

``` swift
case sessionTaskFailed(error: Error)
```

## urlRequestValidationFailed

`URLRequest` failed validation.

``` swift
case urlRequestValidationFailed(reason: URLRequestValidationFailureReason)
```

## Properties

## asAFError

Returns the instance cast as an `AFError`.

``` swift
var asAFError: AFError?
```

## errorDescription

``` swift
var errorDescription: String?
```

## isSessionDeinitializedError

Returns whether the instance is `.sessionDeinitialized`.

``` swift
var isSessionDeinitializedError: Bool
```

## isSessionInvalidatedError

Returns whether the instance is `.sessionInvalidated`.

``` swift
var isSessionInvalidatedError: Bool
```

## isExplicitlyCancelledError

Returns whether the instance is `.explicitlyCancelled`.

``` swift
var isExplicitlyCancelledError: Bool
```

## isInvalidURLError

Returns whether the instance is `.invalidURL`.

``` swift
var isInvalidURLError: Bool
```

## isParameterEncodingError

Returns whether the instance is `.parameterEncodingFailed`. When `true`, the `underlyingError` property will
contain the associated value.

``` swift
var isParameterEncodingError: Bool
```

## isParameterEncoderError

Returns whether the instance is `.parameterEncoderFailed`. When `true`, the `underlyingError` property will
contain the associated value.

``` swift
var isParameterEncoderError: Bool
```

## isMultipartEncodingError

Returns whether the instance is `.multipartEncodingFailed`. When `true`, the `url` and `underlyingError`
properties will contain the associated values.

``` swift
var isMultipartEncodingError: Bool
```

## isRequestAdaptationError

Returns whether the instance is `.requestAdaptationFailed`. When `true`, the `underlyingError` property will
contain the associated value.

``` swift
var isRequestAdaptationError: Bool
```

## isResponseValidationError

Returns whether the instance is `.responseValidationFailed`. When `true`, the `acceptableContentTypes`,
`responseContentType`,  `responseCode`, and `underlyingError` properties will contain the associated values.

``` swift
var isResponseValidationError: Bool
```

## isResponseSerializationError

Returns whether the instance is `.responseSerializationFailed`. When `true`, the `failedStringEncoding` and
`underlyingError` properties will contain the associated values.

``` swift
var isResponseSerializationError: Bool
```

## isServerTrustEvaluationError

Returns whether the instance is `.serverTrustEvaluationFailed`. When `true`, the `underlyingError` property will
contain the associated value.

``` swift
var isServerTrustEvaluationError: Bool
```

## isRequestRetryError

Returns whether the instance is `requestRetryFailed`. When `true`, the `underlyingError` property will
contain the associated value.

``` swift
var isRequestRetryError: Bool
```

## isCreateUploadableError

Returns whether the instance is `createUploadableFailed`. When `true`, the `underlyingError` property will
contain the associated value.

``` swift
var isCreateUploadableError: Bool
```

## isCreateURLRequestError

Returns whether the instance is `createURLRequestFailed`. When `true`, the `underlyingError` property will
contain the associated value.

``` swift
var isCreateURLRequestError: Bool
```

## isDownloadedFileMoveError

Returns whether the instance is `downloadedFileMoveFailed`. When `true`, the `destination` and `underlyingError` properties will
contain the associated values.

``` swift
var isDownloadedFileMoveError: Bool
```

## isSessionTaskError

Returns whether the instance is `createURLRequestFailed`. When `true`, the `underlyingError` property will
contain the associated value.

``` swift
var isSessionTaskError: Bool
```

## urlConvertible

The `URLConvertible` associated with the error.

``` swift
var urlConvertible: URLConvertible?
```

## url

The `URL` associated with the error.

``` swift
var url: URL?
```

## underlyingError

The underlying `Error` responsible for generating the failure associated with `.sessionInvalidated`,
`.parameterEncodingFailed`, `.parameterEncoderFailed`, `.multipartEncodingFailed`, `.requestAdaptationFailed`,
`.responseSerializationFailed`, `.requestRetryFailed` errors.

``` swift
var underlyingError: Error?
```

## acceptableContentTypes

The acceptable `Content-Type`s of a `.responseValidationFailed` error.

``` swift
var acceptableContentTypes: [String]?
```

## responseContentType

The response `Content-Type` of a `.responseValidationFailed` error.

``` swift
var responseContentType: String?
```

## responseCode

The response code of a `.responseValidationFailed` error.

``` swift
var responseCode: Int?
```

## failedStringEncoding

The `String.Encoding` associated with a failed `.stringResponse()` call.

``` swift
var failedStringEncoding: String.Encoding?
```

## sourceURL

The `source` URL of a `.downloadedFileMoveFailed` error.

``` swift
var sourceURL: URL?
```

## destinationURL

The `destination` URL of a `.downloadedFileMoveFailed` error.

``` swift
var destinationURL: URL?
```

## Methods

## asAFError(orFailWith:file:line:)

Returns the instance cast as an `AFError`. If casting fails, a `fatalError` with the specified `message` is thrown.

``` swift
public func asAFError(orFailWith message: @autoclosure () -> String, file: StaticString = #file, line: UInt = #line) -> AFError
```
