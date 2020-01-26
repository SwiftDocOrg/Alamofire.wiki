# Adapter

Closure-based `RequestAdapter`.

``` swift
open class Adapter: RequestInterceptor
```

[`RequestInterceptor`](RequestInterceptor)

## Initializers

## init(\_:)

Creates an instance using the provided closure.

``` swift
public init(_ adaptHandler: @escaping AdaptHandler)
```

  - Parameter adaptHandler: `AdaptHandler` closure to be executed when handling request adaptation.

## Methods

## adapt(\_:for:completion:)

``` swift
open func adapt(_ urlRequest: URLRequest, for session: Session, completion: @escaping (Result<URLRequest, Error>) -> Void)
```

## adapt(\_:for:completion:)

``` swift
public func adapt(_ urlRequest: URLRequest, for session: Session, completion: @escaping (Result<URLRequest, Error>) -> Void)
```

## retry(\_:for:dueTo:completion:)

``` swift
public func retry(_ request: Request, for session: Session, dueTo error: Error, completion: @escaping (RetryResult) -> Void)
```
