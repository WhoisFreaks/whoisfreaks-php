# WhoisFreaks\TyposquattingApi

All URIs are relative to https://api.whoisfreaks.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**subdomainTyposquatting()**](TyposquattingApi.md#subdomainTyposquatting) | **GET** /v3.0/subdomains/typos | Subdomain Typosquatting Lookup |
| [**typosquatting()**](TyposquattingApi.md#typosquatting) | **GET** /v3.0/domain/typos | Typosquatting Lookup |


## `subdomainTyposquatting()`

```php
subdomainTyposquatting($keyword, $pattern, $pageToken, $fetchSize): \WhoisFreaks\Model\TyposquatSubdomainsResponse
```

Subdomain Typosquatting Lookup

Find subdomains that carry a typo variant of a brand as one of their labels, such as login.paypa1.example.com. Phishing pages often hide the brand in the subdomain of an unrelated domain, so these hosts never show up in a domain typosquatting search. Pass either keyword or pattern, not both. 5 credits per page.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\TyposquattingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$keyword = paypal; // string | Brand or label to find typo variants for. 3 to 63 characters, letters, digits and hyphens, a single label with no dots, and it cannot start or end with a hyphen.
$pattern = paypa*; // string | Wildcard search string, where '*' matches any characters and '?' matches one. At most 2 wildcards, at least 5 characters besides the wildcards, and no more than 63 characters in total.
$pageToken = 'pageToken_example'; // string | Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern.
$fetchSize = 100; // int | Subdomains per page. 100 when the parameter is left out, and values above 10000 are capped at 10000.

try {
    $result = $apiInstance->subdomainTyposquatting($keyword, $pattern, $pageToken, $fetchSize);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TyposquattingApi->subdomainTyposquatting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **keyword** | **string**| Brand or label to find typo variants for. 3 to 63 characters, letters, digits and hyphens, a single label with no dots, and it cannot start or end with a hyphen. | [optional] |
| **pattern** | **string**| Wildcard search string, where &#39;*&#39; matches any characters and &#39;?&#39; matches one. At most 2 wildcards, at least 5 characters besides the wildcards, and no more than 63 characters in total. | [optional] |
| **pageToken** | **string**| Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern. | [optional] |
| **fetchSize** | **int**| Subdomains per page. 100 when the parameter is left out, and values above 10000 are capped at 10000. | [optional] [default to 100] |

### Return type

[**\WhoisFreaks\Model\TyposquatSubdomainsResponse**](../Model/TyposquatSubdomainsResponse.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `typosquatting()`

```php
typosquatting($keyword, $pattern, $pageToken): \WhoisFreaks\Model\TyposquattingResponse
```

Typosquatting Lookup

Find typo variants of a brand. 5 credits per page.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\TyposquattingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$keyword = whoisfreaks; // string
$pattern = whois*; // string
$pageToken = 'pageToken_example'; // string

try {
    $result = $apiInstance->typosquatting($keyword, $pattern, $pageToken);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TyposquattingApi->typosquatting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **keyword** | **string**|  | [optional] |
| **pattern** | **string**|  | [optional] |
| **pageToken** | **string**|  | [optional] |

### Return type

[**\WhoisFreaks\Model\TyposquattingResponse**](../Model/TyposquattingResponse.md)

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
