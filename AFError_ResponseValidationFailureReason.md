# AFError.ResponseValidationFailureReason

The underlying reason the `.responseValidationFailed` error occurred.

``` swift
public enum ResponseValidationFailureReason
```

## Enumeration Cases

### `dataFileNil`

The data file containing the server response did not exist.

``` swift
case dataFileNil
```

### `dataFileReadFailed`

The data file containing the server response at the associated `URL` could not be read.

``` swift
case dataFileReadFailed(at:​ URL)
```

### `missingContentType`

The response did not contain a `Content-Type` and the `acceptableContentTypes` provided did not contain a
wildcard type.

``` swift
case missingContentType(acceptableContentTypes:​ [String])
```

### `unacceptableContentType`

The response `Content-Type` did not match any type in the provided `acceptableContentTypes`.

``` swift
case unacceptableContentType(acceptableContentTypes:​ [String], responseContentType:​ String)
```

### `unacceptableStatusCode`

The response status code was not acceptable.

``` swift
case unacceptableStatusCode(code:​ Int)
```

### `customValidationFailed`

Custom response validation failed due to the associated `Error`.

``` swift
case customValidationFailed(error:​ Error)
```
