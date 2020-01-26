# RequestInterceptor

Type that provides both `RequestAdapter` and `RequestRetrier` functionality.

``` swift
public protocol RequestInterceptor: RequestAdapter, RequestRetrier
```

[`RequestAdapter`](RequestAdapter), [`RequestRetrier`](RequestRetrier)

## Conforming Types

\[\`Adapter\`\](Adapter), \[\`Interceptor\`\](Interceptor), \[\`Retrier\`\](Retrier), \[\`RetryPolicy\`\](RetryPolicy)

## Required Methods

## adapt(\_:for:completion:)

``` swift
public func adapt(_ urlRequest: URLRequest, for session: Session, completion: @escaping (Result<URLRequest, Error>) -> Void)
```

## retry(\_:for:dueTo:completion:)

``` swift
public func retry(_ request: Request, for session: Session, dueTo error: Error, completion: @escaping (RetryResult) -> Void)
```
