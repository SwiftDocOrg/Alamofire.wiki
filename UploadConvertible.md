# UploadConvertible

A type that can be converted to an upload, whether from an `UploadRequest.Uploadable` or `URLRequestConvertible`.

``` swift
public protocol UploadConvertible: UploadableConvertible & URLRequestConvertible
```

`UploadableConvertible & URLRequestConvertible`

## Conforming Types

\[\`MultipartUpload\`\](MultipartUpload), \[\`Session.Upload\`\](Session\_Upload)
