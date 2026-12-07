# # SignupFraudReason

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **string** | Stable identifier your systems can key off, e.g. tor_network or disposable_domain. | [optional]
**severity** | **string** | critical for hard blocks; otherwise from the weight: high (30 or more), medium (15 to 29), low (1 to 14), info (0 or negative). | [optional]
**weight** | **int** | Points this reason adds to risk_score. Negative for trust signals; 100 for hard blocks. | [optional]
**description** | **string** | Plain-English explanation of the code. | [optional]
**evidence** | **string** | The data behind the reason, such as the domain&#39;s creation date or the IP. Omitted when there is nothing to show. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
