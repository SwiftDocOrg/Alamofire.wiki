# Types

<dl>
    <dt class="enumeration">
    <a href="AFError" title="enumeration - AFError">
        AFError
    </a>
</dt>
<dd>
    <p><code>AFError</code> is the error type returned by Alamofire. It encompasses a few different types of errors, each with
their own associated reasons.</p>

</dd>
<dt class="enumeration">
    <a href="AFError_MultipartEncodingFailureReason" title="enumeration - AFError.MultipartEncodingFailureReason">
        AFError.​Multipart​Encoding​Failure​Reason
    </a>
</dt>
<dd>
    <p>The underlying reason the <code>.multipartEncodingFailed</code> error occurred.</p>

</dd>
<dt class="enumeration">
    <a href="AFError_ParameterEncodingFailureReason" title="enumeration - AFError.ParameterEncodingFailureReason">
        AFError.​Parameter​Encoding​Failure​Reason
    </a>
</dt>
<dd>
    <p>The underlying reason the <code>.parameterEncodingFailed</code> error occurred.</p>

</dd>
<dt class="enumeration">
    <a href="AFError_ParameterEncoderFailureReason" title="enumeration - AFError.ParameterEncoderFailureReason">
        AFError.​Parameter​Encoder​Failure​Reason
    </a>
</dt>
<dd>
    <p>The underlying reason the <code>.parameterEncoderFailed</code> error occurred.</p>

</dd>
<dt class="enumeration">
    <a href="AFError_ParameterEncoderFailureReason_RequiredComponent" title="enumeration - AFError.ParameterEncoderFailureReason.RequiredComponent">
        AFError.​Parameter​Encoder​Failure​Reason.​Required​Component
    </a>
</dt>
<dd>
    <p>Possible missing components.</p>

</dd>
<dt class="enumeration">
    <a href="AFError_ResponseValidationFailureReason" title="enumeration - AFError.ResponseValidationFailureReason">
        AFError.​Response​Validation​Failure​Reason
    </a>
</dt>
<dd>
    <p>The underlying reason the <code>.responseValidationFailed</code> error occurred.</p>

</dd>
<dt class="enumeration">
    <a href="AFError_ResponseSerializationFailureReason" title="enumeration - AFError.ResponseSerializationFailureReason">
        AFError.​Response​Serialization​Failure​Reason
    </a>
</dt>
<dd>
    <p>The underlying reason the response serialization error occurred.</p>

</dd>
<dt class="enumeration">
    <a href="AFError_ServerTrustFailureReason" title="enumeration - AFError.ServerTrustFailureReason">
        AFError.​Server​Trust​Failure​Reason
    </a>
</dt>
<dd>
    <p>Underlying reason a server trust evaluation error occurred.</p>

</dd>
<dt class="structure">
    <a href="AFError_ServerTrustFailureReason_Output" title="structure - AFError.ServerTrustFailureReason.Output">
        AFError.​Server​Trust​Failure​Reason.​Output
    </a>
</dt>
<dd>
    <p>The output of a server trust evaluation.</p>

</dd>
<dt class="enumeration">
    <a href="AFError_URLRequestValidationFailureReason" title="enumeration - AFError.URLRequestValidationFailureReason">
        AFError.​URLRequest​Validation​Failure​Reason
    </a>
</dt>
<dd>
    <p>The underlying reason the <code>.urlRequestValidationFailed</code></p>

</dd>
<dt class="enumeration">
    <a href="AF" title="enumeration - AF">
        AF
    </a>
</dt>
<dd>
    <p>Global namespace containing API for the <code>default</code> <code>Session</code> instance.</p>

</dd>
<dt class="structure">
    <a href="AlamofireExtension" title="structure - AlamofireExtension">
        Alamofire​Extension
    </a>
</dt>
<dd>
    <p>Type that acts as a generic extension point for all <code>AlamofireExtended</code> types.</p>

</dd>
<dt class="structure">
    <a href="ResponseCacher" title="structure - ResponseCacher">
        Response​Cacher
    </a>
</dt>
<dd>
    <p><code>ResponseCacher</code> is a convenience <code>CachedResponseHandler</code> making it easy to cache, not cache, or modify a cached
