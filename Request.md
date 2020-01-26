# Request

`Request` is the common superclass of all Alamofire request types and provides common state, delegate, and callback
handling.

``` swift
public class Request
```

`CustomStringConvertible`, `Equatable`, `Hashable`

## Nested Types

  - [Request.State](Request_State)
  - [Request.MutableState](Request_MutableState)
  - Request.MIMEType

## Nested Type Aliases

## ProgressHandler

Closure type executed when monitoring the upload or download progress of a request.

``` swift
Typealias(context: Optional("Request"), attributes: [], modifiers: [public], keyword: "typealias", name: "ProgressHandler", initializedType: Optional("(Progress) -> Void"), genericParameters: [], genericRequirements: [])
```

## ValidationResult

Used to represent whether a validation succeeded or failed.

``` swift
Typealias(context: Optional("Request"), attributes: [], modifiers: [public], keyword: "typealias", name: "ValidationResult", initializedType: Optional("Result<Void, Error>"), genericParameters: [], genericRequirements: [])
```

## Properties

## id

`UUID` providing a unique identifier for the `Request`, used in the `Hashable` and `Equatable` conformances.

``` swift
let id: UUID
```

## underlyingQueue

The serial queue for all internal async actions.

``` swift
let underlyingQueue: DispatchQueue
```

## serializationQueue

The queue used for all serialization actions. By default it's a serial queue that targets `underlyingQueue`.

``` swift
let serializationQueue: DispatchQueue
```

## eventMonitor

`EventMonitor` used for event callbacks.

``` swift
let eventMonitor: EventMonitor?
```

## interceptor

The `Request`'s interceptor.

``` swift
let interceptor: RequestInterceptor?
```

## delegate

The `Request`'s delegate.

``` swift
var delegate: RequestDelegate?
```

## state

`State` of the `Request`.

``` swift
var state: State
```

## isInitialized

Returns whether `state` is `.initialized`.

``` swift
var isInitialized: Bool
```

## isResumed

