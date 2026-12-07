# # SignupFraudEmail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | **string** | The address as sent. | [optional]
**normalized** | **string** | The address with +tags removed (and dots removed for Gmail). | [optional]
**isFreeProvider** | **bool** | The domain is a free mail provider such as Gmail or Outlook. | [optional]
**isDisposable** | **bool** | The domain is a disposable or temporary email service. | [optional]
**isRole** | **bool** | Role or shared address (admin@, info@, support@...). | [optional]
**isSubaddressed** | **bool** | The address uses a +tag. | [optional]
**isRelay** | **bool** | Privacy relay or alias, such as Apple Hide My Email. | [optional]
**usernameRandomScore** | **float** | 0 to 1, how machine-generated the username looks. Higher is more random. | [optional]
**didYouMean** | **string** | The likely intended address when the domain looks like a typo of a popular mail domain. Present only then. | [optional]
**deliverability** | **string** | Result of the mailbox check. Present only when the mailbox was checked. | [optional]
**isCatchAll** | **bool** | The domain accepts mail for any address. Mailbox check only. | [optional]
**isMailboxFull** | **bool** | The mailbox is full, often a sign it is abandoned. Mailbox check only. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
