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


**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/More-Features-in-Aspose.Words-v1.2/Working.with.Bookmarks.Aspose.Words.zip)

[For More Examples, Please Visit **Aspose Docs**](http://www.aspose.com/docs/display/wordsjava/Programmers+Guide)