response.</p>

</dd>
<dt class="enumeration">
    <a href="ResponseCacher_Behavior" title="enumeration - ResponseCacher.Behavior">
        Response​Cacher.​Behavior
    </a>
</dt>
<dd>
    <p>Defines the behavior of the <code>ResponseCacher</code> type.</p>

</dd>
<dt class="class">
    <a href="CompositeEventMonitor" title="class - CompositeEventMonitor">
        Composite​Event​Monitor
    </a>
</dt>
<dd>
    <p>An <code>EventMonitor</code> which can contain multiple <code>EventMonitor</code>s and calls their methods on their queues.</p>

</dd>
<dt class="class">
    <a href="ClosureEventMonitor" title="class - ClosureEventMonitor">
        Closure​Event​Monitor
    </a>
</dt>
<dd>
    <p><code>EventMonitor</code> that allows optional closures to be set to receive events.</p>

</dd>
<dt class="structure">
    <a href="HTTPHeaders" title="structure - HTTPHeaders">
        HTTPHeaders
    </a>
</dt>
<dd>
    <p>An order-preserving and case-insensitive representation of HTTP headers.</p>

</dd>
<dt class="structure">
    <a href="HTTPHeader" title="structure - HTTPHeader">
        HTTPHeader
    </a>
</dt>
<dd>
    <p>A representation of a single HTTP header's name / value pair.</p>

</dd>
<dt class="structure">
    <a href="HTTPMethod" title="structure - HTTPMethod">
        HTTPMethod
    </a>
</dt>
<dd>
    <p>Type representing HTTP methods. Raw <code>String</code> value is stored and compared case-sensitively, so
<code>HTTPMethod.get != HTTPMethod(rawValue: &quot;get&quot;)</code>.</p>

</dd>
<dt class="class">
    <a href="MultipartFormData" title="class - MultipartFormData">
        Multipart​Form​Data
    </a>
</dt>
<dd>
    <p>Constructs <code>multipart/form-data</code> for uploads within an HTTP or HTTPS body. There are currently two ways to encode
multipart form data. The first way is to encode the data directly in memory. This is very efficient, but can lead
to memory issues if the dataset is too large. The second way is designed for larger datasets and will write all the
data to a single file on disk with all the proper boundary segmentation. The second approach MUST be used for
larger datasets such as video content, otherwise your app may run out of memory when trying to encode the dataset.</p>

</dd>
<dt class="class">
    <a href="NetworkReachabilityManager" title="class - NetworkReachabilityManager">
        Network​Reachability​Manager
    </a>
</dt>
<dd>
    <p>The <code>NetworkReachabilityManager</code> class listens for reachability changes of hosts and addresses for both cellular and
WiFi network interfaces.</p>

</dd>
<dt class="enumeration">
    <a href="NetworkReachabilityManager_NetworkReachabilityStatus" title="enumeration - NetworkReachabilityManager.NetworkReachabilityStatus">
        Network​Reachability​Manager.​Network​Reachability​Status
    </a>
</dt>
<dd>
    <p>Defines the various states of network reachability.</p>

</dd>
<dt class="enumeration">
    <a href="NetworkReachabilityManager_NetworkReachabilityStatus_ConnectionType" title="enumeration - NetworkReachabilityManager.NetworkReachabilityStatus.ConnectionType">
        Network​Reachability​Manager.​Network​Reachability​Status.​Connection​Type
    </a>
</dt>
<dd>
    <p>Defines the various connection types detected by reachability flags.</p>

</dd>
<dt class="class">
    <a href="AlamofireNotifications" title="class - AlamofireNotifications">
        Alamofire​Notifications
    </a>
</dt>
<dd>
    <p><code>EventMonitor</code> that provides Alamofire's notifications.</p>

</dd>
<dt class="class">
    <a href="JSONParameterEncoder" title="class - JSONParameterEncoder">
        JSONParameter​Encoder
    </a>
</dt>
<dd>
    <p>A <code>ParameterEncoder</code> that encodes types as JSON body data.</p>

