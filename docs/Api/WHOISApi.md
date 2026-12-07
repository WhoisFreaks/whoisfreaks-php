# WhoisFreaks\WHOISApi

All URIs are relative to https://api.whoisfreaks.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**bulkWhois()**](WHOISApi.md#bulkWhois) | **POST** /v2.0/bulkwhois/live | Bulk WHOIS Lookup |
| [**whoisHistory()**](WHOISApi.md#whoisHistory) | **GET** /v2.0/whois/history | Historical WHOIS records for a domain |
| [**whoisLive()**](WHOISApi.md#whoisLive) | **GET** /v2.0/whois/live | Live WHOIS Lookup |
| [**whoisReverse()**](WHOISApi.md#whoisReverse) | **GET** /v2.0/whois/reverse | Reverse WHOIS lookup by keyword, email, owner or company |
| [**whoisReverseCount()**](WHOISApi.md#whoisReverseCount) | **GET** /v2.0/whois/reverse/count | Count reverse WHOIS matches |
| [**whoisReverseV3()**](WHOISApi.md#whoisReverseV3) | **GET** /v3.0/whois/reverse | Reverse WHOIS lookup by email (v3.0) |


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

## `whoisReverseCount()`

```php
whoisReverseCount($keyword, $email, $owner, $company, $mode, $exact, $includes, $format): \WhoisFreaks\Model\ReverseWhoisCountResponse
```

Count reverse WHOIS matches

Count the domains a reverse WHOIS search by keyword, email, owner or company would return, without fetching them. Pass exactly one of keyword, email, owner or company. Above 500,000 matches the count is an estimate. 5 credits per call.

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
$email = 'email_example'; // string | Email address in the WHOIS record, matched exactly or with * as a wildcard.
$owner = 'owner_example'; // string | Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true.
$company = 'company_example'; // string | Company name in the WHOIS record. Matched as a phrase unless exact is true.
$mode = 'default'; // string | Count with the same matching as the default or mini reverse WHOIS mode. In mini mode an email search looks in the registrant contact only.
$exact = false; // bool | Set true to match keyword, owner or company exactly. Defaults to false.
$includes = 'registrant'; // string | Contact types an email search looks in: a comma-separated list of registrant, technical, admin and billing, or all. Defaults to registrant. Not available with mode=mini.
$format = 'json'; // string

try {
    $result = $apiInstance->whoisReverseCount($keyword, $email, $owner, $company, $mode, $exact, $includes, $format);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WHOISApi->whoisReverseCount: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **keyword** | **string**| Domain keyword to search for. Matches every domain that contains it unless exact is true. | [optional] |
| **email** | **string**| Email address in the WHOIS record, matched exactly or with * as a wildcard. | [optional] |
| **owner** | **string**| Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true. | [optional] |
| **company** | **string**| Company name in the WHOIS record. Matched as a phrase unless exact is true. | [optional] |
| **mode** | **string**| Count with the same matching as the default or mini reverse WHOIS mode. In mini mode an email search looks in the registrant contact only. | [optional] [default to &#39;default&#39;] |
| **exact** | **bool**| Set true to match keyword, owner or company exactly. Defaults to false. | [optional] [default to false] |
| **includes** | **string**| Contact types an email search looks in: a comma-separated list of registrant, technical, admin and billing, or all. Defaults to registrant. Not available with mode&#x3D;mini. | [optional] [default to &#39;registrant&#39;] |
| **format** | **string**|  | [optional] [default to &#39;json&#39;] |

### Return type

[**\WhoisFreaks\Model\ReverseWhoisCountResponse**](../Model/ReverseWhoisCountResponse.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `whoisReverseV3()`

```php
whoisReverseV3($email, $includes, $pageToken, $format): \WhoisFreaks\Model\ReverseWhoisV3Response
```

Reverse WHOIS lookup by email (v3.0)

Find every domain whose WHOIS contacts carry an email address, from the search index. Results come 50 domains per page; pass nextPageToken from one response as pageToken to get the next page. totalRecords is approximate. 5 credits per page.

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
$email = admin@example.com; // string | Email address to search for, matched exactly or with * as a wildcard.
$includes = 'registrant'; // string | Contact types an email search looks in: a comma-separated list of registrant, technical, admin and billing, or all. Defaults to registrant.
$pageToken = 'pageToken_example'; // string | nextPageToken from the previous response. Leave out for the first page.
$format = 'json'; // string

try {
    $result = $apiInstance->whoisReverseV3($email, $includes, $pageToken, $format);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WHOISApi->whoisReverseV3: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **email** | **string**| Email address to search for, matched exactly or with * as a wildcard. | |
| **includes** | **string**| Contact types an email search looks in: a comma-separated list of registrant, technical, admin and billing, or all. Defaults to registrant. | [optional] [default to &#39;registrant&#39;] |
| **pageToken** | **string**| nextPageToken from the previous response. Leave out for the first page. | [optional] |
| **format** | **string**|  | [optional] [default to &#39;json&#39;] |

### Return type

[**\WhoisFreaks\Model\ReverseWhoisV3Response**](../Model/ReverseWhoisV3Response.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
