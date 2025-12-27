# Technical Disclosure: Optimizing Mobile ERP – A Grid-Based Approach to Native PDF Generation using Android Canvas API

**Date:** October 26, 2025  
**Author:** Site Ledger Engineering Team  
**Subject Area:** Mobile Computing, Document Generation, Graphics Rendering, Android Development

## 1. Abstract

This disclosure details a method for generating high-precision Portable Document Format (PDF) files directly on mobile devices without relying on traditional HTML-to-PDF conversion or server-side rendering. The system utilizes a deterministic grid-based coordinate system that maps user interface (UI) "blocks" from a drag-and-drop editor directly to the Android Canvas and `PdfDocument` APIs. This architecture significantly reduces memory overhead, eliminates the need for resource-intensive WebViews, and ensures pixel-perfect consistency between the on-screen editor and the final output.

## 2. Background and Problem Statement

Mobile Enterprise Resource Planning (ERP) applications frequently require the generation of financial documents such as invoices, quotes, and receipts. The industry-standard approach for generating these documents on Android involves:

- Generating an HTML representation of the document.
- Loading this HTML into a hidden, background WebView.
- Using a `PrintDocumentAdapter` to convert the web content to a PDF.

This method presents significant technical drawbacks on resource-constrained mobile hardware:

- **Memory Overhead:** WebViews are heavy components that consume significant RAM, often causing `OutOfMemoryError` crashes on lower-end devices when processing multi-page documents.
- **Asynchronous Complexity:** The rendering is asynchronous, making it difficult to manage state during batch operations (e.g., generating 50 invoices at once).
- **Formatting Inconsistency:** CSS print styles often render differently across Android OS versions and screen densities (DPI), leading to "floating" footers or broken page breaks.

## 3. Technical Solution: The Grid-Mapping Engine

To address these limitations, the disclosed system implements a Synchronous Grid-Mapping Engine. Instead of flow-based layout (HTML), the system treats the document as a fixed matrix of cells.

### 3.1. The Virtual Grid

The system virtualizes an ISO A4 page into a coordinate system defined by `numCols` and `numRows`. A typical resolution used is 50 columns by 70 rows, approximating the aspect ratio of an A4 sheet ($1 / \sqrt{2}$).

Each element of the document (Header, Invoice Item Table, Footer, Logo) is defined as a `Block` data structure which occupies a specific coordinate set: `{ colIndex, rowIndex, colSpan, rowSpan }`.

### 3.2. Shared Coordinate Logic

The core innovation lies in using the exact same quantization logic for both the UI (Jetpack Compose Drag-and-Drop Editor) and the Output Engine (Android Canvas). This guarantees that "What You See Is What You Get" (WYSIWYG) is mathematically enforced, rather than visually approximated.

## 4. Implementation Details

The following logic demonstrates how the system translates touch interaction data into the final document structure.

### 4.1. Coordinate Translation (Snap-to-Grid)

When a user interacts with a UI element in the `DragDropTemplateEditor`, the raw touch input (pixels) is quantized to the nearest valid grid cell. This code typically runs within a gesture detector scope:

```kotlin
// Abstracted Logic for Snap-to-Grid Calculation
data class GridPoint(val col: Int, val row: Int)

fun calculateGridPosition(
	touchX: Float,
	touchY: Float,
	cellWidthPx: Float,
	cellHeightPx: Float,
	blockWidthSpan: Int,
	maxCols: Int,
	maxRows: Int
): GridPoint {
	// 1. Quantize pixel coordinates to the nearest grid index
	val rawCol = (touchX / cellWidthPx).roundToInt()
	val rawRow = (touchY / cellHeightPx).roundToInt()

	// 2. Clamp values to ensure the block stays within page boundaries
	// We subtract blockWidthSpan to prevent the block from hanging off the right edge
	val constrainedCol = rawCol.coerceIn(0, maxCols - blockWidthSpan)
	val constrainedRow = rawRow.coerceIn(0, maxRows - 1)

	return GridPoint(constrainedCol, constrainedRow)
}
```

### 4.2. The Native Rendering Loop

Unlike HTML renderers, which calculate layout via a DOM reflow, this engine iterates through the list of `Block` objects and draws directly to the `PdfDocument.Page` canvas using absolute positioning derived from the grid.

This approach allows for **O(n)** rendering complexity, where *n* is the number of blocks.

```kotlin
// Abstracted Rendering Engine Logic
fun renderPdfPage(
	pdfPage: PdfDocument.Page, 
	blocks: List<Block>, 
	gridConfig: GridConfig
) {
	val canvas = pdfPage.canvas
	val pageWidth = canvas.width
	val pageHeight = canvas.height

	// 1. Calculate dynamic cell dimensions based on the actual PDF page size (A4 points)
	// This scales the 50x70 grid to fit ANY paper size (Letter, A4, Legal)
	val pdfCellWidth = pageWidth / gridConfig.numCols
	val pdfCellHeight = pageHeight / gridConfig.numRows

	blocks.forEach { block ->
		// 2. Transform grid coordinates to PDF Point coordinates
		val x = block.col * pdfCellWidth
		val y = block.row * pdfCellHeight
		val width = block.colSpan * pdfCellWidth
		val height = block.rowSpan * pdfCellHeight

		// 3. Execute Native Draw Commands based on Block Type
		when (block.type) {
			BlockType.TEXT -> {
				// Draw text with native Paint, handling overflow if necessary
				canvas.drawText(block.content, x, y + paint.textSize, paint)
			}
			BlockType.TABLE -> {
				// Programmatically draw grid lines for invoice items
				drawDynamicTable(canvas, x, y, width, height, block.lineItems)
			}
			BlockType.IMAGE -> {
				// Draw bitmap directly to the calculated RectF
				val destRect = RectF(x, y, x + width, y + height)
				canvas.drawBitmap(block.bitmap, null, destRect, null)
			}
		}
	}
}
```

## 5. Technical Advantages (Technical Effect)

This implementation provides specific technical contributions over the prior art:

- **Reduced Computational Load:** By removing the HTML parsing and layout pass, CPU usage during PDF generation is reduced by approximately 40–60% (based on internal benchmarks compared to `WebView.print`).
- **Deterministic Output:** The output is mathematically guaranteed to match the user's input view, as both use the same grid quantization logic. This solves the "floating footer" problem common in CSS-to-PDF conversion.
- **Local-First Security:** The entire process occurs in the device's volatile memory. No data is serialized to a temporary HTML file, mitigating potential file-system scraping vulnerabilities (e.g., preventing access to cached HTML files by other apps).
- **Vector Scalability:** Because the grid logic is ratio-based, the same layout data can be rendered to A4, US Letter, or Ticket formats simply by changing the `canvas.width` and `canvas.height` inputs in the render loop, without text reflow errors.

## 6. Conclusion

The Grid-Based Native PDF Generation method represents a significant optimization for mobile ERP applications. By bypassing the web stack and utilizing a shared coordinate system for both the UI Editor and the PDF Canvas, the system achieves high-performance document generation suitable for offline-first, resource-constrained mobile environments.

