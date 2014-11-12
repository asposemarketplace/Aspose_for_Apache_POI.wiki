### Aspose.Cells

```
//Instantiate a new Workbook
Workbook workbook = new Workbook(dataPath + "workbook.xls");

//Get the first worksheet in the book
Worksheet worksheet = workbook.getWorksheets().get(0);

//Set the tab color
worksheet.setTabColor(Color.getRed());

//Save the Excel file
workbook.save(dataPath + "AsposeColoredTab_Out.xls");
```

**Download** [Source Code](https://asposeapachepoi.codeplex.com/downloads/get/930308)

### Feedback and Suggestions

* Many more examples are available at [Aspose Docs](http://www.aspose.com/docs/display/cellsjava/Home).
* Raise your queries and suggest more examples via [Aspose Forums](http://www.aspose.com/community/forums/default.aspx) or via this social coding site.