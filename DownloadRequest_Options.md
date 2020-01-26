# DownloadRequest.Options

A set of options to be executed prior to moving a downloaded file from the temporary `URL` to the destination
`URL`.

``` swift
public struct Options: OptionSet
```

`OptionSet`

## Initializers

## init(rawValue:)

``` swift
public init(rawValue: Int)
```

## Properties

## createIntermediateDirectories

Specifies that intermediate directories for the destination URL should be created.

``` swift
let createIntermediateDirectories = Options(rawValue: 1 << 0)
```

## removePreviousFile

Specifies that any previous file at the destination `URL` should be removed.

``` swift
let removePreviousFile = Options(rawValue: 1 << 1)
```

## rawValue

Returns the raw bitmask value of the option and satisfies the `RawRepresentable` protocol.

``` swift
let rawValue: Int
```
