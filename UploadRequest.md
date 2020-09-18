# UploadRequest

`DataRequest` subclass which handles `Data` upload from memory, file, or stream using `URLSessionUploadTask`.

``` swift
public class UploadRequest:​ DataRequest
```

## Inheritance

[`DataRequest`](./DataRequest)

## Properties

### `upload`

The `UploadableConvertible` value used to produce the `Uploadable` value for this instance.

``` swift
let upload:​ UploadableConvertible
```

### `fileManager`

`FileManager` used to perform cleanup tasks, including the removal of multipart form encoded payloads written
to disk.

``` swift
let fileManager:​ FileManager
```

### `uploadable`

`Uploadable` value used by the instance.

``` swift
var uploadable:​ Uploadable?
```

## Methods

### `cleanup()`

``` swift
public override func cleanup()
```
