# WhoisFreaks\WHOISApi

All URIs are relative to https://api.whoisfreaks.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**bulkWhois()**](WHOISApi.md#bulkWhois) | **POST** /v2.0/bulkwhois/live | Bulk WHOIS Lookup |
| [**whoisHistory()**](WHOISApi.md#whoisHistory) | **GET** /v2.0/whois/history | Historical WHOIS records for a domain |
| [**whoisLive()**](WHOISApi.md#whoisLive) | **GET** /v2.0/whois/live | Live WHOIS Lookup |
| [**whoisReverse()**](WHOISApi.md#whoisReverse) | **GET** /v2.0/whois/reverse | Reverse WHOIS lookup by keyword, email, owner or company |


## `bulkWhois()`

```php
bulkWhois($bulkWhoisRequest, $format): \WhoisFreaks\Model\BulkWhoisResponse
```

Bulk WHOIS Lookup

Up to 100 domains in one request. 1 credit per successful domain.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\WHOISApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$bulkWhoisRequest = new \WhoisFreaks\Model\BulkWhoisRequest(); // \WhoisFreaks\Model\BulkWhoisRequest
$format = 'json'; // string

try {
    $result = $apiInstance->bulkWhois($bulkWhoisRequest, $format);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WHOISApi->bulkWhois: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **bulkWhoisRequest** | [**\WhoisFreaks\Model\BulkWhoisRequest**](../Model/BulkWhoisRequest.md)|  | |
| **format** | **string**|  | [optional] [default to &#39;json&#39;] |

### Return type

[**\WhoisFreaks\Model\BulkWhoisResponse**](../Model/BulkWhoisResponse.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `whoisHistory()`

```php
whoisHistory($domainName, $format): \WhoisFreaks\Model\WhoisHistoricalResponse
```

Historical WHOIS records for a domain

Every WHOIS record captured for the domain since 1986, in one response (no pagination). Cost 2 credits.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\WHOISApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domainName = whoisfreaks.com; // string | Domain to fetch historical WHOIS records for
$format = 'format_example'; // string

try {
    $result = $apiInstance->whoisHistory($domainName, $format);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WHOISApi->whoisHistory: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domainName** | **string**| Domain to fetch historical WHOIS records for | |
| **format** | **string**|  | [optional] |

### Return type

[**\WhoisFreaks\Model\WhoisHistoricalResponse**](../Model/WhoisHistoricalResponse.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `whoisLive()`

```php
whoisLive($domainName, $format): \WhoisFreaks\Model\WhoisResponse
```

Live WHOIS Lookup

Real-time WHOIS lookup from authoritative servers. Cost 1 credit.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\WHOISApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domainName = whoisfreaks.com; // string
$format = 'json'; // string

try {
    $result = $apiInstance->whoisLive($domainName, $format);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WHOISApi->whoisLive: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domainName** | **string**|  | |
| **format** | **string**|  | [optional] [default to &#39;json&#39;] |

### Return type

[**\WhoisFreaks\Model\WhoisResponse**](../Model/WhoisResponse.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `whoisReverse()`

```php
whoisReverse($keyword, $page, $format, $email, $owner, $company, $mode, $exact): \WhoisFreaks\Model\ReverseWhoisResponse
```

Reverse WHOIS lookup by keyword, email, owner or company

Find every domain whose WHOIS record carries a keyword, email, owner name or company. Pass exactly one of keyword, email, owner or company. Results are paginated 100 domains per page.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\WHOISApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$keyword = whoisfreaks; // string | Domain keyword to search for. Matches every domain that contains it unless exact is true.
$page = 1; // int | Page number
$format = 'format_example'; // string
$email = 'email_example'; // string | Email address in the WHOIS record, matched exactly or as a regex.
$owner = 'owner_example'; // string | Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true.
$company = 'company_example'; // string | Company name in the WHOIS record. Matched as a phrase unless exact is true.
$mode = 'default'; // string | default returns each full WHOIS record. mini returns only num, domain_name, create_date, update_date, expiry_date and the registrant's name, email and company_name.
$exact = false; // bool | Set true to match keyword, owner or company exactly. Defaults to false.

try {
    $result = $apiInstance->whoisReverse($keyword, $page, $format, $email, $owner, $company, $mode, $exact);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WHOISApi->whoisReverse: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **keyword** | **string**| Domain keyword to search for. Matches every domain that contains it unless exact is true. | [optional] |
| **page** | **int**| Page number | [optional] |
| **format** | **string**|  | [optional] |
| **email** | **string**| Email address in the WHOIS record, matched exactly or as a regex. | [optional] |
| **owner** | **string**| Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true. | [optional] |
| **company** | **string**| Company name in the WHOIS record. Matched as a phrase unless exact is true. | [optional] |
| **mode** | **string**| default returns each full WHOIS record. mini returns only num, domain_name, create_date, update_date, expiry_date and the registrant&#39;s name, email and company_name. | [optional] [default to &#39;default&#39;] |
| **exact** | **bool**| Set true to match keyword, owner or company exactly. Defaults to false. | [optional] [default to false] |

### Return type

[**\WhoisFreaks\Model\ReverseWhoisResponse**](../Model/ReverseWhoisResponse.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
