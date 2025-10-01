//[transfer-manager](../../../index.md)/[eu.europa.ec.eudi.iso18013.transfer.readerauth](../index.md)/[ReaderTrustStore](index.md)

# ReaderTrustStore

[androidJvm]\
interface [ReaderTrustStore](index.md)

Interface that defines a trust manager, used to check the validity of a document signer and the associated certificate chain.

Note that each document type should have a different trust manager; this trust manager is selected by OID in the DS certificate. These trust managers should have a specific TrustStore for each certificate and may implement specific checks required for the document type.

## Types

| Name | Summary |
|---|---|
| [Companion](-companion/index.md) | [androidJvm]<br>object [Companion](-companion/index.md) |

## Functions

| Name | Summary |
|---|---|
| [createCertificationTrustPath](create-certification-trust-path.md) | [androidJvm]<br>abstract fun [createCertificationTrustPath](create-certification-trust-path.md)(chain: List&lt;X509Certificate&gt;): List&lt;X509Certificate&gt;?<br>This method creates a certification trust path by finding a certificate in the trust store that is the issuer of a certificate in the certificate chain. It returns `null` if no trusted certificate can be found. |
| [validateCertificationTrustPath](validate-certification-trust-path.md) | [androidJvm]<br>abstract fun [validateCertificationTrustPath](validate-certification-trust-path.md)(chainToDocumentSigner: List&lt;X509Certificate&gt;): Boolean<br>This method validates that the given certificate chain is a valid chain that includes a document signer. Accepts a chain of certificates, starting with the document signer certificate, followed by any intermediate certificates up to the optional root certificate. |
