### Aspose.Words

**Set Bookmark**
```
builder.startBookmark("AsposeBookmark");
builder.writeln("Text inside a bookmark.");
builder.endBookmark("AsposeBookmark");
```

**Get Bookmark**
```
// By index.
Bookmark bookmark1 = doc.getRange().getBookmarks().get(0);

// By name.
Bookmark bookmark2 = doc.getRange().getBookmarks().get("AsposeBookmark");

```


**Download** [Source Code]()

[For More Examples, Please Visit **Aspose Docs**](http://www.aspose.com/docs/display/wordsjava/Programmers+Guide)