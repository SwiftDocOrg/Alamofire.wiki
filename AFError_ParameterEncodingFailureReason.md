# AFError.ParameterEncodingFailureReason

The underlying reason the `.parameterEncodingFailed` error occurred.

``` swift
public enum ParameterEncodingFailureReason
```

## Enumeration Cases

### `missingURL`

The `URLRequest` did not have a `URL` to encode.

``` swift
case missingURL
```

### `jsonEncodingFailed`

JSON serialization failed with an underlying system error during the encoding process.

``` swift
case jsonEncodingFailed(error:​ Error)
```

### `customEncodingFailed`

Custom parameter encoding failed due to the associated `Error`.

``` swift
case customEncodingFailed(error:​ Error)
```
