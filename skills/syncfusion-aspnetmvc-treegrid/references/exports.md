# Exporting Data from Tree Grid

## Table of Contents

- [When to Use This](#when-to-use-this)
- [Export to Excel](#export-to-excel)
- [Export to PDF](#export-to-pdf)
- [Export to CSV](#export-to-csv)
- [Export Templates](#export-templates)
- [Export Events](#export-events)

## When to Use This

Use data export features when you need to:
- Generate reports from tree grid data
- Share data with external systems or users
- Create offline copies of hierarchical data
- Archive grid data for record keeping
- Export filtered or selected data subsets

## Export to Excel

### Basic Excel Export

```html
@Html.EJS().TreeGrid("TreeGrid")
    .DataSource(ViewBag.DataSource)
    .AllowExcelExport(true)
    .Toolbar(new List<string> { "ExcelExport" })
    .ChildMapping("Children")
    .Columns(col =>
    {
        col.Field("TaskID").HeaderText("ID").Width("80").Add();
        col.Field("TaskName").HeaderText("Task").Width("200").Add();
        col.Field("StartDate").HeaderText("Start").Type("date").Format("yMd").Width("120").Add();
        col.Field("Duration").HeaderText("Duration").Width("100").Add();
    })
    .Render()
```

Click "ExcelExport" to export grid data to Excel with hierarchy preserved.

### Programmatic Excel Export

```html
<button onclick="exportToExcel()">Export</button>

@Html.EJS().TreeGrid("TreeGrid")
    .DataSource(ViewBag.DataSource)
    .AllowExcelExport(true)
    .Columns(col =>
    {
        col.Field("TaskID").Width("80").Add();
        col.Field("TaskName").Width("200").Add();
    })
    .Render()

<script>
function exportToExcel() {
    var grid = document.getElementById('TreeGrid').ej2_instances[0];
    grid.excelExport();
}
</script>
```

### Custom Excel Export Configuration

```html
@Html.EJS().TreeGrid("TreeGrid")
    .DataSource(ViewBag.DataSource)
    .AllowExcelExport(true)
    .BeforeExcelExport("beforeExcelExport")
    .Toolbar(new List<string> { "ExcelExport" })
    .Columns(col =>
    {
        col.Field("TaskID").Width("80").Add();
        col.Field("TaskName").Width("200").Add();
        col.Field("Budget").Format("C2").Width("120").Add();
    })
    .Render()

<script>
function beforeExcelExport(args) {
    // Set file name
    args.fileName = 'TreeGridExport_' + new Date().getTime() + '.xlsx';
    
    // Customize export properties
    args.isCollapsedStateMaintained = true;  // Keep hierarchy
    
    console.log("Exporting to: " + args.fileName);
}
</script>
```

### Excel Export Options

Set these fields in the object passed to `excelExport`:

- `includeHiddenColumn: true` exports columns that have `Visible(false)`.
- `fileName: "new.xlsx"` sets the name of the downloaded file.

```html
<script>
    function toolbarClick(args) {
        if (args.item.text === 'Excel Export') {
            var treegrid = document.getElementById('TreeGrid').ej2_instances[0];
            treegrid.excelExport({ includeHiddenColumn: true, fileName: 'tasks.xlsx' });
        }
    }
</script>
```

### Excel Theme

By default, Excel export uses the Material theme. Set `theme` in the export properties to change the font and colour of the header, record and caption rows:

```javascript
var exportProperties = {
    theme: {
        header: { fontName: 'Segoe UI', fontColor: '#666666' },
        record: { fontName: 'Segoe UI', fontColor: '#666666' },
        caption: { fontName: 'Segoe UI', fontColor: '#666666' }
    }
};
treegrid.excelExport(exportProperties);
```

### Excel Header and Footer

Add rows above the grid with `header`, and below it with `footer`. Each row has `cells`. A cell can span columns with `colSpan`, and can hold a `value`, a `style`, or a `hyperlink`.

```javascript
var excelExportProperties = {
    header: {
        headerRows: 2,
        rows: [
            { cells: [{ colSpan: 4, value: 'Northwind Traders', style: { fontSize: 20, hAlign: 'Center', bold: true } }] },
            { cells: [{ colSpan: 4, value: 'Suite 200, Morrisville, NC', style: { hAlign: 'Center' } }] }
        ]
    },
    footer: {
        footerRows: 1,
        rows: [
            { cells: [{ colSpan: 4, value: 'Thank you for your business!', style: { hAlign: 'Center', bold: true } }] }
        ]
    }
};
treegrid.excelExport(excelExportProperties);
```

The doc example sets `headerRows: 7` and `footerRows: 4`, but defines six header rows and two footer rows. Check how the row counts are used before you rely on them.

## Export to PDF

### Basic PDF Export

```html
@Html.EJS().TreeGrid("TreeGrid")
    .DataSource(ViewBag.DataSource)
    .AllowPdfExport(true)
    .Toolbar(new List<string> { "PdfExport" })
    .ChildMapping("Children")
    .Columns(col =>
    {
        col.Field("TaskID").HeaderText("ID").Width("80").Add();
        col.Field("TaskName").HeaderText("Task").Width("200").Add();
    })
    .Render()
```

### Programmatic PDF Export

```html
<button onclick="exportToPDF()">Export PDF</button>

<script>
function exportToPDF() {
    var grid = document.getElementById('TreeGrid').ej2_instances[0];
    grid.pdfExport();
}
</script>
```

### Custom PDF Configuration

```html
@Html.EJS().TreeGrid("TreeGrid")
    .DataSource(ViewBag.DataSource)
    .AllowPdfExport(true)
    .BeforePdfExport("beforePdfExport")
    .Columns(col =>
    {
        col.Field("TaskID").Width("80").Add();
        col.Field("TaskName").Width("200").Add();
    })
    .Render()

<script>
function beforePdfExport(args) {
    // PDF Configuration
    args.fileName = 'TreeGrid_Report_' + new Date().toISOString().split('T')[0] + '.pdf';
    args.orientation = 'Portrait';  // Or 'Landscape'
    args.pageSize = 'A4';
    
    // Customize PDF
    args.isCollapsedStateMaintained = true;
}
</script>
```

### PDF Export Options

Set these fields in the object passed to `pdfExport`:

- `includeHiddenColumn: true` exports columns that have `Visible(false)`.
- `fileName` sets the name of the downloaded file.
- `pageOrientation: 'Landscape'` changes the page from portrait (the default).
- `theme` changes the fonts. The standard fonts are Helvetica (default), TimesRoman, Courier and Symbol.

```javascript
var pdfExportProperties = {
    pageOrientation: 'Landscape',
    includeHiddenColumn: true,
    theme: {
        header: { font: new ej.pdfexport.PdfStandardFont(ej.pdfexport.PdfFontFamily.TimesRoman, 11, PdfFontStyle.Bold) },
        caption: { font: new ej.pdfexport.PdfStandardFont(ej.pdfexport.PdfFontFamily.TimesRoman, 9) },
        record: { font: new ej.pdfexport.PdfStandardFont(ej.pdfexport.PdfFontFamily.TimesRoman, 10) }
    }
};
treegrid.pdfExport(pdfExportProperties);
```

For a custom font, the doc uses `PdfTrueTypeFont`, which accepts the font in base64 format. The doc's full setup for custom fonts was not checked in this update.

### PDF Cell Style

Use the `PdfQueryCellInfo` event to change the style of a cell in the PDF. It runs for each cell in the export. Set `args.style` to change the cell. The example below colours the Duration cell by its value:

```javascript
function pdfQueryCellInfo(args) {
    if (args.column.field === 'Duration') {
        if (+args.value === 0 || args.value === '') {
            args.style = { backgroundColor: '#336c12' };
        } else if (args.value < 3) {
            args.style = { backgroundColor: '#7b2b1d' };
        }
    }
}
```

Register it with `.PdfQueryCellInfo("pdfQueryCellInfo")` on the Tree Grid.

### PDF Header and Footer

Add content to the `header` or `footer` property of the PDF export properties. Each item in `contents` has a `type`:

| Type | Use |
|------|-----|
| `Text` | Text at a position (`value`, `position`, `style`) |
| `Line` | Line between two points. `dashStyle` is `dash`, `dot`, `dashdot`, `dashdotdot` or `solid` |
| `PageNumber` | Page number. `pageNumberType` is `LowerLatin`, `UpperLatin`, `LowerRoman`, `UpperRoman` or `Number` (doc value `Arabic`). `format` can be `'Page {$current} of {$total}'` |
| `Image` | Base64 image at a position and size |

```javascript
var exportProperties = {
    header: {
        fromTop: 0,
        height: 130,
        contents: [
            { type: 'Text', value: 'Task Details', position: { x: 0, y: 50 }, style: { textBrushColor: '#000000', fontSize: 13 } },
            { type: 'Line', style: { penColor: '#000080', penSize: 2, dashStyle: 'Solid' }, points: { x1: 0, y1: 4, x2: 685, y2: 4 } }
        ]
    }
};
```

## Export to CSV

### CSV Export

```html
@Html.EJS().TreeGrid("TreeGrid")
    .DataSource(ViewBag.DataSource)
    .AllowExcelExport(true)
    .ActionComplete("onActionComplete")
    .Toolbar(new List<string> { "ExcelExport" })
    .Columns(col =>
    {
        col.Field("TaskID").Width("80").Add();
        col.Field("TaskName").Width("200").Add();
    })
    .Render()

<script>
function onActionComplete(args) {
    if (args.requestType === 'excel') {
        // Called after export
        console.log("Export completed");
    }
}

// Programmatic CSV export
function exportToCSV() {
    var grid = document.getElementById('TreeGrid').ej2_instances[0];
    var csv = convertGridToCSV(grid.getCurrentViewRecords());
    downloadCSV(csv, 'treegrid-data.csv');
}

function convertGridToCSV(data) {
    var csv = 'ID,Task Name,Start Date,Duration\n';
    data.forEach(row => {
        csv += row.TaskID + ',' + row.TaskName + ',' + row.StartDate + ',' + row.Duration + '\n';
    });
    return csv;
}

function downloadCSV(csv, filename) {
    var blob = new Blob([csv], { type: 'text/csv' });
    var url = window.URL.createObjectURL(blob);
    var a = document.createElement('a');
    a.href = url;
    a.download = filename;
    a.click();
}
</script>
```

## Export Templates

### Custom Export Template

```html
@Html.EJS().TreeGrid("TreeGrid")
    .DataSource(ViewBag.DataSource)
    .AllowExcelExport(true)
    .ExcelExportProperties(export =>
    {
        export.Columns(col =>
        {
            col.Field("TaskID").HeaderText("Task ID").Format("N0").Width(100).Add();
            col.Field("TaskName").HeaderText("Task Name").Width(200).Add();
            col.Field("Budget").HeaderText("Budget").Format("C2").Width(100).Add();
        });
    })
    .Toolbar(new List<string> { "ExcelExport" })
    .Columns(col =>
    {
        col.Field("TaskID").Width("80").Add();
        col.Field("TaskName").Width("200").Add();
        col.Field("Budget").Format("C2").Width("120").Add();
    })
    .Render()
```

### Export with Filtered Data

```html
<button onclick="exportFiltered()">Export Filtered Data</button>

<script>
function exportFiltered() {
    var grid = document.getElementById('TreeGrid').ej2_instances[0];
    
    // Only export visible (filtered) rows
    var filteredRecords = grid.getCurrentViewRecords();
    var csv = 'ID,Task,Status\n';
    
    filteredRecords.forEach(record => {
        csv += record.TaskID + ',' + record.TaskName + ',' + record.Status + '\n';
    });
    
    var blob = new Blob([csv], { type: 'text/csv' });
    var url = window.URL.createObjectURL(blob);
    var a = document.createElement('a');
    a.href = url;
    a.download = 'filtered-data.csv';
    a.click();
}
</script>
```

## Export Events

### Handle Export Events

```html
@Html.EJS().TreeGrid("TreeGrid")
    .DataSource(ViewBag.DataSource)
    .AllowExcelExport(true)
    .AllowPdfExport(true)
    .BeforeExcelExport("beforeExport")
    .ExcelExportComplete("afterExport")
    .Columns(col =>
    {
        col.Field("TaskID").Width("80").Add();
        col.Field("TaskName").Width("200").Add();
    })
    .Render()

<script>
function beforeExport(args) {
    console.log("Export starting...");
    // Modify export data if needed
}

function afterExport(args) {
    console.log("Export completed!");
    alert("Data exported successfully!");
}
</script>
```