Returns whether `state is `.resumed\`.

``` swift
var isResumed: Bool
```

## isSuspended

Returns whether `state` is `.suspended`.

``` swift
var isSuspended: Bool
```

## isCancelled

Returns whether `state` is `.cancelled`.

``` swift
var isCancelled: Bool
```

## isFinished

Returns whether `state` is `.finished`.

``` swift
var isFinished: Bool
```

## uploadProgress

`Progress` of the upload of the body of the executed `URLRequest`. Reset to `0` if the `Request` is retried.

``` swift
let uploadProgress = Progress(totalUnitCount: 0)
```

## downloadProgress

`Progress` of the download of any response data. Reset to `0` if the `Request` is retried.

``` swift
let downloadProgress = Progress(totalUnitCount: 0)
```

## redirectHandler

`RedirectHandler` set on the instance.

``` swift
var redirectHandler: RedirectHandler?
```

## cachedResponseHandler

`CachedResponseHandler` set on the instance.

``` swift
var cachedResponseHandler: CachedResponseHandler?
```

## credential

`URLCredential` used for authentication challenges. Created by calling one of the `authenticate` methods.

``` swift
var credential: URLCredential?
```

## requests

All `URLRequests` created on behalf of the `Request`, including original and adapted requests.

``` swift
var requests: [URLRequest]
```

## firstRequest

First `URLRequest` created on behalf of the `Request`. May not be the first one actually executed.

``` swift
var firstRequest: URLRequest?
```

## lastRequest

Last `URLRequest` created on behalf of the `Request`.

``` swift
var lastRequest: URLRequest?
```

## request

Current `URLRequest` created on behalf of the `Request`.

``` swift
var request: URLRequest?
```

## performedRequests

`URLRequest`s from all of the `URLSessionTask`s executed on behalf of the `Request`. May be different from
`requests` due to `URLSession` manipulation.

``` swift
var performedRequests: [URLRequest]
```

## response

`HTTPURLResponse` received from the server, if any. If the `Request` was retried, this is the response of the
last `URLSessionTask`.

``` swift
var response: HTTPURLResponse?
```

## tasks

All `URLSessionTask`s created on behalf of the `Request`.

``` swift
var tasks: [URLSessionTask]
```

## firstTask

First `URLSessionTask` created on behalf of the `Request`.

``` swift
var firstTask: URLSessionTask?
```

## lastTask

Last `URLSessionTask` crated on behalf of the `Request`.

``` swift
var lastTask: URLSessionTask?
```

## task

Current `URLSessionTask` created on behalf of the `Request`.

``` swift
var task: URLSessionTask?
```

## allMetrics

All `URLSessionTaskMetrics` gathered on behalf of the `Request`. Should correspond to the `tasks` created.

``` swift
var allMetrics: [URLSessionTaskMetrics]
```

## firstMetrics

First `URLSessionTaskMetrics` gathered on behalf of the `Request`.

``` swift
var firstMetrics: URLSessionTaskMetrics?
```

## lastMetrics

Last `URLSessionTaskMetrics` gathered on behalf of the `Request`.

``` swift
var lastMetrics: URLSessionTaskMetrics?
```

## metrics

Current `URLSessionTaskMetrics` gathered on behalf of the `Request`.

``` swift
var metrics: URLSessionTaskMetrics?
```

## retryCount

Number of times the `Request` has been retried.

``` swift
var retryCount: Int
```

## error

`Error` returned from Alamofire internally, from the network request directly, or any validators executed.

``` swift
var error: AFError?
```

## description

A textual representation of this instance, including the `HTTPMethod` and `URL` if the `URLRequest` has been
created, as well as the response status code, if a response has been received.

``` swift
var description: String
```

## didResumeNotification

Posted when a `Request` is resumed. The `Notification` contains the resumed `Request`.

``` swift
let didResumeNotification = Notification.Name(rawValue: "org.alamofire.notification.name.request.didResume")
```

## didSuspendNotification

Posted when a `Request` is suspended. The `Notification` contains the suspended `Request`.

``` swift
let didSuspendNotification = Notification.Name(rawValue: "org.alamofire.notification.name.request.didSuspend")
```

## didCancelNotification

Posted when a `Request` is cancelled. The `Notification` contains the cancelled `Request`.

``` swift
let didCancelNotification = Notification.Name(rawValue: "org.alamofire.notification.name.request.didCancel")
```

## didFinishNotification

Posted when a `Request` is finished. The `Notification` contains the completed `Request`.

``` swift
let didFinishNotification = Notification.Name(rawValue: "org.alamofire.notification.name.request.didFinish")
```

## didResumeTaskNotification

Posted when a `URLSessionTask` is resumed. The `Notification` contains the `Request` associated with the `URLSessionTask`.

``` swift
let didResumeTaskNotification = Notification.Name(rawValue: "org.alamofire.notification.name.request.didResumeTask")
```

## didSuspendTaskNotification

Posted when a `URLSessionTask` is suspended. The `Notification` contains the `Request` associated with the `URLSessionTask`.

``` swift
let didSuspendTaskNotification = Notification.Name(rawValue: "org.alamofire.notification.name.request.didSuspendTask")
```

## didCancelTaskNotification

Posted when a `URLSessionTask` is cancelled. The `Notification` contains the `Request` associated with the `URLSessionTask`.

``` swift
let didCancelTaskNotification = Notification.Name(rawValue: "org.alamofire.notification.name.request.didCancelTask")
```

## didCompleteTaskNotification

Posted when a `URLSessionTask` is completed. The `Notification` contains the `Request` associated with the `URLSessionTask`.

``` swift
let didCompleteTaskNotification = Notification.Name(rawValue: "org.alamofire.notification.name.request.didCompleteTask")
```

## Methods

## cancel()

Cancels the instance. Once cancelled, a `Request` can no longer be resumed or suspended.

``` swift
@discardableResult public func cancel() -> Self
```

### Returns

The instance.

## suspend()

Suspends the instance.

``` swift
@discardableResult public func suspend() -> Self
```

### Returns

The instance.

## resume()

Resumes the instance.

``` swift
@discardableResult public func resume() -> Self
```

### Returns

The instance.

## authenticate(username:password:persistence:)

Associates a credential using the provided values with the instance.

``` swift
@discardableResult public func authenticate(username: String, password: String, persistence: URLCredential.Persistence = .forSession) -> Self
```

### Parameters

  - username: The username.
  - password: The password.
  - persistence: The `URLCredential.Persistence` for the created `URLCredential`. `.forSession` by default.

### Returns

The instance.

## authenticate(with:)

Associates the provided credential with the instance.

``` swift
@discardableResult public func authenticate(with credential: URLCredential) -> Self
```

  - Parameter credential: The `URLCredential`.

### Returns

The instance.

## downloadProgress(queue:closure:)

Sets a closure to be called periodically during the lifecycle of the instance as data is read from the server.

``` swift
@discardableResult public func downloadProgress(queue: DispatchQueue = .main, closure: @escaping ProgressHandler) -> Self
```

> Note: Only the last closure provided is used.

### Parameters

  - queue: The `DispatchQueue` to execute the closure on. `.main` by default.
  - closure: The closure to be executed periodically as data is read from the server.

### Returns

The instance.

## uploadProgress(queue:closure:)

Sets a closure to be called periodically during the lifecycle of the instance as data is sent to the server.

``` swift
@discardableResult public func uploadProgress(queue: DispatchQueue = .main, closure: @escaping ProgressHandler) -> Self
```

> Note: Only the last closure provided is used.

### Parameters

  - queue: The `DispatchQueue` to execute the closure on. `.main` by default.
  - closure: The closure to be executed periodically as data is sent to the server.

### Returns

The instance.

## redirect(using:)

Sets the redirect handler for the instance which will be used if a redirect response is encountered.

``` swift
@discardableResult public func redirect(using handler: RedirectHandler) -> Self
```

> Note: Attempting to set the redirect handler more than once is a logic error and will crash.

  - Parameter handler: The `RedirectHandler`.

### Returns

The instance.

## cacheResponse(using:)

Sets the cached response handler for the `Request` which will be used when attempting to cache a response.

``` swift
@discardableResult public func cacheResponse(using handler: CachedResponseHandler) -> Self
```

> Note: Attempting to set the cache handler more than once is a logic error and will crash.

  - Parameter handler: The `CachedResponseHandler`.

### Returns

The instance.

## cURLDescription(calling:)

Sets a handler to be called when the cURL description of the request is available.

``` swift
@discardableResult public func cURLDescription(calling handler: @escaping (String) -> Void) -> Self
```

> Note: When waiting for a `Request`'s `URLRequest` to be created, only the last `handler` will be called.

  - Parameter handler: Closure to be called when the cURL description is available.

### Returns

The instance.

## cURLDescription()

cURL representation of the instance.

``` swift
public func cURLDescription() -> String
```

### Returns

The cURL equivalent of the instance.

## \==(lhs:rhs:)

``` swift
public static func ==(lhs: Request, rhs: Request) -> Bool
```

## hash(into:)

``` swift
public func hash(into hasher: inout Hasher)
```
