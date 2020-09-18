# AFError.ServerTrustFailureReason.Output

The output of a server trust evaluation.

``` swift
public struct Output
```

## Properties

### `host`

The host for which the evaluation was performed.

``` swift
let host:​ String
```

### `trust`

The `SecTrust` value which was evaluated.

``` swift
let trust:​ SecTrust
```

### `status`

The `OSStatus` of evaluation operation.

``` swift
let status:​ OSStatus
```

### `result`

The result of the evaluation operation.

``` swift
let result:​ SecTrustResultType
```
