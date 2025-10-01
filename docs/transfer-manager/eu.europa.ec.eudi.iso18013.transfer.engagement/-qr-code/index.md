//[transfer-manager](../../../index.md)/[eu.europa.ec.eudi.iso18013.transfer.engagement](../index.md)/[QrCode](index.md)

# QrCode

[androidJvm]\
data class [QrCode](index.md)(val content: String)

Wrapper for a QR code.

## Constructors

| | |
|---|---|
| [QrCode](-qr-code.md) | [androidJvm]<br>constructor(content: String)<br>Creates a QR code with the given content |

## Properties

| Name | Summary |
|---|---|
| [content](content.md) | [androidJvm]<br>val [content](content.md): String<br>the content of the QR code |

## Functions

| Name | Summary |
|---|---|
| [asBitmap](as-bitmap.md) | [androidJvm]<br>fun [asBitmap](as-bitmap.md)(size: Int): Bitmap<br>Returns the QR code as a Bitmap with the given [size](as-bitmap.md). |
| [asView](as-view.md) | [androidJvm]<br>fun [asView](as-view.md)(context: Context, size: Int): View<br>Returns the QR code as a View with the given [size](as-view.md). |
