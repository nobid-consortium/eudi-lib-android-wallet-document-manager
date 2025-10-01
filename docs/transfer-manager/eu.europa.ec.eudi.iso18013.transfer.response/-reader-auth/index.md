//[transfer-manager](../../../index.md)/[eu.europa.ec.eudi.iso18013.transfer.response](../index.md)/[ReaderAuth](index.md)

# ReaderAuth

[androidJvm]\
data class [ReaderAuth](index.md)(val readerAuth: ByteArray, val readerSignIsValid: Boolean, val readerCertificateChain: List&lt;X509Certificate&gt;, val readerCertificatedIsTrusted: Boolean, val readerCommonName: String)

Reader authentication

## Constructors

| | |
|---|---|
| [ReaderAuth](-reader-auth.md) | [androidJvm]<br>constructor(readerAuth: ByteArray, readerSignIsValid: Boolean, readerCertificateChain: List&lt;X509Certificate&gt;, readerCertificatedIsTrusted: Boolean, readerCommonName: String) |

## Properties

| Name | Summary |
|---|---|
| [isVerified](is-verified.md) | [androidJvm]<br>val [isVerified](is-verified.md): Boolean<br>indicates if the reader authentication is verified |
| [readerAuth](reader-auth.md) | [androidJvm]<br>val [readerAuth](reader-auth.md): ByteArray<br>the reader authentication structure as CBOR encoded ByteArray |
| [readerCertificateChain](reader-certificate-chain.md) | [androidJvm]<br>val [readerCertificateChain](reader-certificate-chain.md): List&lt;X509Certificate&gt;<br>reader auth certificate chain as List of X509Certificate |
| [readerCertificatedIsTrusted](reader-certificated-is-trusted.md) | [androidJvm]<br>val [readerCertificatedIsTrusted](reader-certificated-is-trusted.md): Boolean<br>result of reader auth certificate path validation |
| [readerCommonName](reader-common-name.md) | [androidJvm]<br>val [readerCommonName](reader-common-name.md): String<br>the Common Name (CN) field of the reader authentication certificate |
| [readerSignIsValid](reader-sign-is-valid.md) | [androidJvm]<br>val [readerSignIsValid](reader-sign-is-valid.md): Boolean<br>indicates if the signature of reader authentication is valid |
