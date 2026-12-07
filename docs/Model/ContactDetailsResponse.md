# # ContactDetailsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domainName** | **string** | The hostname that was looked up, lowercased, with a leading www. removed and an internationalized name in its xn-- form. | [optional]
**page** | **int** | The page returned, starting at 1. | [optional]
**totalPages** | **int** | Number of pages for the contacts you asked for (all types, or only the type you passed), at up to 100 contacts per page. | [optional]
**totalEmails** | **int** | Number of emails the site has. Left out when type is phone or fax. | [optional]
**totalPhones** | **int** | Number of phone numbers the site has. Left out when type is email or fax. | [optional]
**totalFaxes** | **int** | Number of fax numbers the site has. Left out when type is email or phone. | [optional]
**contacts** | [**\WhoisFreaks\Model\ContactDetail[]**](ContactDetail.md) | The site&#39;s contacts on this page. Without type, all three types are mixed in a fixed order, so paging never repeats or skips a contact. With type, they are ranked best first. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
