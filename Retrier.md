# Retrier

Closure-based `RequestRetrier`.

``` swift
open class Retrier: RequestInterceptor
```

[`RequestInterceptor`](RequestInterceptor)

## Initializers

## init(\_:)

Creates an instance using the provided closure.

``` swift
public init(_ retryHandler: @escaping RetryHandler)
```

  - Parameter retryHandler: `RetryHandler` closure to be executed when handling request retry.

## Methods

## retry(\_:for:dueTo:completion:)

``` swift
open func retry(_ request: Request, for session: Session, dueTo error: Error, completion: @escaping (RetryResult) -> Void)
```

## adapt(\_:for:completion:)

``` swift
public func adapt(_ urlRequest: URLRequest, for session: Session, completion: @escaping (Result<URLRequest, Error>) -> Void)
```

## retry(\_:for:dueTo:completion:)

``` swift
public func retry(_ request: Request, for session: Session, dueTo error: Error, completion: @escaping (RetryResult) -> Void)
```
