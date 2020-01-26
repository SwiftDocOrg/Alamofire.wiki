# NetworkReachabilityManager

<dl>

<dt><code>if("!(os(watchOS) || os(Linux))")</code></dt>

<dd>

The `NetworkReachabilityManager` class listens for reachability changes of hosts and addresses for both cellular and
WiFi network interfaces.

``` swift
open class NetworkReachabilityManager
```

Reachability can be used to determine background information about why a network operation failed, or to retry
network requests when a connection is established. It should not be used to prevent a user from initiating a network
request, as it's possible that an initial request may be required to establish reachability.

</dd>

</dl>

## Nested Types

  - [NetworkReachabilityManager.NetworkReachabilityStatus](NetworkReachabilityManager_NetworkReachabilityStatus)
  - [NetworkReachabilityManager.MutableState](NetworkReachabilityManager_MutableState)

## Nested Type Aliases

## Listener

<dl>

<dt><code>if("!(os(watchOS) || os(Linux))")</code></dt>

<dd>

A closure executed when the network reachability status changes. The closure takes a single argument: the
network reachability status.

``` swift
Typealias(context: Optional("NetworkReachabilityManager"), attributes: [], modifiers: [public], keyword: "typealias", name: "Listener", initializedType: Optional("(NetworkReachabilityStatus) -> Void"), genericParameters: [], genericRequirements: [])
```

</dd>

</dl>

## Initializers

## init?(host:)

<dl>

<dt><code>if("!(os(watchOS) || os(Linux))")</code></dt>

<dd>

Creates an instance with the specified host.

``` swift
public convenience init?(host: String)
```

> Note: The `host` value must *not* contain a scheme, just the hostname.

### Parameters

  - host: Host used to evaluate network reachability. Must *not* include the scheme (e.g. `https`).

</dd>

</dl>

## init?()

<dl>

<dt><code>if("!(os(watchOS) || os(Linux))")</code></dt>

<dd>

Creates an instance that monitors the address 0.0.0.0.

``` swift
public convenience init?()
```

Reachability treats the 0.0.0.0 address as a special token that causes it to monitor the general routing
status of the device, both IPv4 and IPv6.

</dd>

</dl>

## Properties

## \`default\`

<dl>

<dt><code>if("!(os(watchOS) || os(Linux))")</code></dt>

<dd>

Default `NetworkReachabilityManager` for the zero address and a `listenerQueue` of `.main`.

``` swift
let `default` = NetworkReachabilityManager()
```

</dd>

</dl>

## isReachable

<dl>

<dt><code>if("!(os(watchOS) || os(Linux))")</code></dt>

<dd>

Whether the network is currently reachable.

``` swift
var isReachable: Bool
```

</dd>

</dl>

## isReachableOnCellular

<dl>

<dt><code>if("!(os(watchOS) || os(Linux))")</code></dt>

<dd>

Whether the network is currently reachable over the cellular interface.

``` swift
var isReachableOnCellular: Bool
```

> Note: Using this property to decide whether to make a high or low bandwidth request is not recommended. Instead, set the `allowsCellularAccess` on any `URLRequest`s being issued.

</dd>

</dl>

## isReachableOnEthernetOrWiFi

<dl>

<dt><code>if("!(os(watchOS) || os(Linux))")</code></dt>

<dd>

Whether the network is currently reachable over Ethernet or WiFi interface.

``` swift
var isReachableOnEthernetOrWiFi: Bool
```

</dd>

</dl>

## reachabilityQueue

<dl>

<dt><code>if("!(os(watchOS) || os(Linux))")</code></dt>

<dd>

`DispatchQueue` on which reachability will update.

``` swift
let reachabilityQueue = DispatchQueue(label: "org.alamofire.reachabilityQueue")
```

</dd>

</dl>

## flags

<dl>

<dt><code>if("!(os(watchOS) || os(Linux))")</code></dt>

<dd>

Flags of the current reachability type, if any.

``` swift
var flags: SCNetworkReachabilityFlags?
```

</dd>

</dl>

## status

<dl>

<dt><code>if("!(os(watchOS) || os(Linux))")</code></dt>

<dd>

The current network reachability status.

``` swift
var status: NetworkReachabilityStatus
```

</dd>

</dl>

## Methods

## startListening(onQueue:onUpdatePerforming:)

<dl>

<dt><code>if("!(os(watchOS) || os(Linux))")</code></dt>

<dd>

Starts listening for changes in network reachability status.

``` swift
@discardableResult open func startListening(onQueue queue: DispatchQueue = .main, onUpdatePerforming listener: @escaping Listener) -> Bool
```

> Note: Stops and removes any existing listener.

### Parameters

  - queue: `DispatchQueue` on which to call the `listener` closure. `.main` by default.
  - listener: `Listener` closure called when reachability changes.

### Returns

`true` if listening was started successfully, `false` otherwise.

</dd>

</dl>

## stopListening()

<dl>

<dt><code>if("!(os(watchOS) || os(Linux))")</code></dt>

<dd>

Stops listening for changes in network reachability status.

``` swift
open func stopListening()
```

</dd>

</dl>
