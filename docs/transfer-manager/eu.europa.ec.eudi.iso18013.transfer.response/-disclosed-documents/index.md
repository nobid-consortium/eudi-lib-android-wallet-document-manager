//[transfer-manager](../../../index.md)/[eu.europa.ec.eudi.iso18013.transfer.response](../index.md)/[DisclosedDocuments](index.md)

# DisclosedDocuments

class [DisclosedDocuments](index.md)(documents: List&lt;[DisclosedDocument](../-disclosed-document/index.md)&gt; = emptyList()) : List&lt;[DisclosedDocument](../-disclosed-document/index.md)&gt; 

The list of disclosed documents, the documents and their elements that the holder has disclosed to the verifier.

#### Parameters

androidJvm

| | |
|---|---|
| documents | the list of disclosed documents |

## Constructors

| | |
|---|---|
| [DisclosedDocuments](-disclosed-documents.md) | [androidJvm]<br>constructor(vararg documents: [DisclosedDocument](../-disclosed-document/index.md))<br>Constructor for vararg DisclosedDocument parameters<br>constructor(documents: List&lt;[DisclosedDocument](../-disclosed-document/index.md)&gt; = emptyList()) |

## Properties

| Name | Summary |
|---|---|
| [size](../-requested-documents/index.md#844915858%2FProperties%2F-360525760) | [androidJvm]<br>open override val [size](../-requested-documents/index.md#844915858%2FProperties%2F-360525760): Int |

## Functions

| Name | Summary |
|---|---|
| [asMap](../../eu.europa.ec.eudi.iso18013.transfer/as-map.md) | [androidJvm]<br>@JvmName(name = &quot;docItemsToNameSpaces&quot;)<br>fun List&lt;[DocItem](../-doc-item/index.md)&gt;.[asMap](../../eu.europa.ec.eudi.iso18013.transfer/as-map.md)(): Map&lt;NameSpace, List&lt;ElementIdentifier&gt;&gt;<br>Converts a List of [DocItem](../-doc-item/index.md) to a Map of NameSpace to List of ElementIdentifier |
| [contains](index.md#-350827050%2FFunctions%2F-360525760) | [androidJvm]<br>open operator override fun [contains](index.md#-350827050%2FFunctions%2F-360525760)(element: [DisclosedDocument](../-disclosed-document/index.md)): Boolean |
| [containsAll](index.md#17674453%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [containsAll](index.md#17674453%2FFunctions%2F-360525760)(elements: Collection&lt;[DisclosedDocument](../-disclosed-document/index.md)&gt;): Boolean |
| [forEach](index.md#-2116930551%2FFunctions%2F-360525760) | [androidJvm]<br>open fun [forEach](index.md#-2116930551%2FFunctions%2F-360525760)(p0: Consumer&lt;in [DisclosedDocument](../-disclosed-document/index.md)&gt;) |
| [get](../-requested-documents/index.md#961975567%2FFunctions%2F-360525760) | [androidJvm]<br>open operator override fun [get](../-requested-documents/index.md#961975567%2FFunctions%2F-360525760)(index: Int): [DisclosedDocument](../-disclosed-document/index.md) |
| [indexOf](index.md#-1727869120%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [indexOf](index.md#-1727869120%2FFunctions%2F-360525760)(element: [DisclosedDocument](../-disclosed-document/index.md)): Int |
| [isEmpty](../-requested-documents/index.md#-1000881820%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [isEmpty](../-requested-documents/index.md#-1000881820%2FFunctions%2F-360525760)(): Boolean |
| [iterator](../-requested-documents/index.md#-1577986619%2FFunctions%2F-360525760) | [androidJvm]<br>open operator override fun [iterator](../-requested-documents/index.md#-1577986619%2FFunctions%2F-360525760)(): Iterator&lt;[DisclosedDocument](../-disclosed-document/index.md)&gt; |
| [lastIndexOf](index.md#1960148598%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [lastIndexOf](index.md#1960148598%2FFunctions%2F-360525760)(element: [DisclosedDocument](../-disclosed-document/index.md)): Int |
| [listIterator](../-requested-documents/index.md#-236165689%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [listIterator](../-requested-documents/index.md#-236165689%2FFunctions%2F-360525760)(): ListIterator&lt;[DisclosedDocument](../-disclosed-document/index.md)&gt;<br>open override fun [listIterator](../-requested-documents/index.md#845091493%2FFunctions%2F-360525760)(index: Int): ListIterator&lt;[DisclosedDocument](../-disclosed-document/index.md)&gt; |
| [parallelStream](../-requested-documents/index.md#-1592339412%2FFunctions%2F-360525760) | [androidJvm]<br>open fun [parallelStream](../-requested-documents/index.md#-1592339412%2FFunctions%2F-360525760)(): Stream&lt;[DisclosedDocument](../-disclosed-document/index.md)&gt; |
| [spliterator](../-requested-documents/index.md#703021258%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [spliterator](../-requested-documents/index.md#703021258%2FFunctions%2F-360525760)(): Spliterator&lt;[DisclosedDocument](../-disclosed-document/index.md)&gt; |
| [stream](../-requested-documents/index.md#135225651%2FFunctions%2F-360525760) | [androidJvm]<br>open fun [stream](../-requested-documents/index.md#135225651%2FFunctions%2F-360525760)(): Stream&lt;[DisclosedDocument](../-disclosed-document/index.md)&gt; |
| [subList](../-requested-documents/index.md#423386006%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [subList](../-requested-documents/index.md#423386006%2FFunctions%2F-360525760)(fromIndex: Int, toIndex: Int): List&lt;[DisclosedDocument](../-disclosed-document/index.md)&gt; |
| [toArray](../-requested-documents/index.md#-1215154575%2FFunctions%2F-360525760) | [androidJvm]<br>open fun &lt;[T](../-requested-documents/index.md#-1215154575%2FFunctions%2F-360525760) : Any&gt; [~~toArray~~](../-requested-documents/index.md#-1215154575%2FFunctions%2F-360525760)(p0: IntFunction&lt;Array&lt;[T](../-requested-documents/index.md#-1215154575%2FFunctions%2F-360525760)&gt;&gt;): Array&lt;[T](../-requested-documents/index.md#-1215154575%2FFunctions%2F-360525760)&gt; |
