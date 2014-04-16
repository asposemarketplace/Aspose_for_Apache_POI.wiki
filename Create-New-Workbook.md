### Apache POI SS

```
Workbook wb = new HSSFWorkbook();

FileOutputStream fileOut;
fileOut = new FileOutputStream("newWorkbook.xls");
wb.write(fileOut);
fileOut.close();
```

### Aspose.Cells

```
Workbook workbook = new Workbook(); // Creating a Workbook object
workbook.save("newWorkBook.xlsx", FileFormatType.XLSX); //Workbooks can be saved in many formats
```

**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/Cells-vs-SS-1.0/CreateNewWorkbook.Aspose.Cells.vs.Apache.POI.SS.zip)