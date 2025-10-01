//[transfer-manager](../../../index.md)/[eu.europa.ec.eudi.iso18013.transfer.response](../index.md)/[RequestedDocuments](index.md)

# RequestedDocuments

class [RequestedDocuments](index.md)(documents: List&lt;[RequestedDocument](../-requested-document/index.md)&gt;) : List&lt;[RequestedDocument](../-requested-document/index.md)&gt; 

Wrapper class that contains the requested documents

#### Parameters

androidJvm

| | |
|---|---|
| documents | the list of requested documents |

## Constructors

| | |
|---|---|
| [RequestedDocuments](-requested-documents.md) | [androidJvm]<br>constructor(vararg documents: [RequestedDocument](../-requested-document/index.md))<br>Constructor that takes a vararg of [RequestedDocument](../-requested-document/index.md) and converts it to a list<br>constructor(documents: List&lt;[RequestedDocument](../-requested-document/index.md)&gt;) |

## Properties

| Name | Summary |
|---|---|
| [size](index.md#844915858%2FProperties%2F-360525760) | [androidJvm]<br>open override val [size](index.md#844915858%2FProperties%2F-360525760): Int |

## Functions

| Name | Summary |
|---|---|
| [asMap](../../eu.europa.ec.eudi.iso18013.transfer/as-map.md) | [androidJvm]<br>@JvmName(name = &quot;docItemsToNameSpaces&quot;)<br>fun List&lt;[DocItem](../-doc-item/index.md)&gt;.[asMap](../../eu.europa.ec.eudi.iso18013.transfer/as-map.md)(): Map&lt;NameSpace, List&lt;ElementIdentifier&gt;&gt;<br>Converts a List of [DocItem](../-doc-item/index.md) to a Map of NameSpace to List of ElementIdentifier |
| [contains](index.md#-727319710%2FFunctions%2F-360525760) | [androidJvm]<br>open operator override fun [contains](index.md#-727319710%2FFunctions%2F-360525760)(element: [RequestedDocument](../-requested-document/index.md)): Boolean |
| [containsAll](index.md#1231303881%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [containsAll](index.md#1231303881%2FFunctions%2F-360525760)(elements: Collection&lt;[RequestedDocument](../-requested-document/index.md)&gt;): Boolean |
| [forEach](index.md#-903301123%2FFunctions%2F-360525760) | [androidJvm]<br>open fun [forEach](index.md#-903301123%2FFunctions%2F-360525760)(p0: Consumer&lt;in [RequestedDocument](../-requested-document/index.md)&gt;) |
| [get](index.md#961975567%2FFunctions%2F-360525760) | [androidJvm]<br>open operator override fun [get](index.md#961975567%2FFunctions%2F-360525760)(index: Int): [RequestedDocument](../-requested-document/index.md) |
| [indexOf](index.md#-2104361780%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [indexOf](index.md#-2104361780%2FFunctions%2F-360525760)(element: [RequestedDocument](../-requested-document/index.md)): Int |
| [isEmpty](index.md#-1000881820%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [isEmpty](index.md#-1000881820%2FFunctions%2F-360525760)(): Boolean |
| [iterator](index.md#-1577986619%2FFunctions%2F-360525760) | [androidJvm]<br>open operator override fun [iterator](index.md#-1577986619%2FFunctions%2F-360525760)(): Iterator&lt;[RequestedDocument](../-requested-document/index.md)&gt; |
| [lastIndexOf](index.md#1583655938%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [lastIndexOf](index.md#1583655938%2FFunctions%2F-360525760)(element: [RequestedDocument](../-requested-document/index.md)): Int |
| [listIterator](index.md#-236165689%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [listIterator](index.md#-236165689%2FFunctions%2F-360525760)(): ListIterator&lt;[RequestedDocument](../-requested-document/index.md)&gt;<br>open override fun [listIterator](index.md#845091493%2FFunctions%2F-360525760)(index: Int): ListIterator&lt;[RequestedDocument](../-requested-document/index.md)&gt; |
| [parallelStream](index.md#-1592339412%2FFunctions%2F-360525760) | [androidJvm]<br>open fun [parallelStream](index.md#-1592339412%2FFunctions%2F-360525760)(): Stream&lt;[RequestedDocument](../-requested-document/index.md)&gt; |
| [spliterator](index.md#703021258%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [spliterator](index.md#703021258%2FFunctions%2F-360525760)(): Spliterator&lt;[RequestedDocument](../-requested-document/index.md)&gt; |
| [stream](index.md#135225651%2FFunctions%2F-360525760) | [androidJvm]<br>open fun [stream](index.md#135225651%2FFunctions%2F-360525760)(): Stream&lt;[RequestedDocument](../-requested-document/index.md)&gt; |
| [subList](index.md#423386006%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [subList](index.md#423386006%2FFunctions%2F-360525760)(fromIndex: Int, toIndex: Int): List&lt;[RequestedDocument](../-requested-document/index.md)&gt; |
| [toArray](index.md#-1215154575%2FFunctions%2F-360525760) | [androidJvm]<br>open fun &lt;[T](index.md#-1215154575%2FFunctions%2F-360525760) : Any&gt; [~~toArray~~](index.md#-1215154575%2FFunctions%2F-360525760)(p0: IntFunction&lt;Array&lt;[T](index.md#-1215154575%2FFunctions%2F-360525760)&gt;&gt;): Array&lt;[T](index.md#-1215154575%2FFunctions%2F-360525760)&gt; |
