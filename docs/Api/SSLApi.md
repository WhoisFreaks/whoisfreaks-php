# WhoisFreaks\SSLApi

All URIs are relative to https://api.whoisfreaks.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**sslLookup()**](SSLApi.md#sslLookup) | **GET** /v1.0/ssl/live | SSL Certificate Lookup |
| [**sslLookupV2()**](SSLApi.md#sslLookupV2) | **GET** /v2.0/ssl/live | SSL certificate lookup (v2.0) |


## `sslLookup()`

```php
sslLookup($domainName, $chain, $sslRaw, $format): \WhoisFreaks\Model\SslResponse
```

SSL Certificate Lookup

Real-time SSL cert with optional chain.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\SSLApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domainName = whoisfreaks.com; // string
$chain = false; // bool
$sslRaw = false; // bool
$format = 'json'; // string

try {
    $result = $apiInstance->sslLookup($domainName, $chain, $sslRaw, $format);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SSLApi->sslLookup: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domainName** | **string**|  | |
| **chain** | **bool**|  | [optional] [default to false] |
| **sslRaw** | **bool**|  | [optional] [default to false] |
| **format** | **string**|  | [optional] [default to &#39;json&#39;] |

### Return type

[**\WhoisFreaks\Model\SslResponse**](../Model/SslResponse.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `sslLookupV2()`

```php
sslLookupV2($domainName, $chain, $sslRaw, $format): \WhoisFreaks\Model\SslResponseV2
```

SSL certificate lookup (v2.0)

Real-time SSL certificates for a domain, fetched both with SNI and without SNI from the domain's IP address. 1 credit per certificate returned, or 0.5 per certificate with chain=true.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\SSLApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domainName = whoisfreaks.com; // string | Domain to fetch the certificates for
$chain = false; // bool | Set true to include the full certificate chain, up to the root.
$sslRaw = false; // bool | Set true to include the raw PEM text of the certificates.
$format = 'json'; // string

try {
    $result = $apiInstance->sslLookupV2($domainName, $chain, $sslRaw, $format);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SSLApi->sslLookupV2: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domainName** | **string**| Domain to fetch the certificates for | |
| **chain** | **bool**| Set true to include the full certificate chain, up to the root. | [optional] [default to false] |
| **sslRaw** | **bool**| Set true to include the raw PEM text of the certificates. | [optional] [default to false] |
| **format** | **string**|  | [optional] [default to &#39;json&#39;] |

### Return type

[**\WhoisFreaks\Model\SslResponseV2**](../Model/SslResponseV2.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
