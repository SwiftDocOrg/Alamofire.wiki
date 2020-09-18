# DataResponseSerializer

A `ResponseSerializer` that performs minimal response checking and returns any response data as-is. By default, a
request returning `nil` or no data is considered an error. However, if the response is has a status code valid for
empty responses (`204`, `205`), then an empty `Data` value is returned.

``` swift
public final class DataResponseSerializer:​ ResponseSerializer
```

## Inheritance

[`ResponseSerializer`](./ResponseSerializer)

## Initializers

### `init(dataPreprocessor:​emptyResponseCodes:​emptyRequestMethods:​)`

Creates an instance using the provided values.

``` swift
public init(dataPreprocessor:​ DataPreprocessor = DataResponseSerializer.defaultDataPreprocessor, emptyResponseCodes:​ Set<Int> = DataResponseSerializer.defaultEmptyResponseCodes, emptyRequestMethods:​ Set<HTTPMethod> = DataResponseSerializer.defaultEmptyRequestMethods)
```

#### Parameters

  - dataPreprocessor:​ `DataPreprocessor` used to prepare the received `Data` for serialization.
  - emptyResponseCodes:​ The HTTP response codes for which empty responses are allowed. `[204, 205]` by default.
  - emptyRequestMethods:​ The HTTP request methods for which empty responses are allowed. `[.head]` by default.

## Properties

### `dataPreprocessor`

``` swift
let dataPreprocessor:​ DataPreprocessor
```

### `emptyResponseCodes`

``` swift
let emptyResponseCodes:​ Set<Int>
```

### `emptyRequestMethods`

``` swift
let emptyRequestMethods:​ Set<HTTPMethod>
```

## Methods

### `serialize(request:​response:​data:​error:​)`

``` swift
public func serialize(request:​ URLRequest?, response:​ HTTPURLResponse?, data:​ Data?, error:​ Error?) throws -> Data
```
