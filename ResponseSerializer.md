# ResponseSerializer

A serializer that can handle both data and download responses.

``` swift
public protocol ResponseSerializer:​ DataResponseSerializerProtocol & DownloadResponseSerializerProtocol
```

## Inheritance

[`DataResponseSerializerProtocol`](./DataResponseSerializerProtocol), [`DownloadResponseSerializerProtocol`](./DownloadResponseSerializerProtocol)

## Requirements

## dataPreprocessor

`DataPreprocessor` used to prepare incoming `Data` for serialization.

``` swift
var dataPreprocessor:​ DataPreprocessor
```

## emptyRequestMethods

`HTTPMethod`s for which empty response bodies are considered appropriate.

``` swift
var emptyRequestMethods:​ Set<HTTPMethod>
```

## emptyResponseCodes

HTTP response codes for which empty response bodies are considered appropriate.

``` swift
var emptyResponseCodes:​ Set<Int>
```
