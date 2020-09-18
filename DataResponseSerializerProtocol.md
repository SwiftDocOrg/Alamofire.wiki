# DataResponseSerializerProtocol

The type to which all data response serializers must conform in order to serialize a response.

``` swift
public protocol DataResponseSerializerProtocol
```

## Requirements

## serialize(request:​response:​data:​error:​)

Serialize the response `Data` into the provided type..

``` swift
func serialize(request:​ URLRequest?, response:​ HTTPURLResponse?, data:​ Data?, error:​ Error?) throws -> SerializedObject
```

### Parameters

  - request:​ `URLRequest` which was used to perform the request, if any.
  - response:​ `HTTPURLResponse` received from the server, if any.
  - data:​ `Data` returned from the server, if any.
  - error:​ `Error` produced by Alamofire or the underlying `URLSession` during the request.

### Throws

Any `Error` produced during serialization.

### Returns

The `SerializedObject`.
