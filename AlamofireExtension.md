# AlamofireExtension

Type that acts as a generic extension point for all `AlamofireExtended` types.

``` swift
public struct AlamofireExtension<ExtendedType>
```

## Generically Constrained Members

### where ExtendedType == \[SecCertificate\]

#### data

All `Data` values for the contained `SecCertificate`s.

``` swift
var data: [Data]
```

#### publicKeys

All public `SecKey` values for the contained `SecCertificate`s.

``` swift
var publicKeys: [SecKey]
```

### where ExtendedType == SecTrust

#### evaluate(afterApplying:)

Evaluates `self` after applying the `SecPolicy` value provided.

``` swift
@available(iOS 12, macOS 10.14, tvOS 12, watchOS 5, *) func evaluate(afterApplying policy: SecPolicy) throws
```

  - Parameter policy: The `SecPolicy` to apply to `self` before evaluation.

##### Throws

Any `Error` from applying the `SecPolicy` or from evaluation.

#### validate(policy:errorProducer:)

Attempts to validate `self` using the `SecPolicy` provided and transforming any error produced using the closure passed.

``` swift
@available(iOS, introduced: 10, deprecated: 12, renamed: "evaluate(afterApplying:)") @available(macOS, introduced: 10.12, deprecated: 10.14, renamed: "evaluate(afterApplying:)") @available(tvOS, introduced: 10, deprecated: 12, renamed: "evaluate(afterApplying:)") @available(watchOS, introduced: 3, deprecated: 5, renamed: "evaluate(afterApplying:)") func validate(policy: SecPolicy, errorProducer: (_ status: OSStatus, _ result: SecTrustResultType) -> Error) throws
```

##### Parameters

  - policy: The `SecPolicy` used to evaluate `self`.
  - errorProducer: The closure used transform the failed `OSStatus` and `SecTrustResultType`.

##### Throws

Any `Error` from applying the `policy`, or the result of `errorProducer` if validation fails.

#### apply(policy:)

Applies a `SecPolicy` to `self`, throwing if it fails.

``` swift
func apply(policy: SecPolicy) throws  -> SecTrust
```

  - Parameter policy: The `SecPolicy`.

##### Throws

An `AFError.serverTrustEvaluationFailed` instance with a `.policyApplicationFailed` reason.

##### Returns

`self`, with the policy applied.

#### evaluate()

Evaluate `self`, throwing an `Error` if evaluation fails.

``` swift
@available(iOS 12, macOS 10.14, tvOS 12, watchOS 5, *) func evaluate() throws
```

##### Throws

`AFError.serverTrustEvaluationFailed` with reason `.trustValidationFailed` and associated error from the underlying evaluation.

#### validate(errorProducer:)

Validate `self`, passing any failure values through `errorProducer`.

``` swift
@available(iOS, introduced: 10, deprecated: 12, renamed: "evaluate()") @available(macOS, introduced: 10.12, deprecated: 10.14, renamed: "evaluate()") @available(tvOS, introduced: 10, deprecated: 12, renamed: "evaluate()") @available(watchOS, introduced: 3, deprecated: 5, renamed: "evaluate()") func validate(errorProducer: (_ status: OSStatus, _ result: SecTrustResultType) -> Error) throws
```

  - Parameter errorProducer: The closure used to transform the failed `OSStatus` and `SecTrustResultType` into an
    `Error`.

##### Throws

The `Error` produced by the `errorProducer` closure.

#### setAnchorCertificates(\_:)

Sets a custom certificate chain on `self`, allowing full validation of a self-signed certificate and its chain.

``` swift
func setAnchorCertificates(_ certificates: [SecCertificate]) throws
```

  - Parameter certificates: The `SecCertificate`s to add to the chain.

##### Throws

Any error produced when applying the new certificate chain.

#### publicKeys

The public keys contained in `self`.

``` swift
var publicKeys: [SecKey]
```

#### certificates

The `SecCertificate`s contained i `self`.

``` swift
var certificates: [SecCertificate]
```

#### certificateData

The `Data` values for all certificates contained in `self`.

``` swift
var certificateData: [Data]
```

#### performDefaultValidation(forHost:)

Validates `self` after applying `SecPolicy.af.default`. This evaluation does not validate the hostname.

``` swift
func performDefaultValidation(forHost host: String) throws
```

  - Parameter host: The hostname, used only in the error output if validation fails.

##### Throws

An `AFError.serverTrustEvaluationFailed` instance with a `.defaultEvaluationFailed` reason.

#### performValidation(forHost:)

Validates `self` after applying `SecPolicy.af.hostname(host)`, which performs the default validation as well as
hostname validation.

``` swift
func performValidation(forHost host: String) throws
```

  - Parameter host: The hostname to use in the validation.

##### Throws

An `AFError.serverTrustEvaluationFailed` instance with a `.defaultEvaluationFailed` reason.

### where ExtendedType == OSStatus

#### isSuccess

Returns whether `self` is `errSecSuccess`.

``` swift
var isSuccess: Bool
```

### where ExtendedType: Bundle

#### certificates

Returns all valid `cer`, `crt`, and `der` certificates in the bundle.

``` swift
var certificates: [SecCertificate]
```

#### publicKeys

Returns all public keys for the valid certificates in the bundle.

``` swift
var publicKeys: [SecKey]
```

#### paths(forResourcesOfTypes:)

Returns all pathnames for the resources identified by the provided file extensions.

``` swift
func paths(forResourcesOfTypes types: [String]) -> [String]
```

  - Parameter types: The filename extensions locate.

##### Returns

All pathnames for the given filename extensions.

### where ExtendedType == SecPolicy

#### \`default\`

Creates a `SecPolicy` instance which will validate server certificates but not require a host name match.

``` swift
let `default` = SecPolicyCreateSSL(true, nil)
```

#### hostname(\_:)

Creates a `SecPolicy` instance which will validate server certificates and much match the provided hostname.

``` swift
static func hostname(_ hostname: String) -> SecPolicy
```

  - Parameter hostname: The hostname to validate against.

##### Returns

The `SecPolicy`.

#### revocation(options:)

Creates a `SecPolicy` which checks the revocation of certificates.

``` swift
static func revocation(options: RevocationTrustEvaluator.Options) throws  -> SecPolicy
```

  - Parameter options: The `RevocationTrustEvaluator.Options` for evaluation.

##### Throws

An `AFError.serverTrustEvaluationFailed` error with reason `.revocationPolicyCreationFailed` if the policy cannot be created.

##### Returns

The `SecPolicy`.

### where ExtendedType: URLSessionConfiguration

#### \`default\`

Alamofire's default configuration. Same as `URLSessionConfiguration.default` but adds Alamofire default
`Accept-Language`, `Accept-Encoding`, and `User-Agent` headers.

``` swift
var `default`: URLSessionConfiguration
```

### where ExtendedType == SecTrustResultType

#### isSuccess

Returns whether `self is `.unspecified`or`.proceed\`.

``` swift
var isSuccess: Bool
```

### where ExtendedType == SecCertificate

#### publicKey

The public key for `self`, if it can be extracted.

``` swift
var publicKey: SecKey?
```
