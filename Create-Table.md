### Apache POI SL

```
//table data
String[][] data = { { "INPUT FILE", "NUMBER OF RECORDS" },
		{ "Item File", "11,559" }, { "Vendor File", "300" },
		{ "Purchase History File", "10,000" },
		{ "Total # of requisitions", "10,200,038" } };

SlideShow ppt = new SlideShow();

Slide slide = ppt.createSlide();
// create a table of 5 rows and 2 columns
Table table = new Table(5, 2);
for (int i = 0; i < data.length; i++)
{
	for (int j = 0; j < data[i].length; j++)
	{
		TableCell cell = table.getCell(i, j);
		cell.setText(data[i][j]);

		RichTextRun rt = cell.getTextRun().getRichTextRuns()[0];
		rt.setFontName("Arial");
		rt.setFontSize(10);

		cell.setVerticalAlignment(TextBox.AnchorMiddle);
		cell.setHorizontalAlignment(TextBox.AlignCenter);
	}
}

// set table borders
Line border = table.createBorder();
border.setLineColor(Color.black);
border.setLineWidth(1.0);
table.setAllBorders(border);

// set width of the 1st column
table.setColumnWidth(0, 300);
// set width of the 2nd column
table.setColumnWidth(1, 150);

slide.addShape(table);
table.moveTo(100, 100);
```

### Aspose.Slides

```
//Instantiate PresentationEx class that represents PPTX file
PresentationEx pres = new PresentationEx();

//Access first slide
SlideEx sld = pres.getSlides().get_Item(0);

//Define columns with widths and rows with heights
double[] dblCols = { 50,50,50 };
double[] dblRows = { 50,30,30,30,30 };

//Add table shape to slide
int idx = sld.getShapes().addTable(100, 50, dblCols, dblRows);
TableEx tbl = (TableEx)sld.getShapes().get_Item(idx);

RowEx row=null;
CellEx cell=null;
//Set border format for each cell
for ( int i=0;i< tbl.getRows().getCount();i++ )
{
    row=tbl.getRows().get_Item(i);

    for (int j=0;j< row.size();j++)
    {
        cell=row.get_Item(j);
        cell.getBorderTop().getFillFormat().setFillType ( FillTypeEx.Solid);
        cell.getBorderTop().getFillFormat().getSolidFillColor().setColor(java.awt. Color.red);
        cell.getBorderTop().setWidth(5);

        cell.getBorderBottom().getFillFormat().setFillType( FillTypeEx.Solid);
        cell.getBorderBottom().getFillFormat().getSolidFillColor().setColor( java.awt.Color.red);
        cell.getBorderBottom().setWidth (5);

        cell.getBorderLeft().getFillFormat().setFillType(FillTypeEx.Solid);
        cell.getBorderLeft().getFillFormat().getSolidFillColor().setColor(java.awt.Color.red);
        cell.getBorderLeft().setWidth( 5);

        cell.getBorderRight().getFillFormat().setFillType(FillTypeEx.Solid);
        cell.getBorderRight().getFillFormat().getSolidFillColor().setColor(java.awt.Color.red);
        cell.getBorderRight().setWidth( 5);
    }
}
//Merge cells 1 & 2 of row 1
tbl.mergeCells(tbl.get_Item(0, 0), tbl.get_Item(1, 0), false);

//Add text to the merged cell
tbl.get_Item(0, 0).getTextFrame().setText("Merged Cells");
```

**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/Slides-vs-SL-1.0/Create.Table.Aspose.Slides.vs.Apache.POI.SL.zip)