</dd>
<dt class="class">
    <a href="URLEncodedFormParameterEncoder" title="class - URLEncodedFormParameterEncoder">
        URLEncoded​Form​Parameter​Encoder
    </a>
</dt>
<dd>
    <p>A <code>ParameterEncoder</code> that encodes types as URL-encoded query strings to be set on the URL or as body data, depending
on the <code>Destination</code> set.</p>

</dd>
<dt class="enumeration">
    <a href="URLEncodedFormParameterEncoder_Destination" title="enumeration - URLEncodedFormParameterEncoder.Destination">
        URLEncoded​Form​Parameter​Encoder.​Destination
    </a>
</dt>
<dd>
    <p>Defines where the URL-encoded string should be set for each <code>URLRequest</code>.</p>

</dd>
<dt class="structure">
    <a href="URLEncoding" title="structure - URLEncoding">
        URLEncoding
    </a>
</dt>
<dd>
    <p>Creates a url-encoded query string to be set as or appended to any existing URL query string or set as the HTTP
body of the URL request. Whether the query string is set or appended to any existing URL query string or set as
the HTTP body depends on the destination of the encoding.</p>

</dd>
<dt class="enumeration">
    <a href="URLEncoding_Destination" title="enumeration - URLEncoding.Destination">
        URLEncoding.​Destination
    </a>
</dt>
<dd>
    <p>Defines whether the url-encoded query string is applied to the existing query string or HTTP body of the
resulting URL request.</p>

</dd>
<dt class="enumeration">
    <a href="URLEncoding_ArrayEncoding" title="enumeration - URLEncoding.ArrayEncoding">
        URLEncoding.​Array​Encoding
    </a>
</dt>
<dd>
    <p>Configures how <code>Array</code> parameters are encoded.</p>

</dd>
<dt class="enumeration">
    <a href="URLEncoding_BoolEncoding" title="enumeration - URLEncoding.BoolEncoding">
        URLEncoding.​Bool​Encoding
    </a>
</dt>
<dd>
    <p>Configures how <code>Bool</code> parameters are encoded.</p>

</dd>
<dt class="structure">
    <a href="JSONEncoding" title="structure - JSONEncoding">
        JSONEncoding
    </a>
</dt>
<dd>
    <p>Uses <code>JSONSerialization</code> to create a JSON representation of the parameters object, which is set as the body of the
request. The <code>Content-Type</code> HTTP header field of an encoded request is set to <code>application/json</code>.</p>

</dd>
<dt class="structure">
    <a href="Redirector" title="structure - Redirector">
        Redirector
    </a>
</dt>
<dd>
    <p><code>Redirector</code> is a convenience <code>RedirectHandler</code> making it easy to follow, not follow, or modify a redirect.</p>

</dd>
<dt class="enumeration">
    <a href="Redirector_Behavior" title="enumeration - Redirector.Behavior">
        Redirector.​Behavior
    </a>
</dt>
<dd>
    <p>Defines the behavior of the <code>Redirector</code> type.</p>

</dd>
<dt class="class">
    <a href="Request" title="class - Request">
        Request
    </a>
</dt>
<dd>
    <p><code>Request</code> is the common superclass of all Alamofire request types and provides common state, delegate, and callback
handling.</p>

</dd>
<dt class="enumeration">
    <a href="Request_State" title="enumeration - Request.State">
        Request.​State
    </a>
</dt>
<dd>
    <p>State of the <code>Request</code>, with managed transitions between states set when calling <code>resume()</code>, <code>suspend()</code>, or
<code>cancel()</code> on the <code>Request</code>.</p>

</dd>
<dt class="class">
    <a href="DataRequest" title="class - DataRequest">
        Data​Request
    </a>
</dt>
<dd>
    <p><code>Request</code> subclass which handles in-memory <code>Data</code> download using <code>URLSessionDataTask</code>.</p>

</dd>
<dt class="class">
    <a href="DownloadRequest" title="class - DownloadRequest">
        Download​Request
    </a>
</dt>
<dd>
    <p><code>Request</code> subclass which downloads <code>Data</code> to a file on disk using <code>URLSessionDownloadTask</code>.</p>

