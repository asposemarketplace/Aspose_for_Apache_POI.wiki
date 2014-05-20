### Apache POI SL

```
XMLSlideShow ppt = new XMLSlideShow(new FileInputStream("presentation.pptx"));

//add slides
...
...

// Moving slide to new position
XSLFSlide[] slides = ppt.getSlides();
ppt.setSlideOrder(slides[0], 4);
```

### Aspose.Slides

```
//Instantiate a Presentation object that represents a PPT file
Presentation pres = new Presentation("presentation.ppt");

// add slides
...
...

//Accessing a slide using its slide position
Slide slide = pres.getSlideByPosition(1);

//Change the position of the selected slide
slide.setSlidePosition(5);
```

**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/untagged-93eae029c8914e0eb808/Move.Slide.to.New.Position.Aspose.Slides.vs.Apache.POI.SL.zip)