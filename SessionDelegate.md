# SessionDelegate

Class which implements the various `URLSessionDelegate` methods to connect various Alamofire features.

``` swift
open class SessionDelegate:​ NSObject
```

## Inheritance

`NSObject`, `URLSessionDataDelegate`, `URLSessionDelegate`, `URLSessionDownloadDelegate`, `URLSessionTaskDelegate`

## Initializers

### `init(fileManager:​)`

Creates an instance from the given `FileManager`.

``` swift
public init(fileManager:​ FileManager = .default)
```

#### Parameters

  - fileManager:​ `FileManager` to use for underlying file management, such as moving downloaded files. `.default` by default.

## Methods

### `urlSession(_:​didBecomeInvalidWithError:​)`

``` swift
open func urlSession(_ session:​ URLSession, didBecomeInvalidWithError error:​ Error?)
```

### `urlSession(_:​task:​didReceive:​completionHandler:​)`

``` swift
open func urlSession(_ session:​ URLSession, task:​ URLSessionTask, didReceive challenge:​ URLAuthenticationChallenge, completionHandler:​ @escaping (URLSession.AuthChallengeDisposition, URLCredential?) -> Void)
```

### `urlSession(_:​task:​didSendBodyData:​totalBytesSent:​totalBytesExpectedToSend:​)`

``` swift
open func urlSession(_ session:​ URLSession, task:​ URLSessionTask, didSendBodyData bytesSent:​ Int64, totalBytesSent:​ Int64, totalBytesExpectedToSend:​ Int64)
```

### `urlSession(_:​task:​needNewBodyStream:​)`

``` swift
open func urlSession(_ session:​ URLSession, task:​ URLSessionTask, needNewBodyStream completionHandler:​ @escaping (InputStream?) -> Void)
```

### `urlSession(_:​task:​willPerformHTTPRedirection:​newRequest:​completionHandler:​)`

``` swift
open func urlSession(_ session:​ URLSession, task:​ URLSessionTask, willPerformHTTPRedirection response:​ HTTPURLResponse, newRequest request:​ URLRequest, completionHandler:​ @escaping (URLRequest?) -> Void)
```

### `urlSession(_:​task:​didFinishCollecting:​)`

``` swift
open func urlSession(_ session:​ URLSession, task:​ URLSessionTask, didFinishCollecting metrics:​ URLSessionTaskMetrics)
```

### `urlSession(_:​task:​didCompleteWithError:​)`

``` swift
open func urlSession(_ session:​ URLSession, task:​ URLSessionTask, didCompleteWithError error:​ Error?)
```

### `urlSession(_:​taskIsWaitingForConnectivity:​)`

``` swift
@available(macOS 10.13, iOS 11.0, tvOS 11.0, watchOS 4.0, *) open func urlSession(_ session:​ URLSession, taskIsWaitingForConnectivity task:​ URLSessionTask)
```

### `urlSession(_:​dataTask:​didReceive:​)`

``` swift
open func urlSession(_ session:​ URLSession, dataTask:​ URLSessionDataTask, didReceive data:​ Data)
```

### `urlSession(_:​dataTask:​willCacheResponse:​completionHandler:​)`

``` swift
open func urlSession(_ session:​ URLSession, dataTask:​ URLSessionDataTask, willCacheResponse proposedResponse:​ CachedURLResponse, completionHandler:​ @escaping (CachedURLResponse?) -> Void)
```

### `urlSession(_:​downloadTask:​didResumeAtOffset:​expectedTotalBytes:​)`

``` swift
open func urlSession(_ session:​ URLSession, downloadTask:​ URLSessionDownloadTask, didResumeAtOffset fileOffset:​ Int64, expectedTotalBytes:​ Int64)
```

### `urlSession(_:​downloadTask:​didWriteData:​totalBytesWritten:​totalBytesExpectedToWrite:​)`

``` swift
open func urlSession(_ session:​ URLSession, downloadTask:​ URLSessionDownloadTask, didWriteData bytesWritten:​ Int64, totalBytesWritten:​ Int64, totalBytesExpectedToWrite:​ Int64)
```

### `urlSession(_:​downloadTask:​didFinishDownloadingTo:​)`

``` swift
open func urlSession(_ session:​ URLSession, downloadTask:​ URLSessionDownloadTask, didFinishDownloadingTo location:​ URL)
```
