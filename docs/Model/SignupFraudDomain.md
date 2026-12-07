# # SignupFraudDomain

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | The email&#39;s domain. | [optional]
**isTrustedProvider** | **bool** | Well-established email provider. | [optional]
**isKnownAbusive** | **bool** | Known disposable or abusive email provider (a hard block). | [optional]
**registered** | **bool** | The domain is registered. | [optional]
**createdDate** | **\DateTime** | Registration date. | [optional]
**updatedDate** | **\DateTime** | Last update of the registration. | [optional]
**expiryDate** | **\DateTime** | Expiry date. | [optional]
**ageDays** | **int** | Days since registration. | [optional]
**registrar** | **string** | Registrar name. | [optional]
**privacyWhois** | **bool** | The registrant is hidden or redacted. | [optional]
**mxRecords** | **string[]** | The domain&#39;s mail servers. | [optional]
**mxProvider** | **string** | Mail provider recognised from the MX records, such as google, microsoft, zoho, proofpoint. | [optional]
**hasNullMx** | **bool** | The domain publishes a null MX and accepts no email (a hard block). | [optional]
**disposableMxHost** | **string** | The mail server shared with known disposable services, when one is found. | [optional]
**hasSpf** | **bool** | The domain publishes an SPF record. | [optional]
**hasDmarc** | **bool** | The domain publishes a DMARC record. | [optional]
**dmarcPolicy** | **string** | The DMARC policy, when DMARC exists. | [optional]
**isRiskyTld** | **bool** | The TLD is frequently abused. | [optional]
**isSpamListed** | **bool** | The domain is listed in spam databases. | [optional]
**reputation** | [**\WhoisFreaks\Model\SignupFraudDomainReputation**](SignupFraudDomainReputation.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
