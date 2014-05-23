### Aspose.Slides

```
Presentation pres = new Presentation();

//Getting first slide
Slide slide = pres.getSlides().get_Item(0);
 
//Adding Author
CommentAuthor author = pres.getCommentAuthors().addAuthor("Aspose");

//Position of comments
java.awt.Point point = new  java.awt.Point(100,100);

java.util.Date date = new java.util.Date();

//Adding Slide comments
slide.getSlideComments().addComment(author, "MF", "Hello User, this is slide comment", date, point);

//Adding Empty slide
slide = pres.addEmptySlide();

//Position of comments
java.awt.Point point2 = new java.awt.Point(500,1400);
   
//Adding Slide comments
slide.getSlideComments().addComment(author,"MF","Hello User, this is second slide comment", date,point2);

pres.write("AsposeComments.ppt");
```

**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/More-Features-in-Aspose.Slides-v1.1/Working.with.PPT.Comments.Aspose.Slides.zip)