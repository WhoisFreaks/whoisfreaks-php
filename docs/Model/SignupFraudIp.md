# # SignupFraudIp

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | **string** | The IP as sent. | [optional]
**isPublic** | **bool** | false for private or reserved IPs; then no IP lookup is made and private_ip is added. | [optional]
**countryCode** | **string** | ISO 3166-1 alpha-2 country of the IP. | [optional]
**countryName** | **string** | Country name. | [optional]
**asn** | **string** | Autonomous system number. | [optional]
**asOrganization** | **string** | Organization that owns the AS. | [optional]
**asType** | **string** | Type of network, as reported by the IP Reputation API. | [optional]
**threatScore** | **int** | 0 to 100; 50 or more adds elevated_threat_ip, 75 or more high_threat_ip. | [optional]
**isVpn** | **bool** | VPN service. | [optional]
**isProxy** | **bool** | Proxy. | [optional]
**isResidentialProxy** | **bool** | Residential proxy network. | [optional]
**isTor** | **bool** | Tor exit node. | [optional]
**isRelay** | **bool** | Privacy relay egress, such as iCloud Private Relay. | [optional]
**isAnonymous** | **bool** | Any anonymizer (VPN, proxy, Tor or relay). | [optional]
**isKnownAttacker** | **bool** | Known source of attacks. | [optional]
**isBot** | **bool** | Bot activity seen from this IP. | [optional]
**isKnownGoodBot** | **bool** | A known good bot, such as a search engine crawler. | [optional]
**isSpam** | **bool** | Associated with spam. | [optional]
**isCloudProvider** | **bool** | Cloud or hosting provider. | [optional]
**cloudProvider** | **string** | Name of the cloud provider, when known. | [optional]
**isCorporateGateway** | **bool** | Corporate secure web gateway (Zscaler, Netskope...); lowers the score. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
