### Apache POI WP

**Header**
```
HeaderStories headerStore = new HeaderStories(doc);
String header = headerStore.getHeader(pageNumber);
```
**Footer**
```
HeaderStories headerStore = new HeaderStories(doc);
String header = headerStore.getFooter(pageNumber);
```
### Aspose.Words

**Header**
```
builder.moveToHeaderFooter(HeaderFooterType.HEADER_FIRST);
builder.write("Aspose.Words Header");
```
**Footer**
```
builder.moveToHeaderFooter(HeaderFooterType.FOOTER_FIRST);
builder.write("(c) 2001 Aspose Pty Ltd. All rights reserved.");
```

**Download** [Source Code Header](), [Source Code Footer]()