</dd>
<dt class="structure">
    <a href="DownloadRequest_Options" title="structure - DownloadRequest.Options">
        Download​Request.​Options
    </a>
</dt>
<dd>
    <p>A set of options to be executed prior to moving a downloaded file from the temporary <code>URL</code> to the destination
<code>URL</code>.</p>

</dd>
<dt class="enumeration">
    <a href="DownloadRequest_Downloadable" title="enumeration - DownloadRequest.Downloadable">
        Download​Request.​Downloadable
    </a>
</dt>
<dd>
    <p>Type describing the source used to create the underlying <code>URLSessionDownloadTask</code>.</p>

</dd>
<dt class="class">
    <a href="UploadRequest" title="class - UploadRequest">
        Upload​Request
    </a>
</dt>
<dd>
    <p><code>DataRequest</code> subclass which handles <code>Data</code> upload from memory, file, or stream using <code>URLSessionUploadTask</code>.</p>

</dd>
<dt class="enumeration">
    <a href="UploadRequest_Uploadable" title="enumeration - UploadRequest.Uploadable">
        Upload​Request.​Uploadable
    </a>
</dt>
<dd>
    <p>Type describing the origin of the upload, whether <code>Data</code>, file, or stream.</p>

</dd>
<dt class="enumeration">
    <a href="RetryResult" title="enumeration - RetryResult">
        Retry​Result
    </a>
</dt>
<dd>
    <p>Outcome of determination whether retry is necessary.</p>

</dd>
<dt class="class">
    <a href="Adapter" title="class - Adapter">
        Adapter
    </a>
</dt>
<dd>
    <p>Closure-based <code>RequestAdapter</code>.</p>

</dd>
<dt class="class">
    <a href="Retrier" title="class - Retrier">
        Retrier
    </a>
</dt>
<dd>
    <p>Closure-based <code>RequestRetrier</code>.</p>

</dd>
<dt class="class">
    <a href="Interceptor" title="class - Interceptor">
        Interceptor
    </a>
</dt>
<dd>
    <p><code>RequestInterceptor</code> which can use multiple <code>RequestAdapter</code> and <code>RequestRetrier</code> values.</p>

</dd>
<dt class="structure">
    <a href="DataResponse" title="structure - DataResponse">
        Data​Response
    </a>
</dt>
<dd>
    <p>Type used to store all values associated with a serialized response of a <code>DataRequest</code> or <code>UploadRequest</code>.</p>

</dd>
<dt class="structure">
    <a href="DownloadResponse" title="structure - DownloadResponse">
        Download​Response
    </a>
</dt>
<dd>
    <p>Used to store all data associated with a serialized response of a download request.</p>

</dd>
<dt class="structure">
    <a href="PassthroughPreprocessor" title="structure - PassthroughPreprocessor">
        Passthrough​Preprocessor
    </a>
</dt>
<dd>
    <p><code>DataPreprocessor</code> that returns passed <code>Data</code> without any transform.</p>

</dd>
<dt class="structure">
    <a href="GoogleXSSIPreprocessor" title="structure - GoogleXSSIPreprocessor">
        Google​XSSIPreprocessor
    </a>
</dt>
<dd>
    <p><code>DataPreprocessor</code> that trims Google's typical <code>)]}',\n</code> XSSI JSON header.</p>

</dd>
<dt class="class">
    <a href="DataResponseSerializer" title="class - DataResponseSerializer">
        Data​Response​Serializer
    </a>
</dt>
<dd>
    <p>A <code>ResponseSerializer</code> that performs minimal response checking and returns any response data as-is. By default, a
request returning <code>nil</code> or no data is considered an error. However, if the response is has a status code valid for
empty responses (<code>204</code>, <code>205</code>), then an empty <code>Data</code> value is returned.</p>

</dd>
<dt class="class">
    <a href="StringResponseSerializer" title="class - StringResponseSerializer">
        String​Response​Serializer
    </a>
</dt>
<dd>
    <p>A <code>ResponseSerializer</code> that decodes the response data as a <code>String</code>. By default, a request returning <code>nil</code> or no
data is considered an error. However, if the response is has a status code valid for empty responses (<code>204</code>, <code>205</code>),
then an empty <code>String</code> is returned.</p>

