# RevocationTrustEvaluator.Options

Represents the options to be use when evaluating the status of a certificate.
Only Revocation Policy Constants are valid, and can be found in [Apple's documentation](https://developer.apple.com/documentation/security/certificate_key_and_trust_services/policies/1563600-revocation_policy_constants).

``` swift
public struct Options: OptionSet
```

`OptionSet`

## Initializers

## init(rawValue:)

Creates an `Options` value with the given `CFOptionFlags`.

``` swift
public init(rawValue: CFOptionFlags)
```

  - Parameter rawValue: The `CFOptionFlags` value to initialize with.

## Properties

## crl

Perform revocation checking using the CRL (Certification Revocation List) method.

``` swift
let crl = Options(rawValue: kSecRevocationCRLMethod)
```

## networkAccessDisabled

Consult only locally cached replies; do not use network access.

``` swift
let networkAccessDisabled = Options(rawValue: kSecRevocationNetworkAccessDisabled)
```

## ocsp

Perform revocation checking using OCSP (Online Certificate Status Protocol).

``` swift
let ocsp = Options(rawValue: kSecRevocationOCSPMethod)
```

## preferCRL

Prefer CRL revocation checking over OCSP; by default, OCSP is preferred.

``` swift
let preferCRL = Options(rawValue: kSecRevocationPreferCRL)
```

## requirePositiveResponse

Require a positive response to pass the policy. If the flag is not set, revocation checking is done on a
"best attempt" basis, where failure to reach the server is not considered fatal.

``` swift
let requirePositiveResponse = Options(rawValue: kSecRevocationRequirePositiveResponse)
```

## any

Perform either OCSP or CRL checking. The checking is performed according to the method(s) specified in the
certificate and the value of `preferCRL`.

``` swift
let any = Options(rawValue: kSecRevocationUseAnyAvailableMethod)
```

## rawValue

The raw value of the option.

``` swift
let rawValue: CFOptionFlags
```
