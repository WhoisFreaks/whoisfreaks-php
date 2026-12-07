# # SignupFraudResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**requestId** | **string** | ID of this check. Quote it when you contact support about a result. | [optional]
**verdict** | **string** | The decision for this signup. allow: let it through. review: add a step (email verification, CAPTCHA, phone check, or hold free credits). block: refuse it, or create the account without trial credits. | [optional]
**riskScore** | **int** | Sum of the weights of the reasons that fired, capped to 0 to 100. Hard-block reasons set it to 100. | [optional]
**riskLevel** | **string** | low (0 to 39), medium (40 to 69) or high (70 to 100). | [optional]
**reasons** | [**\WhoisFreaks\Model\SignupFraudReason[]**](SignupFraudReason.md) | Every signal that fired, hard blocks first, then by weight. Empty when nothing fired. | [optional]
**email** | [**\WhoisFreaks\Model\SignupFraudEmail**](SignupFraudEmail.md) |  | [optional]
**domain** | [**\WhoisFreaks\Model\SignupFraudDomain**](SignupFraudDomain.md) |  | [optional]
**ip** | [**\WhoisFreaks\Model\SignupFraudIp**](SignupFraudIp.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
