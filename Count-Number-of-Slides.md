### Apache POI SL

```
SlideShow ppt = new SlideShow(new FileInputStream("presentation.ppt"));
System.out.println("Total Slides Count: " + ppt.getSlides().length);
```

### Aspose.Slides

```
//Instantiate a PresentationEx object that represents a PPTX file
Presentation pres = new Presentation("data/presentation.pptx");

System.out.println("Total Slides in Count: " + pres.getSlides().size());
```

**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/Slides-vs-SL-1.1/Count.Number.of.Slides.Aspose.Slides.vs.Apache.POI.SL.zip)