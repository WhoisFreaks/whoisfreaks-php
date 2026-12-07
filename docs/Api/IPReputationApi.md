# WhoisFreaks\IPReputationApi

All URIs are relative to https://api.whoisfreaks.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**bulkIpReputation()**](IPReputationApi.md#bulkIpReputation) | **POST** /v1.0/security | Bulk IP Reputation |
| [**bulkIpReputationV2()**](IPReputationApi.md#bulkIpReputationV2) | **POST** /v2.0/security | Bulk IP Reputation (v2.0) |
| [**ipReputation()**](IPReputationApi.md#ipReputation) | **GET** /v1.0/security | IP Reputation Lookup |
| [**ipReputationV2()**](IPReputationApi.md#ipReputationV2) | **GET** /v2.0/security | IP Reputation Lookup (v2.0) |


## `bulkIpReputation()`

```php
bulkIpReputation($bulkGeolocationRequest): \WhoisFreaks\Model\IpReputationResponse[]
```

Bulk IP Reputation

Up to 100 IPs.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\IPReputationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$bulkGeolocationRequest = new \WhoisFreaks\Model\BulkGeolocationRequest(); // \WhoisFreaks\Model\BulkGeolocationRequest

try {
    $result = $apiInstance->bulkIpReputation($bulkGeolocationRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IPReputationApi->bulkIpReputation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **bulkGeolocationRequest** | [**\WhoisFreaks\Model\BulkGeolocationRequest**](../Model/BulkGeolocationRequest.md)|  | |

### Return type

[**\WhoisFreaks\Model\IpReputationResponse[]**](../Model/IpReputationResponse.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `bulkIpReputationV2()`

```php
bulkIpReputationV2($bulkIpReputationV2Request): \WhoisFreaks\Model\IpReputationResponse[]
```

Bulk IP Reputation (v2.0)

Up to 100 IPs, returning the same entry as GET /v2.0/security for each one. An invalid IP returns an error object for that entry only; the rest are still returned. 1 credit per IP.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\IPReputationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$bulkIpReputationV2Request = {"ips":["1.1.1.1","2.2.2.2","8.8.8.8"]}; // \WhoisFreaks\Model\BulkIpReputationV2Request

try {
    $result = $apiInstance->bulkIpReputationV2($bulkIpReputationV2Request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IPReputationApi->bulkIpReputationV2: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **bulkIpReputationV2Request** | [**\WhoisFreaks\Model\BulkIpReputationV2Request**](../Model/BulkIpReputationV2Request.md)|  | |

### Return type

[**\WhoisFreaks\Model\IpReputationResponse[]**](../Model/IpReputationResponse.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `ipReputation()`

```php
ipReputation($ip): \WhoisFreaks\Model\IpReputationResponse
```

IP Reputation Lookup

Threat intel for IP: VPN, proxy, Tor, bots. 1 credit.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\IPReputationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$ip = 8.8.8.8; // string

try {
    $result = $apiInstance->ipReputation($ip);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IPReputationApi->ipReputation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ip** | **string**|  | |

### Return type

[**\WhoisFreaks\Model\IpReputationResponse**](../Model/IpReputationResponse.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `ipReputationV2()`

```php
ipReputationV2($ip): \WhoisFreaks\Model\IpReputationResponse
```

IP Reputation Lookup (v2.0)

Same lookup as /v1.0/security on a restructured response. The ASN block moves to the top level as asn, network gains the announced route prefix with the anycast and CDN flags, and the security block uses the newer field names with the added VPN, relay, residential proxy, bot and corporate gateway signals. Note that asn_name, allocation_status, num_of_ipv4_routes, num_of_ipv6_routes and network.company are only in v1.0. 1 credit.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\IPReputationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$ip = 8.8.8.8; // string | IP address to look up.

try {
    $result = $apiInstance->ipReputationV2($ip);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IPReputationApi->ipReputationV2: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ip** | **string**| IP address to look up. | |

### Return type

[**\WhoisFreaks\Model\IpReputationResponse**](../Model/IpReputationResponse.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
