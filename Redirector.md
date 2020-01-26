# Redirector

`Redirector` is a convenience `RedirectHandler` making it easy to follow, not follow, or modify a redirect.

``` swift
public struct Redirector
```

[`RedirectHandler`](RedirectHandler)

## Nested Types

  - [Redirector.Behavior](Redirector_Behavior)

## Initializers

## init(behavior:)

Creates a `Redirector` instance from the `Behavior`.

``` swift
public init(behavior: Behavior)
```

  - Parameter behavior: The `Behavior`.

## Properties

## follow

Returns a `Redirector` with a `.follow` `Behavior`.

``` swift
let follow = Redirector(behavior: .follow)
```

## doNotFollow

Returns a `Redirector` with a `.doNotFollow` `Behavior`.

``` swift
let doNotFollow = Redirector(behavior: .doNotFollow)
```

## behavior

The `Behavior` of the `Redirector`.

``` swift
let behavior: Behavior
```

## Methods

## task(\_:willBeRedirectedTo:for:completion:)

``` swift
public func task(_ task: URLSessionTask, willBeRedirectedTo request: URLRequest, for response: HTTPURLResponse, completion: @escaping (URLRequest?) -> Void)
```
