### Apache POI SL

```
//create a new empty slide show
SlideShow ppt = new SlideShow();

//add first slide
Slide s1 = ppt.createSlide();

//add second slide
Slide s2 = ppt.createSlide();
```

### Aspose.Slides

```
//Instantiate a Presentation object that represents a PPT file
Presentation pres = new Presentation();

//Adding an empty slide to the presentation and getting the reference of that empty slide
Slide slide1 = pres.addEmptySlide();

//Adding a body slide to the presentation and getting the reference of that body slide
Slide slide2 = pres.addBodySlide();

//Adding a double body slide to the presentation and getting the reference of that double body slide
Slide slide3 = pres.addDoubleBodySlide();

//Adding a header slide to the presentation and getting the reference of that header slide
Slide slide4 = pres.addHeaderSlide();

//Adding a title slide to the presentation and getting the reference of that title slide
Slide slide5 = pres.addTitleSlide();
```

**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/Slides-vs-SL-1.0/Add.Slides.Aspose.Slides.vs.Apache.POI.SL.zip)