</dd>
<dt class="class">
    <a href="JSONResponseSerializer" title="class - JSONResponseSerializer">
        JSONResponse​Serializer
    </a>
</dt>
<dd>
    <p>A <code>ResponseSerializer</code> that decodes the response data using <code>JSONSerialization</code>. By default, a request returning
<code>nil</code> or no data is considered an error. However, if the response is has a status code valid for empty responses
(<code>204</code>, <code>205</code>), then an <code>NSNull</code>  value is returned.</p>

</dd>
<dt class="structure">
    <a href="Empty" title="structure - Empty">
        Empty
    </a>
</dt>
<dd>
    <p>Type representing an empty response. Use <code>Empty.value</code> to get the static instance.</p>

</dd>
<dt class="class">
    <a href="DecodableResponseSerializer" title="class - DecodableResponseSerializer">
        Decodable​Response​Serializer
    </a>
</dt>
<dd>
    <p>A <code>ResponseSerializer</code> that decodes the response data as a generic value using any type that conforms to
<code>DataDecoder</code>. By default, this is an instance of <code>JSONDecoder</code>. Additionally, a request returning <code>nil</code> or no data
is considered an error. However, if the response is has a status code valid for empty responses (<code>204</code>, <code>205</code>), then
the <code>Empty.value</code> value is returned.</p>

</dd>
<dt class="class">
    <a href="RetryPolicy" title="class - RetryPolicy">
        Retry​Policy
    </a>
</dt>
<dd>
    <p>A retry policy that retries requests using an exponential backoff for allowed HTTP methods and HTTP status codes
as well as certain types of networking errors.</p>

</dd>
<dt class="class">
    <a href="ConnectionLostRetryPolicy" title="class - ConnectionLostRetryPolicy">
        Connection​Lost​Retry​Policy
    </a>
</dt>
<dd>
    <p>A retry policy that automatically retries idempotent requests for network connection lost errors. For more
information about retrying network connection lost errors, please refer to Apple's
<a href="https://developer.apple.com/library/content/qa/qa1941/_index.html">technical document</a>.</p>

</dd>
<dt class="class">
    <a href="ServerTrustManager" title="class - ServerTrustManager">
        Server​Trust​Manager
    </a>
</dt>
<dd>
    <p>Responsible for managing the mapping of <code>ServerTrustEvaluating</code> values to given hosts.</p>

</dd>
<dt class="class">
    <a href="DefaultTrustEvaluator" title="class - DefaultTrustEvaluator">
        Default​Trust​Evaluator
    </a>
</dt>
<dd>
    <p>An evaluator which uses the default server trust evaluation while allowing you to control whether to validate the
host provided by the challenge. Applications are encouraged to always validate the host in production environments
to guarantee the validity of the server's certificate chain.</p>

</dd>
<dt class="class">
    <a href="RevocationTrustEvaluator" title="class - RevocationTrustEvaluator">
        Revocation​Trust​Evaluator
    </a>
</dt>
<dd>
    <p>An evaluator which Uses the default and revoked server trust evaluations allowing you to control whether to validate
the host provided by the challenge as well as specify the revocation flags for testing for revoked certificates.
Apple platforms did not start testing for revoked certificates automatically until iOS 10.1, macOS 10.12 and tvOS
10.1 which is demonstrated in our TLS tests. Applications are encouraged to always validate the host in production
environments to guarantee the validity of the server's certificate chain.</p>

</dd>
<dt class="structure">
    <a href="RevocationTrustEvaluator_Options" title="structure - RevocationTrustEvaluator.Options">
        Revocation​Trust​Evaluator.​Options
    </a>
</dt>
<dd>
    <p>Represents the options to be use when evaluating the status of a certificate.
Only Revocation Policy Constants are valid, and can be found in <a href="https://developer.apple.com/documentation/security/certificate_key_and_trust_services/policies/1563600-revocation_policy_constants">Apple's documentation</a>.</p>

</dd>
<dt class="class">
    <a href="PinnedCertificatesTrustEvaluator" title="class - PinnedCertificatesTrustEvaluator">
        Pinned​Certificates​Trust​Evaluator
    </a>
