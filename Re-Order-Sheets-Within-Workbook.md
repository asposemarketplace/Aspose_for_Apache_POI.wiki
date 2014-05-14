### Apache POI SS

```
Workbook wb = new HSSFWorkbook();
wb.createSheet("new sheet");
wb.createSheet("second sheet");
wb.createSheet("third sheet");

wb.setSheetOrder("second sheet", 0);
wb.setSheetOrder("new sheet", 1);
wb.setSheetOrder("third sheet", 2);

FileOutputStream fileOut = new FileOutputStream("data/Apache_Reordered.xls");
wb.write(fileOut);
fileOut.close();
```

### Aspose.Cells

```
//Create a new Workbook.
Workbook workbook = new Workbook();

WorksheetCollection worksheets = workbook.getWorksheets();
Worksheet worksheet1 = worksheets.get(0);
Worksheet worksheet2 = worksheets.add("Sheet2");
Worksheet worksheet3 = worksheets.add("Sheet3");

//Move Sheets with in Workbook.
worksheet2.moveTo(0);
worksheet1.moveTo(1);
worksheet3.moveTo(2);

//Save the excel file.
workbook.save("data/AsposeMoveSheet.xls");
```

**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/untagged-235c70dec4a8ca1dc43d/Re-Order.Sheets.Within.Workbook.Aspose.Cells.vs.Apache.POI.SS.zip)