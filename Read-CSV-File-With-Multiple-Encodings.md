### Aspose.Cells

```
//Set Multi Encoded Property to True
TxtLoadOptions options = new TxtLoadOptions();
options.setMultiEncoded(true);

//Load the CSV file into Workbook
Workbook workbook = new Workbook(dataPath + "MultiEncoded.csv", options);

//Save it in XLSX format
workbook.save(dataPath + "EncodedNewFile_Out.xlsx", SaveFormat.XLSX);
```

**Download** [Source Code](https://asposeapachepoi.codeplex.com/downloads/get/930306)

### Feedback and Suggestions

* Many more examples are available at [Aspose Docs](http://www.aspose.com/docs/display/cellsjava/Home).
* Raise your queries and suggest more examples via [Aspose Forums](http://www.aspose.com/community/forums/default.aspx) or via this social coding site.