</dt>
<dd>
    <p>Uses the pinned certificates to validate the server trust. The server trust is considered valid if one of the pinned
certificates match one of the server certificates. By validating both the certificate chain and host, certificate
pinning provides a very secure form of server trust validation mitigating most, if not all, MITM attacks.
Applications are encouraged to always validate the host and require a valid certificate chain in production
environments.</p>

</dd>
<dt class="class">
    <a href="PublicKeysTrustEvaluator" title="class - PublicKeysTrustEvaluator">
        Public​Keys​Trust​Evaluator
    </a>
</dt>
<dd>
    <p>Uses the pinned public keys to validate the server trust. The server trust is considered valid if one of the pinned
public keys match one of the server certificate public keys. By validating both the certificate chain and host,
public key pinning provides a very secure form of server trust validation mitigating most, if not all, MITM attacks.
Applications are encouraged to always validate the host and require a valid certificate chain in production
environments.</p>

</dd>
<dt class="class">
    <a href="CompositeTrustEvaluator" title="class - CompositeTrustEvaluator">
        Composite​Trust​Evaluator
    </a>
</dt>
<dd>
    <p>Uses the provided evaluators to validate the server trust. The trust is only considered valid if all of the
evaluators consider it valid.</p>

</dd>
<dt class="class">
    <a href="DisabledEvaluator" title="class - DisabledEvaluator">
        Disabled​Evaluator
    </a>
</dt>
<dd>
    <p>Disables all evaluation which in turn will always consider any server trust as valid.</p>

</dd>
<dt class="class">
    <a href="Session" title="class - Session">
        Session
    </a>
</dt>
<dd>
    <p><code>Session</code> creates and manages Alamofire's <code>Request</code> types during their lifetimes. It also provides common
functionality for all <code>Request</code>s, including queuing, interception, trust management, redirect handling, and response
cache handling.</p>

</dd>
<dt class="class">
    <a href="SessionDelegate" title="class - SessionDelegate">
        Session​Delegate
    </a>
</dt>
<dd>
    <p>Class which implements the various <code>URLSessionDelegate</code> methods to connect various Alamofire features.</p>

</dd>
<dt class="class">
    <a href="URLEncodedFormEncoder" title="class - URLEncodedFormEncoder">
        URLEncoded​Form​Encoder
    </a>
</dt>
<dd>
    <p>An object that encodes instances into URL-encoded query strings.</p>

</dd>
<dt class="enumeration">
    <a href="URLEncodedFormEncoder_ArrayEncoding" title="enumeration - URLEncodedFormEncoder.ArrayEncoding">
        URLEncoded​Form​Encoder.​Array​Encoding
    </a>
</dt>
<dd>
    <p>Encoding to use for <code>Array</code> values.</p>

</dd>
<dt class="enumeration">
    <a href="URLEncodedFormEncoder_BoolEncoding" title="enumeration - URLEncodedFormEncoder.BoolEncoding">
        URLEncoded​Form​Encoder.​Bool​Encoding
    </a>
</dt>
<dd>
    <p>Encoding to use for <code>Bool</code> values.</p>

</dd>
<dt class="enumeration">
    <a href="URLEncodedFormEncoder_DataEncoding" title="enumeration - URLEncodedFormEncoder.DataEncoding">
        URLEncoded​Form​Encoder.​Data​Encoding
    </a>
</dt>
<dd>
    <p>Encoding to use for <code>Data</code> values.</p>

</dd>
<dt class="enumeration">
    <a href="URLEncodedFormEncoder_DateEncoding" title="enumeration - URLEncodedFormEncoder.DateEncoding">
        URLEncoded​Form​Encoder.​Date​Encoding
    </a>
</dt>
<dd>
    <p>Encoding to use for <code>Date</code> values.</p>

</dd>
<dt class="enumeration">
    <a href="URLEncodedFormEncoder_KeyEncoding" title="enumeration - URLEncodedFormEncoder.KeyEncoding">
        URLEncoded​Form​Encoder.​Key​Encoding
    </a>
</dt>
<dd>
    <p>Encoding to use for keys.</p>

