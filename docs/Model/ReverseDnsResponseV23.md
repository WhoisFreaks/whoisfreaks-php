# # ReverseDnsResponseV23

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**totalRecords** | **int** | Matching records. When totalRecordsCapped is true this is the cap, not the real total. | [optional]
**totalRecordsCapped** | **bool** | True when counting stopped at the 10,000 cap, so the real total is higher. Present from v2.3 only. | [optional]
**totalPages** | **int** |  | [optional]
**currentPage** | **int** |  | [optional]
**reverseDnsRecords** | [**\WhoisFreaks\Model\DnsEntryV22[]**](DnsEntryV22.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
