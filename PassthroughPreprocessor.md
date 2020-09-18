# PassthroughPreprocessor

`DataPreprocessor` that returns passed `Data` without any transform.

``` swift
public struct PassthroughPreprocessor:​ DataPreprocessor
```

## Inheritance

[`DataPreprocessor`](./DataPreprocessor)

## Initializers

### `init()`

``` swift
public init()
```

## Methods

### `preprocess(_:​)`

``` swift
public func preprocess(_ data:​ Data) throws -> Data
```
