//[transfer-manager](../../../index.md)/[eu.europa.ec.eudi.iso18013.transfer.readerauth](../index.md)/[ReaderTrustStore](index.md)/[createCertificationTrustPath](create-certification-trust-path.md)

# createCertificationTrustPath

[androidJvm]\
abstract fun [createCertificationTrustPath](create-certification-trust-path.md)(chain: List&lt;X509Certificate&gt;): List&lt;X509Certificate&gt;?

This method creates a certification trust path by finding a certificate in the trust store that is the issuer of a certificate in the certificate chain. It returns `null` if no trusted certificate can be found.

#### Return

the certification path in the same order, or null if no certification trust path could be created

#### Parameters

androidJvm

| | |
|---|---|
| chain | the chain, leaf certificate first, followed by any certificate that signed the previous certificate |
