//[transfer-manager](../../index.md)/[eu.europa.ec.eudi.iso18013.transfer](index.md)

# Package-level declarations

## Types

| Name | Summary |
|---|---|
| [DeviceRequestBytes](-device-request-bytes/index.md) | [androidJvm]<br>typealias [DeviceRequestBytes](-device-request-bytes/index.md) = ByteArray |
| [DeviceResponseBytes](-device-response-bytes/index.md) | [androidJvm]<br>typealias [DeviceResponseBytes](-device-response-bytes/index.md) = ByteArray |
| [IntentToRetain](-intent-to-retain/index.md) | [androidJvm]<br>typealias [IntentToRetain](-intent-to-retain/index.md) = Boolean |
| [SessionTranscriptBytes](-session-transcript-bytes/index.md) | [androidJvm]<br>typealias [SessionTranscriptBytes](-session-transcript-bytes/index.md) = ByteArray |
| [TransferEvent](-transfer-event/index.md) | [androidJvm]<br>sealed interface [TransferEvent](-transfer-event/index.md)<br>Transfer event |
| [TransferManager](-transfer-manager/index.md) | [androidJvm]<br>interface [TransferManager](-transfer-manager/index.md) : [TransferEvent.Listenable](-transfer-event/-listenable/index.md)<br>Transfer manager interface for managing the transfer of data between the wallet and the reader. |
| [TransferManagerImpl](-transfer-manager-impl/index.md) | [androidJvm]<br>class [TransferManagerImpl](-transfer-manager-impl/index.md)@JvmOverloadsconstructor(context: Context, val requestProcessor: [RequestProcessor](../eu.europa.ec.eudi.iso18013.transfer.response/-request-processor/index.md), retrievalMethods: List&lt;[DeviceRetrievalMethod](../eu.europa.ec.eudi.iso18013.transfer.engagement/-device-retrieval-method/index.md)&gt;? = null) : [TransferManager](-transfer-manager/index.md), [ReaderTrustStoreAware](../eu.europa.ec.eudi.iso18013.transfer.readerauth/-reader-trust-store-aware/index.md)<br>Transfer Manager class used for performing device engagement and data retrieval for ISO 18013-5 and ISO 18013-7 standards. |

## Functions

| Name | Summary |
|---|---|
| [asMap](as-map.md) | [androidJvm]<br>@JvmName(name = &quot;docItemsToNameSpaces&quot;)<br>fun List&lt;[DocItem](../eu.europa.ec.eudi.iso18013.transfer.response/-doc-item/index.md)&gt;.[asMap](as-map.md)(): Map&lt;NameSpace, List&lt;ElementIdentifier&gt;&gt;<br>Converts a List of [DocItem](../eu.europa.ec.eudi.iso18013.transfer.response/-doc-item/index.md) to a Map of NameSpace to List of ElementIdentifier |
| [toDocItems](to-doc-items.md) | [androidJvm]<br>@JvmName(name = &quot;nameSpacesToDocItems&quot;)<br>fun Map&lt;NameSpace, List&lt;ElementIdentifier&gt;&gt;.[toDocItems](to-doc-items.md)(): List&lt;[DocItem](../eu.europa.ec.eudi.iso18013.transfer.response/-doc-item/index.md)&gt;<br>Converts a Map of NameSpace to List of ElementIdentifier to a List of [DocItem](../eu.europa.ec.eudi.iso18013.transfer.response/-doc-item/index.md) |
| [toKotlinResult](to-kotlin-result.md) | [androidJvm]<br>fun [RequestProcessor.ProcessedRequest](../eu.europa.ec.eudi.iso18013.transfer.response/-request-processor/-processed-request/index.md).[toKotlinResult](to-kotlin-result.md)(): Result&lt;[RequestProcessor.ProcessedRequest.Success](../eu.europa.ec.eudi.iso18013.transfer.response/-request-processor/-processed-request/-success/index.md)&gt;<br>Converts a [RequestProcessor.ProcessedRequest](../eu.europa.ec.eudi.iso18013.transfer.response/-request-processor/-processed-request/index.md) to a Result of [RequestProcessor.ProcessedRequest.Success](../eu.europa.ec.eudi.iso18013.transfer.response/-request-processor/-processed-request/-success/index.md)<br>[androidJvm]<br>fun [ResponseResult](../eu.europa.ec.eudi.iso18013.transfer.response/-response-result/index.md).[toKotlinResult](to-kotlin-result.md)(): Result&lt;[ResponseResult.Success](../eu.europa.ec.eudi.iso18013.transfer.response/-response-result/-success/index.md)&gt;<br>Converts a [ResponseResult](../eu.europa.ec.eudi.iso18013.transfer.response/-response-result/index.md) to a Result of [ResponseResult.Success](../eu.europa.ec.eudi.iso18013.transfer.response/-response-result/-success/index.md) |
