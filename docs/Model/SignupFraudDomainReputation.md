# # SignupFraudDomainReputation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**verdict** | **string** | Domain Reputation verdict. | [optional]
**severity** | **string** | Severity of the main threat. | [optional]
**confidence** | **float** | Confidence of the verdict, 0 to 1. | [optional]
**trustScore** | **int** | 0 to 100; higher is more trustworthy. | [optional]
**trustBand** | **string** | Band of trust_score. | [optional]
**isDga** | **bool** | The name looks algorithmically generated. | [optional]
**dgaScore** | **float** | 0 to 1 DGA likelihood. | [optional]
**threatTypes** | **string[]** | Threat categories matched, such as phishing or spam. | [optional]
**pivotMatches** | [**\WhoisFreaks\Model\SignupFraudDomainReputationPivotMatchesInner[]**](SignupFraudDomainReputationPivotMatchesInner.md) | Infrastructure shared with known malicious domains. | [optional]
**recommendedAction** | **string** | Domain Reputation&#39;s own recommendation. | [optional]
**deliverabilityScore** | **int** | Email setup score, 0 to 100. | [optional]
**deliverabilityGrade** | **string** | Grade of deliverability_score. | [optional]
**dkimFound** | **bool** | A DKIM selector was found. | [optional]
**whyFlagged** | **string[]** | Human-readable reasons from Domain Reputation. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
