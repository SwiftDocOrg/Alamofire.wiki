# URLEncodedFormEncoder.Error

`URLEncodedFormEncoder` error.

``` swift
public enum Error
```

## Inheritance

`Swift.Error`

## Enumeration Cases

### `invalidRootObject`

An invalid root object was created by the encoder. Only keyed values are valid.

``` swift
case invalidRootObject(:​ String)
```

## Properties

### `asAFError`

Returns the instance cast as an `AFError`.

``` swift
var asAFError:​ AFError?
```

## Methods

### `asAFError(orFailWith:​file:​line:​)`

Returns the instance cast as an `AFError`. If casting fails, a `fatalError` with the specified `message` is thrown.

``` swift
public func asAFError(orFailWith message:​ @autoclosure () -> String, file:​ StaticString = #file, line:​ UInt = #line) -> AFError
```
