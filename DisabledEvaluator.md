# DisabledEvaluator

Disables all evaluation which in turn will always consider any server trust as valid.

``` swift
public final class DisabledEvaluator:​ ServerTrustEvaluating
```

**THIS EVALUATOR SHOULD NEVER BE USED IN PRODUCTION\!**

## Inheritance

[`ServerTrustEvaluating`](./ServerTrustEvaluating)

## Initializers

### `init()`

Creates an instance.

``` swift
public init()
```

## Methods

### `evaluate(_:​forHost:​)`

``` swift
public func evaluate(_ trust:​ SecTrust, forHost host:​ String) throws
```