</dd>
<dt class="enumeration">
    <a href="URLEncodedFormEncoder_SpaceEncoding" title="enumeration - URLEncodedFormEncoder.SpaceEncoding">
        URLEncoded​Form​Encoder.​Space​Encoding
    </a>
</dt>
<dd>
    <p>Encoding to use for spaces.</p>

</dd>
<dt class="enumeration">
    <a href="URLEncodedFormEncoder_Error" title="enumeration - URLEncodedFormEncoder.Error">
        URLEncoded​Form​Encoder.​Error
    </a>
</dt>
<dd>
    <p><code>URLEncodedFormEncoder</code> error.</p>

</dd>
</dl>

# Protocols

<dl>
    <dt class="protocol">
    <a href="AlamofireExtended" title="protocol - AlamofireExtended">
        Alamofire​Extended
    </a>
</dt>
<dd>
    <p>Protocol describing the <code>af</code> extension points for Alamofire extended types.</p>

</dd>
<dt class="protocol">
    <a href="CachedResponseHandler" title="protocol - CachedResponseHandler">
        Cached​Response​Handler
    </a>
</dt>
<dd>
    <p>A type that handles whether the data task should store the HTTP response in the cache.</p>

</dd>
<dt class="protocol">
    <a href="EventMonitor" title="protocol - EventMonitor">
        Event​Monitor
    </a>
</dt>
<dd>
    <p>Protocol outlining the lifetime events inside Alamofire. It includes both events received from the various
<code>URLSession</code> delegate protocols as well as various events from the lifetime of <code>Request</code> and its subclasses.</p>

</dd>
<dt class="protocol">
    <a href="ParameterEncoder" title="protocol - ParameterEncoder">
        Parameter​Encoder
    </a>
</dt>
<dd>
    <p>A type that can encode any <code>Encodable</code> type into a <code>URLRequest</code>.</p>

</dd>
<dt class="protocol">
    <a href="ParameterEncoding" title="protocol - ParameterEncoding">
        Parameter​Encoding
    </a>
</dt>
<dd>
    <p>A type used to define how a set of parameters are applied to a <code>URLRequest</code>.</p>

</dd>
<dt class="protocol">
    <a href="RedirectHandler" title="protocol - RedirectHandler">
        Redirect​Handler
    </a>
</dt>
<dd>
    <p>A type that handles how an HTTP redirect response from a remote server should be redirected to the new request.</p>

</dd>
<dt class="protocol">
    <a href="RequestDelegate" title="protocol - RequestDelegate">
        Request​Delegate
    </a>
</dt>
<dd>
    <p>Protocol abstraction for <code>Request</code>'s communication back to the <code>SessionDelegate</code>.</p>

</dd>
<dt class="protocol">
    <a href="UploadableConvertible" title="protocol - UploadableConvertible">
        Uploadable​Convertible
    </a>
</dt>
<dd>
    <p>A type that can produce an <code>UploadRequest.Uploadable</code> value.</p>

</dd>
<dt class="protocol">
    <a href="UploadConvertible" title="protocol - UploadConvertible">
        Upload​Convertible
    </a>
</dt>
<dd>
    <p>A type that can be converted to an upload, whether from an <code>UploadRequest.Uploadable</code> or <code>URLRequestConvertible</code>.</p>

</dd>
<dt class="protocol">
    <a href="RequestAdapter" title="protocol - RequestAdapter">
        Request​Adapter
    </a>
</dt>
<dd>
    <p>A type that can inspect and optionally adapt a <code>URLRequest</code> in some manner if necessary.</p>

</dd>
<dt class="protocol">
    <a href="RequestRetrier" title="protocol - RequestRetrier">
        Request​Retrier
    </a>
</dt>
<dd>
    <p>A type that determines whether a request should be retried after being executed by the specified session manager
and encountering an error.</p>

</dd>
<dt class="protocol">
    <a href="RequestInterceptor" title="protocol - RequestInterceptor">
        Request​Interceptor
    </a>
</dt>
<dd>
    <p>Type that provides both <code>RequestAdapter</code> and <code>RequestRetrier</code> functionality.</p>

