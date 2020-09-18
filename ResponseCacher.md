# ResponseCacher

`ResponseCacher` is a convenience `CachedResponseHandler` making it easy to cache, not cache, or modify a cached
response.

``` swift
public struct ResponseCacher
```

## Inheritance

[`CachedResponseHandler`](./CachedResponseHandler)

## Initializers

### `init(behavior:​)`

Creates a `ResponseCacher` instance from the `Behavior`.

``` swift
public init(behavior:​ Behavior)
```

#### Parameters

  - behavior:​ The `Behavior`.

## Properties

### `cache`

Returns a `ResponseCacher` with a follow `Behavior`.

``` swift
let cache
```

### `doNotCache`

Returns a `ResponseCacher` with a do not follow `Behavior`.

``` swift
let doNotCache
```

### `behavior`

The `Behavior` of the `ResponseCacher`.

``` swift
let behavior:​ Behavior
```

## Methods

### `dataTask(_:​willCacheResponse:​completion:​)`

``` swift
public func dataTask(_ task:​ URLSessionDataTask, willCacheResponse response:​ CachedURLResponse, completion:​ @escaping (CachedURLResponse?) -> Void)
```
