# UploadableConvertible

A type that can produce an `UploadRequest.Uploadable` value.

``` swift
public protocol UploadableConvertible
```

## Conforming Types

\[\`UploadRequest.Uploadable\`\](UploadRequest\_Uploadable)

## Required Methods

## createUploadable()

Produces an `UploadRequest.Uploadable` value from the instance.

``` swift
func createUploadable() throws  -> UploadRequest.Uploadable
```

### Throws

Any `Error` produced during creation.

### Returns

The `UploadRequest.Uploadable`.
