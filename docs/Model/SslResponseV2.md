# # SslResponseV2

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domainName** | **string** |  | [optional]
**queryTime** | **string** | yyyy-MM-dd HH:mm:ss | [optional]
**ipAddress** | **string** | IP address the non-SNI certificates were fetched from | [optional]
**sniSslCertificates** | [**\WhoisFreaks\Model\SslCertificate[]**](SslCertificate.md) |  | [optional]
**nonSniSslCertificates** | [**\WhoisFreaks\Model\SslCertificate[]**](SslCertificate.md) |  | [optional]
**sniSslRaw** | **string** | Raw PEM of the SNI certificates, with sslRaw&#x3D;true | [optional]
**nonSniSslRaw** | **string** | Raw PEM of the non-SNI certificates, with sslRaw&#x3D;true | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
