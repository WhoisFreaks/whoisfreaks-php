# WhoisFreaks\DNSApi

All URIs are relative to https://api.whoisfreaks.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**dnsBulk()**](DNSApi.md#dnsBulk) | **POST** /v2.0/dns/bulk/live | Bulk DNS Lookup |
| [**dnsHistorical()**](DNSApi.md#dnsHistorical) | **GET** /v2.0/dns/historical | Historical DNS Lookup |
| [**dnsHistoricalV22()**](DNSApi.md#dnsHistoricalV22) | **GET** /v2.2/dns/historical | Historical DNS Lookup (v2.2) |
| [**dnsHistoricalV23()**](DNSApi.md#dnsHistoricalV23) | **GET** /v2.3/dns/historical | Historical DNS Lookup (v2.3) |
| [**dnsLive()**](DNSApi.md#dnsLive) | **GET** /v2.0/dns/live | Live DNS Lookup |
| [**dnsReverse()**](DNSApi.md#dnsReverse) | **GET** /v2.1/dns/reverse | Reverse DNS Lookup |
| [**dnsReverseV22()**](DNSApi.md#dnsReverseV22) | **GET** /v2.2/dns/reverse | Reverse DNS Lookup (v2.2) |
| [**dnsReverseV23()**](DNSApi.md#dnsReverseV23) | **GET** /v2.3/dns/reverse | Reverse DNS Lookup (v2.3) |


## `dnsBulk()`

```php
dnsBulk($type, $dnsBulkRequest, $format): \WhoisFreaks\Model\BulkDnsResponse
```

Bulk DNS Lookup

Up to 100 domains + 100 IPs in one request.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DNSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$type = A,MX,TXT; // string
$dnsBulkRequest = new \WhoisFreaks\Model\DnsBulkRequest(); // \WhoisFreaks\Model\DnsBulkRequest
$format = 'json'; // string

try {
    $result = $apiInstance->dnsBulk($type, $dnsBulkRequest, $format);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DNSApi->dnsBulk: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **type** | **string**|  | [default to &#39;all&#39;] |
| **dnsBulkRequest** | [**\WhoisFreaks\Model\DnsBulkRequest**](../Model/DnsBulkRequest.md)|  | |
| **format** | **string**|  | [optional] [default to &#39;json&#39;] |

### Return type

[**\WhoisFreaks\Model\BulkDnsResponse**](../Model/BulkDnsResponse.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `dnsHistorical()`

```php
dnsHistorical($domainName, $type, $page, $format): \WhoisFreaks\Model\HistoricalDnsResponse
```

Historical DNS Lookup

All historical DNS records. 2 credits per page (100 records/page).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DNSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domainName = whoisfreaks.com; // string
$type = A,MX,TXT; // string
$page = 1; // int
$format = 'json'; // string

try {
    $result = $apiInstance->dnsHistorical($domainName, $type, $page, $format);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DNSApi->dnsHistorical: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domainName** | **string**|  | |
| **type** | **string**|  | [default to &#39;all&#39;] |
| **page** | **int**|  | [optional] [default to 1] |
| **format** | **string**|  | [optional] [default to &#39;json&#39;] |

### Return type

[**\WhoisFreaks\Model\HistoricalDnsResponse**](../Model/HistoricalDnsResponse.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `dnsHistoricalV22()`

```php
dnsHistoricalV22($domainName, $type, $page, $sort, $sortBy, $format): \WhoisFreaks\Model\HistoricalDnsResponseV22
```

Historical DNS Lookup (v2.2)

Same records as /v2.0/dns/historical, with two differences. Each entry reports firstSeen and lastSeen instead of queryTime, and the results can be sorted. 2 credits per page (100 records/page).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DNSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domainName = whoisfreaks.com; // string | Domain to look up.
$type = A,MX,TXT; // string | Comma separated DNS record types to return, for example A,MX,TXT. Defaults to all.
$page = 1; // int | Page of results to return. Defaults to 1.
$sort = 'sort_example'; // string | Sort direction. Omit to leave the results unsorted.
$sortBy = 'lastSeen'; // string | Field to sort on. Only applies when sort is given.
$format = 'json'; // string

try {
    $result = $apiInstance->dnsHistoricalV22($domainName, $type, $page, $sort, $sortBy, $format);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DNSApi->dnsHistoricalV22: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domainName** | **string**| Domain to look up. | |
| **type** | **string**| Comma separated DNS record types to return, for example A,MX,TXT. Defaults to all. | [default to &#39;all&#39;] |
| **page** | **int**| Page of results to return. Defaults to 1. | [optional] [default to 1] |
| **sort** | **string**| Sort direction. Omit to leave the results unsorted. | [optional] |
| **sortBy** | **string**| Field to sort on. Only applies when sort is given. | [optional] [default to &#39;lastSeen&#39;] |
| **format** | **string**|  | [optional] [default to &#39;json&#39;] |

### Return type

[**\WhoisFreaks\Model\HistoricalDnsResponseV22**](../Model/HistoricalDnsResponseV22.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `dnsHistoricalV23()`

```php
dnsHistoricalV23($domainName, $type, $page, $sort, $sortBy, $format): \WhoisFreaks\Model\HistoricalDnsResponseV22
```

Historical DNS Lookup (v2.3)

Same response as /v2.2/dns/historical. The difference is in error handling. Up to v2.2 a query that failed or ran past the server time limit still returned HTTP 200 with totalRecords 0, which was indistinguishable from a domain with no history. From v2.3 that case returns HTTP 408 instead. 2 credits per page (100 records/page).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DNSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domainName = whoisfreaks.com; // string | Domain to look up.
$type = A,MX,TXT; // string | Comma separated DNS record types to return, for example A,MX,TXT. Defaults to all.
$page = 1; // int | Page of results to return. Defaults to 1.
$sort = 'sort_example'; // string | Sort direction. Omit to leave the results unsorted.
$sortBy = 'lastSeen'; // string | Field to sort on. Only applies when sort is given.
$format = 'json'; // string

try {
    $result = $apiInstance->dnsHistoricalV23($domainName, $type, $page, $sort, $sortBy, $format);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DNSApi->dnsHistoricalV23: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domainName** | **string**| Domain to look up. | |
| **type** | **string**| Comma separated DNS record types to return, for example A,MX,TXT. Defaults to all. | [default to &#39;all&#39;] |
| **page** | **int**| Page of results to return. Defaults to 1. | [optional] [default to 1] |
| **sort** | **string**| Sort direction. Omit to leave the results unsorted. | [optional] |
| **sortBy** | **string**| Field to sort on. Only applies when sort is given. | [optional] [default to &#39;lastSeen&#39;] |
| **format** | **string**|  | [optional] [default to &#39;json&#39;] |

### Return type

[**\WhoisFreaks\Model\HistoricalDnsResponseV22**](../Model/HistoricalDnsResponseV22.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `dnsLive()`

```php
dnsLive($type, $domainName, $ipAddress, $format): \WhoisFreaks\Model\DnsResponse
```

Live DNS Lookup

Real-time DNS record lookup. 1 credit per query.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DNSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$type = A,MX,TXT; // string | all or comma-separated: A,MX,NS,TXT,SOA,SPF,AAAA,CNAME
$domainName = whoisfreaks.com; // string
$ipAddress = 8.8.8.8; // string | Use for PTR lookups
$format = 'json'; // string

try {
    $result = $apiInstance->dnsLive($type, $domainName, $ipAddress, $format);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DNSApi->dnsLive: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **type** | **string**| all or comma-separated: A,MX,NS,TXT,SOA,SPF,AAAA,CNAME | [default to &#39;all&#39;] |
| **domainName** | **string**|  | [optional] |
| **ipAddress** | **string**| Use for PTR lookups | [optional] |
| **format** | **string**|  | [optional] [default to &#39;json&#39;] |

### Return type

[**\WhoisFreaks\Model\DnsResponse**](../Model/DnsResponse.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `dnsReverse()`

```php
dnsReverse($value, $type, $exact, $page, $format, $sort): \WhoisFreaks\Model\ReverseDnsResponse
```

Reverse DNS Lookup

Search domains by IP or DNS value. 5 credits per page.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DNSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$value = 8.8.8.8; // string | IP, CIDR, or record value
$type = 'type_example'; // string
$exact = false; // bool | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP.
$page = 1; // int
$format = 'json'; // string
$sort = 'sort_example'; // string | Sort direction. Omit to leave the results unsorted.

try {
    $result = $apiInstance->dnsReverse($value, $type, $exact, $page, $format, $sort);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DNSApi->dnsReverse: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **value** | **string**| IP, CIDR, or record value | |
| **type** | **string**|  | |
| **exact** | **bool**| Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [optional] [default to false] |
| **page** | **int**|  | [optional] [default to 1] |
| **format** | **string**|  | [optional] [default to &#39;json&#39;] |
| **sort** | **string**| Sort direction. Omit to leave the results unsorted. | [optional] |

### Return type

[**\WhoisFreaks\Model\ReverseDnsResponse**](../Model/ReverseDnsResponse.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `dnsReverseV22()`

```php
dnsReverseV22($value, $type, $exact, $page, $sort, $sortBy, $format): \WhoisFreaks\Model\ReverseDnsResponseV22
```

Reverse DNS Lookup (v2.2)

Same search as /v2.1/dns/reverse. Each entry reports firstSeen and lastSeen instead of queryTime, and the results can be sorted. 5 credits per page.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DNSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$value = 8.8.8.8; // string | IP, CIDR, or record value
$type = 'type_example'; // string | DNS record type to search by.
$exact = false; // bool | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP.
$page = 1; // int | Page of results to return. Defaults to 1.
$sort = 'sort_example'; // string | Sort direction. Omit to leave the results unsorted.
$sortBy = 'lastSeen'; // string | Field to sort on. Only applies when sort is given.
$format = 'json'; // string

try {
    $result = $apiInstance->dnsReverseV22($value, $type, $exact, $page, $sort, $sortBy, $format);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DNSApi->dnsReverseV22: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **value** | **string**| IP, CIDR, or record value | |
| **type** | **string**| DNS record type to search by. | |
| **exact** | **bool**| Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [optional] [default to false] |
| **page** | **int**| Page of results to return. Defaults to 1. | [optional] [default to 1] |
| **sort** | **string**| Sort direction. Omit to leave the results unsorted. | [optional] |
| **sortBy** | **string**| Field to sort on. Only applies when sort is given. | [optional] [default to &#39;lastSeen&#39;] |
| **format** | **string**|  | [optional] [default to &#39;json&#39;] |

### Return type

[**\WhoisFreaks\Model\ReverseDnsResponseV22**](../Model/ReverseDnsResponseV22.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `dnsReverseV23()`

```php
dnsReverseV23($value, $type, $exact, $page, $sort, $sortBy, $format): \WhoisFreaks\Model\ReverseDnsResponseV23
```

Reverse DNS Lookup (v2.3)

Same search as /v2.2/dns/reverse, with a bounded total. Counting every match of a broad search can take minutes, so from v2.3 the count stops at 10,000 and totalRecordsCapped reports whether it did. When totalRecordsCapped is true the real total is higher than totalRecords and totalPages is capped with it. Earlier versions still return the exact total. A query that runs past the server time limit returns HTTP 408. 5 credits per page.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DNSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$value = 8.8.8.8; // string | IP, CIDR, or record value
$type = 'type_example'; // string | DNS record type to search by.
$exact = false; // bool | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP.
$page = 1; // int | Page of results to return. Defaults to 1.
$sort = 'sort_example'; // string | Sort direction. Omit to leave the results unsorted.
$sortBy = 'lastSeen'; // string | Field to sort on. Only applies when sort is given.
$format = 'json'; // string

try {
    $result = $apiInstance->dnsReverseV23($value, $type, $exact, $page, $sort, $sortBy, $format);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DNSApi->dnsReverseV23: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **value** | **string**| IP, CIDR, or record value | |
| **type** | **string**| DNS record type to search by. | |
| **exact** | **bool**| Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [optional] [default to false] |
| **page** | **int**| Page of results to return. Defaults to 1. | [optional] [default to 1] |
| **sort** | **string**| Sort direction. Omit to leave the results unsorted. | [optional] |
| **sortBy** | **string**| Field to sort on. Only applies when sort is given. | [optional] [default to &#39;lastSeen&#39;] |
| **format** | **string**|  | [optional] [default to &#39;json&#39;] |

### Return type

[**\WhoisFreaks\Model\ReverseDnsResponseV23**](../Model/ReverseDnsResponseV23.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