</dd>
<dt class="protocol">
    <a href="DataResponseSerializerProtocol" title="protocol - DataResponseSerializerProtocol">
        Data​Response​Serializer​Protocol
    </a>
</dt>
<dd>
    <p>The type to which all data response serializers must conform in order to serialize a response.</p>

</dd>
<dt class="protocol">
    <a href="DownloadResponseSerializerProtocol" title="protocol - DownloadResponseSerializerProtocol">
        Download​Response​Serializer​Protocol
    </a>
</dt>
<dd>
    <p>The type to which all download response serializers must conform in order to serialize a response.</p>

</dd>
<dt class="protocol">
    <a href="ResponseSerializer" title="protocol - ResponseSerializer">
        Response​Serializer
    </a>
</dt>
<dd>
    <p>A serializer that can handle both data and download responses.</p>

</dd>
<dt class="protocol">
    <a href="DataPreprocessor" title="protocol - DataPreprocessor">
        Data​Preprocessor
    </a>
</dt>
<dd>
    <p>Type used to preprocess <code>Data</code> before it handled by a serializer.</p>

</dd>
<dt class="protocol">
    <a href="EmptyResponse" title="protocol - EmptyResponse">
        Empty​Response
    </a>
</dt>
<dd>
    <p>Protocol representing an empty response. Use <code>T.emptyValue()</code> to get an instance.</p>

</dd>
<dt class="protocol">
    <a href="DataDecoder" title="protocol - DataDecoder">
        Data​Decoder
    </a>
</dt>
<dd>
    <p>Any type which can decode <code>Data</code> into a <code>Decodable</code> type.</p>

</dd>
<dt class="protocol">
    <a href="ServerTrustEvaluating" title="protocol - ServerTrustEvaluating">
        Server​Trust​Evaluating
    </a>
</dt>
<dd>
    <p>A protocol describing the API used to evaluate server trusts.</p>

</dd>
<dt class="protocol">
    <a href="URLConvertible" title="protocol - URLConvertible">
        URLConvertible
    </a>
</dt>
<dd>
    <p>Types adopting the <code>URLConvertible</code> protocol can be used to construct <code>URL</code>s, which can then be used to construct
<code>URLRequests</code>.</p>

</dd>
<dt class="protocol">
    <a href="URLRequestConvertible" title="protocol - URLRequestConvertible">
        URLRequest​Convertible
    </a>
</dt>
<dd>
    <p>Types adopting the <code>URLRequestConvertible</code> protocol can be used to safely construct <code>URLRequest</code>s.</p>

</dd>
</dl>

# Global Typealiases

<dl>
    <dt class="typealias">
    <a href="Parameters" title="typealias - Parameters">
        Parameters
    </a>
</dt>
<dd>
    <p>A dictionary of parameters to apply to a <code>URLRequest</code>.</p>

</dd>
<dt class="typealias">
    <a href="AdaptHandler" title="typealias - AdaptHandler">
        Adapt​Handler
    </a>
</dt>
<dd>
    <p><code>RequestAdapter</code> closure definition.</p>

</dd>
<dt class="typealias">
    <a href="RetryHandler" title="typealias - RetryHandler">
        Retry​Handler
    </a>
</dt>
<dd>
    <p><code>RequestRetrier</code> closure definition.</p>

</dd>
<dt class="typealias">
    <a href="AFDataResponse" title="typealias - AFDataResponse">
        AFData​Response
    </a>
</dt>
<dd>
    <p>Default type of <code>DataResponse</code> returned by Alamofire, with an <code>AFError</code> <code>Failure</code> type.</p>

</dd>
<dt class="typealias">
    <a href="AFDownloadResponse" title="typealias - AFDownloadResponse">
        AFDownload​Response
    </a>
</dt>
<dd>
    <p>Default type of <code>DownloadResponse</code> returned by Alamofire, with an <code>AFError</code> <code>Failure</code> type.</p>

</dd>
<dt class="typealias">
    <a href="AFResult" title="typealias - AFResult">
        AFResult
    </a>
</dt>
<dd>
    <p>Default type of <code>Result</code> returned by Alamofire, with an <code>AFError</code> <code>Failure</code> type.</p>

</dd>
</dl>
