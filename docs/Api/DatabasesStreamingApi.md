# WhoisFreaks\DatabasesStreamingApi

All URIs are relative to https://api.whoisfreaks.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**streamDomainerCctld()**](DatabasesStreamingApi.md#streamDomainerCctld) | **GET** /v3.3/stream/domainer/cctld | Stream newly registered ccTLD domains (CSV) |
| [**streamDomainerCctldCleaned()**](DatabasesStreamingApi.md#streamDomainerCctldCleaned) | **GET** /v3.3/stream/domainer/cctld/cleaned | Stream cleaned newly registered ccTLD domains (CSV) |
| [**streamDomainerCctldCleanedEmail()**](DatabasesStreamingApi.md#streamDomainerCctldCleanedEmail) | **GET** /v3.3/stream/domainer/cctld/cleaned/email | Stream cleaned newly registered ccTLD domains with an email (CSV) |
| [**streamDomainerCctldCleanedPhone()**](DatabasesStreamingApi.md#streamDomainerCctldCleanedPhone) | **GET** /v3.3/stream/domainer/cctld/cleaned/phone | Stream cleaned newly registered ccTLD domains with a phone (CSV) |
| [**streamDomainerCctldCleanedSample()**](DatabasesStreamingApi.md#streamDomainerCctldCleanedSample) | **GET** /v3.3/stream/domainer/sample/cctld/cleaned | Stream a sample of cleaned newly registered ccTLD domains (CSV) |
| [**streamDomainerCctldSample()**](DatabasesStreamingApi.md#streamDomainerCctldSample) | **GET** /v3.3/stream/domainer/sample/cctld | Stream a sample of newly registered ccTLD domains (CSV) |
| [**streamDomainerDropped()**](DatabasesStreamingApi.md#streamDomainerDropped) | **GET** /v3.3/stream/domainer/dropped | Stream dropped domains (CSV) |
| [**streamDomainerDroppedBacklinks()**](DatabasesStreamingApi.md#streamDomainerDroppedBacklinks) | **GET** /v3.3/stream/domainer/dropped/backlinks | Stream dropped domains with backlinks (CSV) |
| [**streamDomainerDroppedBacklinksSample()**](DatabasesStreamingApi.md#streamDomainerDroppedBacklinksSample) | **GET** /v3.3/stream/domainer/sample/dropped/backlinks | Stream a sample of dropped domains with backlinks (CSV) |
| [**streamDomainerDroppedSample()**](DatabasesStreamingApi.md#streamDomainerDroppedSample) | **GET** /v3.3/stream/domainer/sample/dropped | Stream a sample of dropped domains (CSV) |
| [**streamDomainerExpired()**](DatabasesStreamingApi.md#streamDomainerExpired) | **GET** /v3.3/stream/domainer/expired | Stream expiring domains (CSV) |
| [**streamDomainerExpiredCleaned()**](DatabasesStreamingApi.md#streamDomainerExpiredCleaned) | **GET** /v3.3/stream/domainer/expired/cleaned | Stream cleaned expiring domains (CSV) |
| [**streamDomainerExpiredCleanedEmail()**](DatabasesStreamingApi.md#streamDomainerExpiredCleanedEmail) | **GET** /v3.3/stream/domainer/expired/cleaned/email | Stream cleaned expiring domains with an email (CSV) |
| [**streamDomainerExpiredCleanedPhone()**](DatabasesStreamingApi.md#streamDomainerExpiredCleanedPhone) | **GET** /v3.3/stream/domainer/expired/cleaned/phone | Stream cleaned expiring domains with a phone (CSV) |
| [**streamDomainerExpiredCleanedSample()**](DatabasesStreamingApi.md#streamDomainerExpiredCleanedSample) | **GET** /v3.3/stream/domainer/sample/expired/cleaned | Stream a sample of cleaned expiring domains (CSV) |
| [**streamDomainerExpiredSample()**](DatabasesStreamingApi.md#streamDomainerExpiredSample) | **GET** /v3.3/stream/domainer/sample/expired | Stream a sample of expiring domains (CSV) |
| [**streamDomainerGtld()**](DatabasesStreamingApi.md#streamDomainerGtld) | **GET** /v3.3/stream/domainer/gtld | Stream newly registered gTLD domains (CSV) |
| [**streamDomainerGtldCleaned()**](DatabasesStreamingApi.md#streamDomainerGtldCleaned) | **GET** /v3.3/stream/domainer/gtld/cleaned | Stream cleaned newly registered gTLD domains (CSV) |
| [**streamDomainerGtldCleanedEmail()**](DatabasesStreamingApi.md#streamDomainerGtldCleanedEmail) | **GET** /v3.3/stream/domainer/gtld/cleaned/email | Stream cleaned newly registered gTLD domains with an email (CSV) |
| [**streamDomainerGtldCleanedPhone()**](DatabasesStreamingApi.md#streamDomainerGtldCleanedPhone) | **GET** /v3.3/stream/domainer/gtld/cleaned/phone | Stream cleaned newly registered gTLD domains with a phone (CSV) |
| [**streamDomainerGtldCleanedSample()**](DatabasesStreamingApi.md#streamDomainerGtldCleanedSample) | **GET** /v3.3/stream/domainer/sample/gtld/cleaned | Stream a sample of cleaned newly registered gTLD domains (CSV) |
| [**streamDomainerGtldSample()**](DatabasesStreamingApi.md#streamDomainerGtldSample) | **GET** /v3.3/stream/domainer/sample/gtld | Stream a sample of newly registered gTLD domains (CSV) |
| [**streamThreatFeedMalware()**](DatabasesStreamingApi.md#streamThreatFeedMalware) | **GET** /v3.4/stream/threat-feed/malware | Stream the daily malware threat feed (CSV) |
| [**streamThreatFeedMalwareSample()**](DatabasesStreamingApi.md#streamThreatFeedMalwareSample) | **GET** /v3.4/stream/threat-feed/malware/sample | Stream a sample of the malware threat feed (CSV) |
| [**streamThreatFeedPhishing()**](DatabasesStreamingApi.md#streamThreatFeedPhishing) | **GET** /v3.4/stream/threat-feed/phishing | Stream the daily phishing threat feed (CSV) |
| [**streamThreatFeedPhishingSample()**](DatabasesStreamingApi.md#streamThreatFeedPhishingSample) | **GET** /v3.4/stream/threat-feed/phishing/sample | Stream a sample of the phishing threat feed (CSV) |
| [**streamThreatFeedSpam()**](DatabasesStreamingApi.md#streamThreatFeedSpam) | **GET** /v3.4/stream/threat-feed/spam | Stream the daily spam threat feed (CSV) |
| [**streamThreatFeedSpamSample()**](DatabasesStreamingApi.md#streamThreatFeedSpamSample) | **GET** /v3.4/stream/threat-feed/spam/sample | Stream a sample of the spam threat feed (CSV) |


## `streamDomainerCctld()`

```php
streamDomainerCctld($date, $whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream newly registered ccTLD domains (CSV)

Streams the daily file of newly registered ccTLD domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$date = new \DateTime('2026-10-01'); // \DateTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerCctld($date, $whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerCctld: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **date** | **\DateTime**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamDomainerCctldCleaned()`

```php
streamDomainerCctldCleaned($date, $whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream cleaned newly registered ccTLD domains (CSV)

Streams the daily file of cleaned newly registered ccTLD domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$date = new \DateTime('2026-10-01'); // \DateTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerCctldCleaned($date, $whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerCctldCleaned: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **date** | **\DateTime**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamDomainerCctldCleanedEmail()`

```php
streamDomainerCctldCleanedEmail($date, $whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream cleaned newly registered ccTLD domains with an email (CSV)

Streams the daily file of cleaned newly registered ccTLD domains with an email for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$date = new \DateTime('2026-10-01'); // \DateTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerCctldCleanedEmail($date, $whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerCctldCleanedEmail: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **date** | **\DateTime**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamDomainerCctldCleanedPhone()`

```php
streamDomainerCctldCleanedPhone($date, $whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream cleaned newly registered ccTLD domains with a phone (CSV)

Streams the daily file of cleaned newly registered ccTLD domains with a phone for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$date = new \DateTime('2026-10-01'); // \DateTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerCctldCleanedPhone($date, $whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerCctldCleanedPhone: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **date** | **\DateTime**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamDomainerCctldCleanedSample()`

```php
streamDomainerCctldCleanedSample($whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream a sample of cleaned newly registered ccTLD domains (CSV)

Streams a fixed sample of cleaned newly registered ccTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerCctldCleanedSample($whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerCctldCleanedSample: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamDomainerCctldSample()`

```php
streamDomainerCctldSample($whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream a sample of newly registered ccTLD domains (CSV)

Streams a fixed sample of newly registered ccTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerCctldSample($whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerCctldSample: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamDomainerDropped()`

```php
streamDomainerDropped($date, $whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream dropped domains (CSV)

Streams the daily file of dropped domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$date = new \DateTime('2026-10-01'); // \DateTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerDropped($date, $whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerDropped: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **date** | **\DateTime**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamDomainerDroppedBacklinks()`

```php
streamDomainerDroppedBacklinks($date, $whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream dropped domains with backlinks (CSV)

Streams the daily file of dropped domains with backlinks for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$date = new \DateTime('2026-10-01'); // \DateTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerDroppedBacklinks($date, $whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerDroppedBacklinks: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **date** | **\DateTime**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamDomainerDroppedBacklinksSample()`

```php
streamDomainerDroppedBacklinksSample($whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream a sample of dropped domains with backlinks (CSV)

Streams a fixed sample of dropped domains with backlinks. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerDroppedBacklinksSample($whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerDroppedBacklinksSample: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamDomainerDroppedSample()`

```php
streamDomainerDroppedSample($whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream a sample of dropped domains (CSV)

Streams a fixed sample of dropped domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerDroppedSample($whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerDroppedSample: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamDomainerExpired()`

```php
streamDomainerExpired($date, $whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream expiring domains (CSV)

Streams the daily file of expiring domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$date = new \DateTime('2026-10-01'); // \DateTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerExpired($date, $whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerExpired: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **date** | **\DateTime**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamDomainerExpiredCleaned()`

```php
streamDomainerExpiredCleaned($date, $whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream cleaned expiring domains (CSV)

Streams the daily file of cleaned expiring domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$date = new \DateTime('2026-10-01'); // \DateTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerExpiredCleaned($date, $whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerExpiredCleaned: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **date** | **\DateTime**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamDomainerExpiredCleanedEmail()`

```php
streamDomainerExpiredCleanedEmail($date, $whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream cleaned expiring domains with an email (CSV)

Streams the daily file of cleaned expiring domains with an email for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$date = new \DateTime('2026-10-01'); // \DateTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerExpiredCleanedEmail($date, $whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerExpiredCleanedEmail: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **date** | **\DateTime**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamDomainerExpiredCleanedPhone()`

```php
streamDomainerExpiredCleanedPhone($date, $whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream cleaned expiring domains with a phone (CSV)

Streams the daily file of cleaned expiring domains with a phone for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$date = new \DateTime('2026-10-01'); // \DateTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerExpiredCleanedPhone($date, $whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerExpiredCleanedPhone: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **date** | **\DateTime**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamDomainerExpiredCleanedSample()`

```php
streamDomainerExpiredCleanedSample($whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream a sample of cleaned expiring domains (CSV)

Streams a fixed sample of cleaned expiring domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerExpiredCleanedSample($whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerExpiredCleanedSample: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamDomainerExpiredSample()`

```php
streamDomainerExpiredSample($whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream a sample of expiring domains (CSV)

Streams a fixed sample of expiring domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerExpiredSample($whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerExpiredSample: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamDomainerGtld()`

```php
streamDomainerGtld($date, $whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream newly registered gTLD domains (CSV)

Streams the daily file of newly registered gTLD domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$date = new \DateTime('2026-10-01'); // \DateTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerGtld($date, $whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerGtld: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **date** | **\DateTime**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamDomainerGtldCleaned()`

```php
streamDomainerGtldCleaned($date, $whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream cleaned newly registered gTLD domains (CSV)

Streams the daily file of cleaned newly registered gTLD domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$date = new \DateTime('2026-10-01'); // \DateTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerGtldCleaned($date, $whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerGtldCleaned: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **date** | **\DateTime**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamDomainerGtldCleanedEmail()`

```php
streamDomainerGtldCleanedEmail($date, $whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream cleaned newly registered gTLD domains with an email (CSV)

Streams the daily file of cleaned newly registered gTLD domains with an email for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$date = new \DateTime('2026-10-01'); // \DateTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerGtldCleanedEmail($date, $whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerGtldCleanedEmail: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **date** | **\DateTime**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamDomainerGtldCleanedPhone()`

```php
streamDomainerGtldCleanedPhone($date, $whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream cleaned newly registered gTLD domains with a phone (CSV)

Streams the daily file of cleaned newly registered gTLD domains with a phone for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$date = new \DateTime('2026-10-01'); // \DateTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerGtldCleanedPhone($date, $whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerGtldCleanedPhone: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **date** | **\DateTime**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamDomainerGtldCleanedSample()`

```php
streamDomainerGtldCleanedSample($whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream a sample of cleaned newly registered gTLD domains (CSV)

Streams a fixed sample of cleaned newly registered gTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerGtldCleanedSample($whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerGtldCleanedSample: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamDomainerGtldSample()`

```php
streamDomainerGtldSample($whois, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream a sample of newly registered gTLD domains (CSV)

Streams a fixed sample of newly registered gTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$whois = true; // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamDomainerGtldSample($whois, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamDomainerGtldSample: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamThreatFeedMalware()`

```php
streamThreatFeedMalware($date, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream the daily malware threat feed (CSV)

Streams the daily malware threat feed for a given date. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$date = new \DateTime('2026-10-01'); // \DateTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamThreatFeedMalware($date, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamThreatFeedMalware: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **date** | **\DateTime**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamThreatFeedMalwareSample()`

```php
streamThreatFeedMalwareSample($offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream a sample of the malware threat feed (CSV)

Streams a fixed sample of the malware threat feed. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamThreatFeedMalwareSample($offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamThreatFeedMalwareSample: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamThreatFeedPhishing()`

```php
streamThreatFeedPhishing($date, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream the daily phishing threat feed (CSV)

Streams the daily phishing threat feed for a given date. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$date = new \DateTime('2026-10-01'); // \DateTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamThreatFeedPhishing($date, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamThreatFeedPhishing: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **date** | **\DateTime**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamThreatFeedPhishingSample()`

```php
streamThreatFeedPhishingSample($offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream a sample of the phishing threat feed (CSV)

Streams a fixed sample of the phishing threat feed. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamThreatFeedPhishingSample($offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamThreatFeedPhishingSample: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamThreatFeedSpam()`

```php
streamThreatFeedSpam($date, $offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream the daily spam threat feed (CSV)

Streams the daily spam threat feed for a given date. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKeyAuth
$config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKey('apiKey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = WhoisFreaks\Configuration::getDefaultConfiguration()->setApiKeyPrefix('apiKey', 'Bearer');


$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$date = new \DateTime('2026-10-01'); // \DateTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamThreatFeedSpam($date, $offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamThreatFeedSpam: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **date** | **\DateTime**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

[ApiKeyAuth](../../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `streamThreatFeedSpamSample()`

```php
streamThreatFeedSpamSample($offset, $limit): string
```
### URI(s):
- https://files.whoisfreaks.com 
Stream a sample of the spam threat feed (CSV)

Streams a fixed sample of the spam threat feed. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new WhoisFreaks\Api\DatabasesStreamingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$offset = 0; // int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
$limit = 100; // int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.

$hostIndex = 0;
$variables = [
];

try {
    $result = $apiInstance->streamThreatFeedSpamSample($offset, $limit, $hostIndex, $variables);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DatabasesStreamingApi->streamThreatFeedSpamSample: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |
| hostIndex | null|int | Host index. Defaults to null. If null, then the library will use $this->hostIndex instead | [optional] |
| variables | array | Associative array of variables to pass to the host. Defaults to empty array. | [optional] |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
