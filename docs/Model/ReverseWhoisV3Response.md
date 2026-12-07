# # ReverseWhoisV3Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **bool** |  | [optional]
**totalRecords** | **int** | Approximate number of distinct matching domains | [optional]
**currentPage** | **int** |  | [optional]
**totalPages** | **int** |  | [optional]
**hasNextPage** | **bool** | True when nextPageToken is set. The page after the last full page can come back empty. | [optional]
**nextPageToken** | **string** | Pass as pageToken to get the next page | [optional]
**data** | [**\WhoisFreaks\Model\WhoisRecordV3[]**](WhoisRecordV3.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
