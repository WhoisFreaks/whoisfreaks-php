# WhoisFreaks\SignupFraudDetectionApi

All URIs are relative to https://api.whoisfreaks.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**signupFraudCheck()**](SignupFraudDetectionApi.md#signupFraudCheck) | **POST** /v1.0/signup/fraud | Signup Fraud Check |


## `signupFraudCheck()`

```php
signupFraudCheck($signupFraudRequest): \WhoisFreaks\Model\SignupFraudResponse
```

Signup Fraud Check

Send the email address from your signup form, and optionally the signup IP and the country the user gave, and get back one decision (allow, review or block), a risk score from 0 to 100 and the reasons behind it. The mailbox, the email's domain (WHOIS, DNS and Domain Reputation) and the IP (IP Reputation) are checked in parallel; the answer comes within 5 seconds, or 15 seconds with deep_search. If one check is slow or fails, the API still answers 200 with a verdict from the checks that completed. Emails and IPs are not stored or logged.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\SignupFraudDetectionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$signupFraudRequest = {"email":"john.doe+trial3@quickmail-hub.xyz","ip":"185.220.101.4","country":"DE","deep_search":false}; // \WhoisFreaks\Model\SignupFraudRequest

try {
    $result = $apiInstance->signupFraudCheck($signupFraudRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SignupFraudDetectionApi->signupFraudCheck: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **signupFraudRequest** | [**\WhoisFreaks\Model\SignupFraudRequest**](../Model/SignupFraudRequest.md)|  | |

### Return type

[**\WhoisFreaks\Model\SignupFraudResponse**](../Model/SignupFraudResponse.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
