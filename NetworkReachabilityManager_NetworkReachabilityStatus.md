# NetworkReachabilityManager.NetworkReachabilityStatus

<dl>

<dt><code>if("!(os(watchOS) || os(Linux))")</code></dt>

<dd>

Defines the various states of network reachability.

``` swift
public enum NetworkReachabilityStatus
```

</dd>

</dl>

## Nested Types

  - [NetworkReachabilityManager.NetworkReachabilityStatus.ConnectionType](NetworkReachabilityManager_NetworkReachabilityStatus_ConnectionType)

## Enumeration Cases

## unknown

<dl>

<dt><code>if("!(os(watchOS) || os(Linux))")</code></dt>

<dd>

It is unknown whether the network is reachable.

``` swift
case unknown
```

</dd>

</dl>

## notReachable

<dl>

<dt><code>if("!(os(watchOS) || os(Linux))")</code></dt>

<dd>

The network is not reachable.

``` swift
case notReachable
```

</dd>

</dl>

## reachable

<dl>

<dt><code>if("!(os(watchOS) || os(Linux))")</code></dt>

<dd>

The network is reachable on the associated `ConnectionType`.

``` swift
case reachable(: ConnectionType)
```

</dd>

</dl>
